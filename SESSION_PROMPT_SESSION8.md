# Session 8 Start Prompt — MTP SYCL Backend Sampling

Read `/home/user/github/llama.cpp/MTP_SYCL_INVESTIGATION_FINDINGS.md` for full historical context (Sessions 1–7). This prompt summarizes only what the new session needs to know.

---

## Goal

Relax the `seq_output_count` check in `llama_decode` to allow backend sampling for MTP, eliminating the remaining logits D2H bottleneck on `ctx_tgt`.

## Current State

### Performance

| Scenario | Throughput | Cycle Time |
|----------|-----------|------------|
| Non-MTP baseline | 22.0 t/s | 45ms |
| MTP (current) | 7.1 t/s | 270ms |
| MTP (target) | ~52 t/s | ~38ms |

### Remaining Bottleneck

`ctx_tgt` decode: **~250ms** (20ms compute + **230ms D2H** for 3 outputs × 248320 vocab).

The D2H transfers full-vocab logits from GPU to CPU because backend sampling is NOT active on `ctx_tgt`.

### Why Backend Sampling Is Not Active (Two Blockers)

**Blocker 1: `--backend-sampling` flag not passed.**
- `task.params.sampling.backend_sampling` defaults to `false`
- The server requires explicit `--backend-sampling` flag
- Our `server-context.cpp` change ANDs with this: `false & true = false`
- Fix: pass `--backend-sampling` in the server command line

**Blocker 2: `seq_output_count` check in `llama_decode` (line ~1675 of `src/llama-context.cpp`).**
- Enforces "at most one output token per sequence" when backend samplers are active
- MTP's `update_batch()` adds 3 tokens (1 sampled + 2 draft) with `logits=true` and the **same `seq_id`**
- `seq_output_count[seq_id]` reaches 3 > 1 → returns -1 immediately
- Even with `--backend-sampling`, MTP decode would fail

### Why the Check Can Be Relaxed

The backend sampler already handles multiple outputs correctly:
- `llama_sampler_chain_backend_apply()` processes all output positions in the batch
- `res->t_sampled` tensor has one entry per output position
- `copy_tensor_async_ints()` populates `sampling.sampled[]` from `res->t_sampled`
- `llama_get_sampled_token_ith(ctx, idx)` reads the correct token from `sampling.sampled[idx]`
- `common_sampler_sample()` checks `llama_get_sampled_token_ith()` first — if valid, skips CPU sampling entirely

The check was designed for single-token-per-sequence decoding. MTP legitimately needs multiple outputs per sequence, all with backend sampling.

### Key Files

| File | Relevant Lines | Purpose |
|------|---------------|---------|
| `src/llama-context.cpp` | ~1656-1678 | `seq_output_count` check — **the blocker** |
| `src/llama-context.cpp` | ~1616-1631 | `needs_raw_logits()` — returns false when all seq_ids have samplers |
| `src/llama-context.cpp` | ~1847-1859 | D2H for logits — skipped when `needs_raw_logits()` returns false |
| `src/llama-context.cpp` | ~1950-1960 | Backend sampling output copy — handles multiple outputs |
| `src/llama-sampler.cpp` | ~694-790 | `llama_sampler_chain_backend_init/apply` — multi-output support |
| `common/sampling.cpp` | ~560-590 | `common_sampler_sample` — reads `llama_get_sampled_token_ith()` |
| `tools/server/server-context.cpp` | ~1390-1420 | Backend sampling setup for slots |
| `tools/server/server-context.cpp` | ~1510-1520 | `update_batch()` — adds sampled + draft tokens with same seq_id |

### Uncommitted Working Tree Changes (from Session 6)

| File | Change |
|------|--------|
| `common/speculative.cpp` | Added `common_speculative_has_mtp()` helper |
| `common/speculative.h` | Declaration for `common_speculative_has_mtp()` |
| `ggml/src/ggml-sycl/getrows.cpp` | I32→I32 GET_ROWS support |
| `ggml/src/ggml-sycl/ggml-sycl.cpp` | Added I32 to GET_ROWS op support check |
| `tools/server/server-context.cpp` | `backend_sampling &= common_speculative_has_mtp(slot.spec)` |

These are NOT committed. Build includes them.

---

## Task

1. **Relax the `seq_output_count` check** in `src/llama-context.cpp` (~line 1675) to allow multiple outputs per seq_id when backend sampling is active. Consider:
   - Simply removing the check (safest if backend sampler handles it)
   - Or adding a condition that exempts MTP paths
   - Verify no other code path depends on the "one output per seq_id" invariant

2. **Build and test** with `--backend-sampling` flag:
   - Server: `./build/bin/llama-server --model ... --spec-type draft-mtp --spec-draft-n-max 2 --backend-sampling`
   - Verify `set_logits` uses `path=sampled_logits` for ctx_tgt (not `FULL_VOCAB`)
   - Verify `decode D2H` shows `logits=0.000 ms` for ctx_tgt
   - Verify MTP still produces correct output (tokens match baseline)

3. **Measure performance**:
   - Target: ctx_tgt decode ~38ms (20ms compute + ~0ms D2H + overhead)
   - Target: MTP throughput ~52 t/s (2.4x faster than 22.0 t/s baseline)

4. **If it works**, commit the check relaxation and document in `MTP_SYCL_INVESTIGATION_FINDINGS.md`.

5. **If it fails**, diagnose why (e.g., `sampling.sampled[]` not populated correctly for multiple outputs, or graph recording issue) and iterate.
