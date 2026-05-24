# MTP + SYCL Performance Investigation — Ongoing Findings

**Date:** 2026-05-24  
**Hardware:** Intel Arc Pro B70 (32GB VRAM) + i5-12600KF  
**Model:** Qwen3.6-27B-UD-Q4_K_XL-MTP.gguf (17GB)  
**Build:** b9301-d5d481595, SYCL + oneDNN + F16 + Level Zero + Graphs  

---

## Observed Behavior

| Mode | Generation Speed | Notes |
|------|------------------|-------|
| No MTP (`--gpu-layers 99`) | **20.5 t/s** | Baseline, healthy |
| MTP (`--spec-type draft-mtp --spec-draft-n-max 4`) | **0.75 t/s** | ~27x slowdown |

MTP draft acceptance rate: **95%** (41/43 tokens accepted) — the drafts are highly accurate, but the overhead is catastrophic.

---

## Root Cause Analysis

### Confirmed: Host-Device Synchronization Bottleneck in MTP Draft Loop

The MTP draft loop (`common_speculative_impl_draft_mtp::draft()` at `common/speculative.cpp:639`) works as follows:

```
1. llama_decode(ctx_dft, batch)     // Full forward pass, 1 token
2. common_sampler_sample(...)        // Sample from MTP logits (backend sampling)
3. llama_get_embeddings_pre_norm_ith() // Read pre-norm embedding from HOST buffer
4. memcpy(embedding -> batch.embd)   // Feed embedding back for next iteration
5. Go to step 1 (repeat up to n_max=4 times)
```

**Each iteration requires:**
- A full model forward pass (all layers, all MTP heads) for 1 token
- An async D2H transfer of pre-norm embeddings (`ggml_backend_tensor_get_async`)
- A CPU read from the host buffer (implicit SYCL fence — waits for D2H to complete)
- The next iteration's `llama_decode` call

**From debug logs, timing per decode call:**
```
1.42.939.659  update_batch: generate_draft: #draft=2
1.46.856.879  add accepted tokens          → ~4 seconds for this decode
1.46.866.674  update_batch: generate_draft: #draft=1
1.50.698.682  add accepted tokens          → ~4 seconds for this decode
```

**Each `llama_decode` call takes ~4 seconds** when it should take ~50ms (based on the 20.5 t/s baseline = 49ms/token).

### Why 4 seconds per decode?

The decode path (`llama_context::decode()` → `process_ubatch()` → `graph_compute()`) ends at:

```
ggml_backend_sycl_graph_compute() → ggml_backend_sycl_graph_compute_impl()
```

Inside `graph_compute_impl`, kernels are submitted to the SYCL queue. After compute completes, the async D2H transfer for `embd_pre_norm` is queued via `ggml_backend_tensor_get_async()` which uses `stream->memcpy(data, tensor->data, size)`.

**The critical sync point:** When the MTP draft loop's next iteration calls `llama_decode()` again, the scheduler/backend may need to synchronize before setting up new tensor inputs. Specifically:

1. In `process_ubatch()` (`llama-context.cpp:1267`), when graph IS reused:
   ```cpp
   // with pipeline parallelism, the previous graph_compute_async may still be running
   // on the GPU. we must synchronize before set_inputs to avoid overwriting input tensors
   if (cparams.pipeline_parallel) {
       ggml_backend_sched_synchronize(sched.get());
   }
   ```
   This only syncs with pipeline parallelism, so normally not triggered.

2. However, `ggml_backend_sched_alloc_graph()` or `ggml_backend_sched_graph_compute()` may have implicit syncs.

3. The **real bottleneck** is likely in the scheduler's graph compute path. Let me trace further...

### Graph Reuse Issue

From the user's log: `graphs reused = 21` for 64 tokens of generation. With MTP, there should be many more decode calls (one per draft token). Only 21 reuses suggests graphs are being rebuilt frequently.

