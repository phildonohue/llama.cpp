# MTP SYCL Investigation — Session 6 Start Prompt

Read `/home/user/github/llama.cpp/MTP_SYCL_INVESTIGATION_FINDINGS.md` for full context (1028 lines, 5 sessions).

## Current State (after Sessions 1-5)

### Fixes Applied and Committed
| Fix | File | Status |
|-----|------|--------|
| A: Remove CONCAT `.wait()` | `ggml/src/ggml-sycl/concat.cpp` | ✓ Graphs now enabled for MoE |
| B: Per-context SYCL queues | `ggml/src/ggml-sycl/common.hpp` | ✓ No cross-context blocking |
| C: Explicit `synchronize(ctx_dft)` | `common/speculative.cpp` | ✓ Implicit fence eliminated (3ms vs 2234ms) |
| Graph default 1→0 | `ggml/src/ggml-sycl/ggml-sycl.cpp:235` | ✓ `use_sycl_graph=1` |
| CONCAT removed from blocklist | `ggml/src/ggml-sycl/ggml-sycl.cpp:4788` | ✓ `graphs COMPATIBLE` |

### Diagnostic Instrumentation Still in Code
- `src/llama-context.cpp`: D2H timing around logits + pre-norm transfers
- `common/speculative.cpp`: Per-row embd read timing, ctx_dft decode timing, synchronize timing
- `tools/server/server-context.cpp`: Explicit `llama_synchronize(ctx_tgt)` before MTP process
- `ggml/src/ggml-sycl/ggml-sycl.cpp`: Backend init count logging, graph compatibility logging

## Two Remaining Bottlenecks

### Bottleneck 1: ctx_dft Graph REBUILD Every Cycle (~1400ms waste)

ctx_dft's main MTP decode (`n_outputs=0`) is **never reused** — rebuilds graph every cycle:
```
[ctx_dft] graph REBUILD (n_tokens=3, n_outputs=0) → compute: 1394-1401 ms  ← every cycle
[ctx_dft] graph REBUILD (n_tokens=3, n_outputs=0) → compute: 1395.818 ms
[ctx_dft] graph REBUILD (n_tokens=3, n_outputs=0) → compute: 1401.117 ms
```

Compare with ctx_tgt (same steady-state shape, graph REUSED):
```
[ctx_tgt] graph REUSED → compute: 22.616 ms
[ctx_tgt] graph REUSED → compute: 22.762 ms
```

The rebuild itself is fast (~6ms build+alloc). The ~1400ms is **oneDNN kernel compilation on first execution** of the new graph object.

**Suspected root cause:** MTP process path creates new tensor objects each cycle (different pointers), so the graph cache misses even though shapes are identical. Investigate the scheduler's graph cache key — does it compare tensor pointers or just shapes?

### Bottleneck 2: D2H 7x Slower with SYCL Graphs (~1022ms for 3 outputs)

With MTP (graphs enabled):
```
decode D2H: total=1022.072 ms, logits=1022.045 ms (3 outputs x 248320 vocab)
```

Without MTP (graphs enabled, baseline):
```
decode D2H: total=45.860 ms, logits=45.859 ms (1 output x 248320 vocab)
```

Expected for 3 outputs: ~138ms. Actual: 1022ms — **7.4x slower**.

**Suspected root cause:** SYCL graph replay uses a different D2H path than direct queue submission. The graph recording may batch D2H operations differently, causing periodic flush delays. Or the graph's implicit synchronization points add overhead.

## Priority Actions

### FIX 3 (Quick Win): Skip Logits Transfer for MTP ctx_tgt — saves ~1022ms/cycle

MTP verification only needs pre-norm embeddings from ctx_tgt, NOT full-vocab logits. Currently transfers 3 outputs × 248320 vocab × 4 bytes = ~2.9MB every cycle.

Investigate:
- Can `needs_raw_logits()` return false for MTP decode path?
- Can we set `logits.data = nullptr` for the MTP ctx_tgt decode?
- File: `src/llama-context.cpp` lines 1847-1860 (logits D2H gate)

### FIX 1: Why ctx_dft Graph Never Reused — saves ~1400ms/cycle

Investigate graph cache logic:
```bash
grep -n "graph.*cache\|reused\|set_inputs\|graph_hash\|cgraph.*cache" ggml/src/ggml-sycl/ggml-sycl.cpp | head -20
grep -n "backend_sched\|graph.*build\|graph.*alloc" ggml/src/ggml-sched.cpp | head -20
```

Key questions:
- Does the graph cache key include tensor pointers (would explain misses when tensors are reallocated)?
- Does the MTP process path reallocate tensors each cycle?
- Can we pin tensor allocations or add shape-only cache keys?

### FIX 2: Why D2H 7x Slower with Graphs

Investigate graph D2H path:
```bash
grep -n "get_tensor_async\|tensor_get.*graph\|D2H\|memcpy.*graph" ggml/src/ggml-sycl/ggml-sycl.cpp | head -20
```

Key questions:
- Does graph replay submit D2H differently than direct queue submission?
- Is there an implicit sync point in the graph that forces early completion?
- Can D2H be submitted outside the graph (after graph replay)?

## Build/Run Commands

```bash
cd /home/user/github/llama.cpp/build
source /opt/intel/oneapi/setvars.sh
cmake --build . --target llama-server -j$(nproc)
```

Same test commands as Sessions 3-5 (check MTP_TEST_5.md through MTP_TEST_8.md for exact commands).

## Performance Targets

| Scenario | Current | Target | How |
|----------|---------|--------|-----|
| MTP cycle time | ~4100ms | ~200ms | Fix both bottlenecks |
| ctx_dft decode | 1400ms | <5ms | Graph reuse (FIX 1) |
| ctx_tgt D2H | 1022ms | 0ms or <150ms | Skip logits (FIX 3) or fix graph D2H (FIX 2) |
| Non-MTP baseline | 66ms/decode | — | Already good |

## Git State

Last commit: `728763290` — "docs: Session 5 findings"
All fixes are committed. Working tree should be clean except for test output files.