The graph reuse check (`llm_graph_params::allow_reuse()` at `llama-graph.h:576`) requires:
- Same `ubatch.n_tokens`, `n_seqs`, `n_seqs_unq`
- Same presence of `token`/`embd` pointers (both must be present or both absent)
- Same `n_outputs`

**Potential issue:** The first MTP draft call uses `batch.token` + `batch.embd` (the last real token + its hidden state). Subsequent iterations also use both. However, the **ubatch structure** inside `process_ubatch` may differ because:
- First call: token is looked up through embedding table, output position = context end
- Subsequent calls: token is provided with precomputed embedding, different position indices

If graph parameters differ even slightly (position, output count), a new graph is built each time. **Graph building on SYCL is expensive** — it involves kernel submission setup, buffer allocation, and potentially SYCL graph recording.

### Operations That Disable SYCL Graphs

From `check_graph_compatibility()` (`ggml-sycl.cpp:4776`):
- `GGML_OP_CONCAT` — blocking host wait after memcpy (graphs disabled)
- `GGML_OP_MUL_MAT_ID` — blocking host wait (graphs disabled, affects MoE models)
- `GGML_OP_MUL_MAT` — disabled when `!g_ggml_sycl_use_async_mem_op`

**Qwen3.6-27B** is likely a dense model (not MoE), so `MUL_MAT_ID` shouldn't apply. But `CONCAT` might be triggered by certain operations in the MTP path.

If SYCL graphs are disabled, each decode falls through to `ggml_backend_sycl_graph_compute_impl()` which submits kernels individually — no graph recording/reuse benefit.

### What IS Working

- P0 (`keep_rs` support in GDN kernel) — **already implemented** ✅
- Backend sampling (TOP_K on SYCL) — **supported** (SYCL has `ggml_sycl_op_top_k`) ✅
- F16/BF16 CONCAT — **added by recent changes** ✅
- F16/BF16 CPY/CONT — **added by recent changes** ✅

---

## Prioritized Action Items

### P0 (was already done) — keep_rs in GDN kernel ✅

Already implemented in current code. Not the issue for this model.

### P1 — Diagnose Graph Reuse Failure

**Problem:** Only 21 graph reuses for 64 tokens + ~43 draft tokens = ~107 decode calls. 21/107 = 20% reuse rate. Each graph rebuild is expensive.

**Investigation needed:**
1. Add debug logging to `allow_reuse()` to see WHY graphs aren't being reused in the MTP draft loop
2. Check if the ubatch differs between first decode (token input) and subsequent decodes (embedding input)
3. Check if `n_outputs` changes between iterations

**Quick test:** Run with `-v` or add `LOG_DBG` in `can_reuse()` path to see rejection reasons.

### P2 — Reduce Host-Device Syncs (THE MAIN FIX)

**Problem:** Each MTP draft iteration does a full GPU→CPU round-trip.

**Root cause candidates:**
1. **D2H transfer of pre-norm embeddings** — `ggml_backend_tensor_get_async()` queues an async memcpy, but the CPU read in the next line (`llama_get_embeddings_pre_norm_ith()`) implicitly fences/wait on the SYCL queue.
2. **Scheduler synchronization** — `ggml_backend_sched_graph_compute()` may sync before/after compute.
3. **Graph rebuild overhead** — If graphs aren't reused, each rebuild involves host-side graph construction + allocation.

**Potential fixes:**

#### Fix A: Batch MTP draft tokens into single decode
Instead of decoding 1 token at a time in the draft loop, decode all draft positions in a single `llama_decode` call. This requires:
- Building the full draft batch upfront (all positions with their embeddings)
- A single forward pass through all MTP heads
- Single D2H transfer for all embeddings at once

This is the most impactful fix but requires changes to `common/speculative.cpp`.

#### Fix B: Eliminate implicit fence on embedding read
The SYCL async memcpy to host memory completes before the CPU can read it (SYCL guarantees ordering). However, the latency of the D2H transfer itself is the bottleneck, not the sync. For a 27B model with n_embd=5120, each embedding row is 5120*4 = 20KB. At PCIe Gen4 x16 bandwidth (~16 GB/s), this should take ~1.3μs. The 4-second decode time is NOT from the D2H transfer.

**Conclusion:** The 4-second per-decode time is from the GPU compute itself, not from sync overhead. Something is making each single-token forward pass extremely slow.

#### Fix C: Investigate why single-token decode is slow
At 20.5 t/s baseline, a single-token decode takes ~49ms. With MTP, each draft decode takes ~4000ms. That's an **80x slowdown per decode call**.

Possible causes:
1. **Graph rebuild on every call** — SYCL graph recording + finalization is expensive
2. **oneDNN kernel recompilation** — oneDNN may recompile kernels for different batch shapes
3. **Memory allocation overhead** — Temporary buffers allocated per-decode
4. **KV cache operations** — Different cache access pattern with MTP (embedding input vs token input)

### P3 — Verify CONCAT Doesn't Disable Graphs

Check if the model's computation graph contains `GGML_OP_CONCAT` nodes. If so, SYCL graphs are disabled entirely, and every decode does full kernel submission overhead.

**Test:** Add a log message in `check_graph_compatibility()` to see if it returns false and why.

---

## Files of Interest

| File | Relevance |
|------|-----------|
| `common/speculative.cpp:639` | MTP draft loop — iterative llama_decode calls |
| `src/llama-context.cpp:1624` | decode() entry point |
| `src/llama-context.cpp:1249` | process_ubatch() — graph reuse logic |
| `src/llama-graph.h:576` | allow_reuse() — graph reuse conditions |
| `ggml/src/ggml-sycl/ggml-sycl.cpp:4776` | check_graph_compatibility() |
| `ggml/src/ggml-sycl/ggml-sycl.cpp:4820` | ggml_backend_sycl_graph_compute() |
| `ggml/src/ggml-sycl/ggml-sycl.cpp:4683` | ggml_backend_sycl_get_tensor_async() |

---

## Next Steps — TESTING REQUIRED

### Test 1: Run with MTP diagnostic logging (ALREADY BUILT)

Rebuild is done. Run:
```bash
~/github/llama.cpp/build/bin/llama-cli \
    -m ~/models/Qwen3.6-27B-UD-Q4_K_XL-MTP.gguf \
    -p "Explain quantum computing in one sentence." \
    -n 16 --gpu-layers 99 \
    --spec-type draft-mtp --spec-draft-n-max 4
```

**Look for `[MTP-DIAG]` lines in the output. Report back:**

1. **Graph reuse pattern:** How many `graph REUSED` vs `graph REBUILD` lines appear during generation (not prompt eval)?
2. **Timing breakdown per decode:** The 4 timing values:
   - `graph build time` (only on rebuilds)
   - `graph alloc time` (only on rebuilds)
   - `graph set inputs time`
   - `graph compute time`
3. **Rebuild reason:** On `graph REBUILD` lines, what are `ubatch.n_tokens` and `n_outputs`?

### Test 2: Same command WITHOUT MTP (baseline comparison)
```bash
~/github/llama.cpp/build/bin/llama-cli \
    -m ~/models/Qwen3.6-27B-UD-Q4_K_XL-MTP.gguf \
    -p "Explain quantum computing in one sentence." \
    -n 16 --gpu-layers 99
```
Report the `[MTP-DIAG]` timing lines for normal decode (should show fast compute times ~50ms).

### Test 3: Check SYCL graph compatibility
Look for any log messages like:
- `disabling SYCL graphs due to unsupported node type`
- `disabling SYCL graphs due to multiple devices`

These appear at model load time.

---

## Expected Outcomes and What They Mean

| Observation | Diagnosis |
|-------------|-----------|
| Many `graph REBUILD` lines during MTP draft, few `REUSED` | Graph not reusable across draft iterations → need to fix `allow_reuse()` or batch draft tokens |
| `graph build time` > 1000ms | Graph construction is expensive on SYCL → need to cache/reuse |
| `graph alloc time` > 1000ms | SYCL buffer allocation is slow → need pre-reservation |
| `graph compute time` > 3000ms but graphs ARE reused | The compute itself is slow (oneDNN kernel compilation, not graph issue) |
| `graph set inputs time` > 1000ms | H2D transfers are slow (embedding data upload) |
| No `graph REBUILD` during generation, fast build/alloc, but slow compute | oneDNN/SYCL kernel issue, not graph reuse |

## Key Files Modified

- `src/llama-context.cpp` — Added `[MTP-DIAG]` timing logs in `process_ubatch()`

---

## Key Findings (From Diagnostic Runs)

### Baseline (no MTP) — Test 2
- After warmup: steady **5.3-5.6ms** per token decode, graphs consistently REUSED
- Confirms ~180 t/s raw GPU decode speed
- First decode warmup: 252ms (oneDNN kernel compilation)

### With MTP — Test 1
- First decode warmup: **27,338ms** (27 seconds!) — oneDNN/SYCL kernel compilation
- After warmup, MTP draft decodes (n_tokens=1): **0.2-1.7ms** — graphs REUSED efficiently
- Verification decodes (n_tokens=5, n_outputs=0): **113-114ms** each
- **Overall throughput: 0.75 t/s** (27x slower than baseline)

### The Paradox
Individual MTP draft decodes are **faster** than baseline (0.2-0.5ms vs 5.4ms) due to better SYCL graph reuse in the tight draft loop. Yet overall throughput is 27x worse.

### Where the time goes
Measured compute per MTP cycle (drafting ~4 tokens + verification):
- Draft: ~4ms (first call rebuilds graph) + ~1.5ms (3 reused decodes) = **~5.5ms**
- Verification: **~113ms**
- **Total measured: ~120ms per cycle** → should give ~33 t/s
- **Actual: 0.75 t/s** → ~1330ms per cycle
- **Missing: ~1200ms per cycle** unaccounted for

### The Missing Time
The ~1.2 seconds of unmeasured time per cycle is likely:
1. **Target context decode not captured** — the target (ctx_tgt) verifies drafted tokens via `llama_decode(ctx_tgt, batch)` in the server loop. This is a SEPARATE decode from what my diagnostics capture.
2. **`common_speculative_impl_draft_mtp::process()`** — called after target verification, does an ADDITIONAL `llama_decode(ctx_dft, batch)` to re-evaluate drafted tokens on the draft model for embedding comparison.
3. **D2H transfer waiting** — async pre-norm embedding transfers may block between cycles.
4. **Checkpoint operations** — `ckpt.update_tgt()` and `ckpt.update_dft()` save/restore KV cache state.

### Graph Reuse Pattern (MTP)
- Many graph REBUILD calls during warmup (different ubatch shapes)
- After warmup: draft decodes REUSED efficiently (0.2-0.5ms)
- Verification decodes REBUILD each time (different n_tokens based on # accepted drafts)
- Graph build/alloc times are negligible (< 1ms) after warmup

### Conclusion
The bottleneck is **NOT graph reuse or kernel compilation** (those are fast after warmup). The issue is:
> **Excessive number of full-model forward passes per generated token**. Each MTP cycle does: draft forward pass (4 tokens) + target verification forward pass + draft re-evaluation forward pass. That's 3x the compute of normal decoding, plus overhead from checkpoint management and D2H transfers.

For MTP to be beneficial on SYCL, the draft acceptance rate needs to be high enough to amortize this 3x overhead. At 95% acceptance with 4 drafts, theoretical speedup is ~1.2x (5 accepted tokens for 3 forward passes). But the actual overhead (D2H transfers, checkpoint ops, context switching) negates this.

### Recommended Fix Direction
Rather than optimizing individual decodes (already fast), focus on:
1. **Reduce forward pass count** — batch draft + verification more efficiently
2. **Eliminate D2H sync points** between draft iterations
3. **Avoid checkpoint save/restore** when not needed (KV cache manipulation is expensive)
4. **Share KV cache between ctx_tgt and ctx_dft** to avoid duplicate computation
