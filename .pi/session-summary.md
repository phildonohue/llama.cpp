# MTP SYCL Backend Work - Session Summary

## Goal
Get MTP (Multi-Token Prediction) working properly for the SYCL backend in llama.cpp.

## Repository Setup
- **Working directory:** `/home/user/github/llama.cpp`
- **Fork:** `phildonohue/llama.cpp` (origin, push-enabled)
- **Upstream:** `ggml-org/llama.cpp` (fetch-only, push DISABLED)
- **Branch:** `master`

## Analysis Done
- MTP graph uses: ADD, MUL, SIGMOID, CONCAT, GET_ROWS, ROPE(multi), RMS_NORM, MUL_MAT, FLASH_ATTN_EXT, GLU/SWIGLU, CONT, CLAMP, VIEW, RESHAPE
- All core operations were already implemented in SYCL
- Key gaps identified: BF16 support missing for CPY/CONT, CONCAT only supported F32/I32

## Changes Made (Pushed)

### Commit 1a3d64a87 — BF16 support for CPY/CONT
**Files:** `ggml/src/ggml-sycl/cpy.cpp`, `ggml/src/ggml-sycl/ggml-sycl.cpp`
- Added `cpy_1_bf16_bf16`, `cpy_1_f32_bf16`, `cpy_1_bf16_f32` kernel functions (guarded by `GGML_SYCL_HAS_BF16`)
- Added `ggml_cpy_bf16_bf16_sycl`, `ggml_cpy_f32_bf16_sycl`, `ggml_cpy_bf16_f32_sycl`
- Updated `ggml_sycl_cpy()` to handle BF16↔F32 and BF16↔BF16 copies
- Updated `supports_op` for `GGML_OP_CPY` and `GGML_OP_CONT` to allow BF16 when `GGML_SYCL_HAS_BF16`

### Commit d5d481595 — F16/BF16 support for CONCAT
**Files:** `ggml/src/ggml-sycl/concat.cpp`, `ggml/src/ggml-sycl/ggml-sycl.cpp`
- Added `sycl::half` (F16) template instantiation in `ggml_sycl_op_concat()`
- Added `sycl::ext::oneapi::bfloat16` instantiation when `GGML_SYCL_HAS_BF16`
- Updated `supports_op` for `GGML_OP_CONCAT` to check actual supported types (F32, F16, I32, BF16)

## Current MTP Operation Support Status
| Operation | SYCL Support | Notes |
|-----------|-------------|-------|
| ADD, MUL, SUB, DIV | ✅ | Full |
| RMS_NORM | ✅ | Full |
| CONCAT | ✅ | F32, F16, I32, BF16 |
| GET_ROWS | ✅ | F32, F16, BF16, quantized |
| ROPE (multi) | ✅ | F32, F16 only |
| SIGMOID | ✅ | Full |
| MUL_MAT | ✅ | Most types except Q1_0 |
| FLASH_ATTN_EXT | ⚠️ | Head dims: 40,64,72,80,96,112,128,256,512,576 |
| GLU/SWIGLU | ✅ | Full |
| CONT | ✅ | Now includes BF16 |
| CLAMP | ✅ | Full |

## Remaining Gaps
1. **Rope multi** — No BF16 support (MTP typically uses F32/F16 for rope anyway)
2. **Flash attention** — Limited to specific head dimensions
3. Could explore: performance optimizations, more flash attention head dims

## Key Files for MTP
- `src/models/qwen35.cpp` — MTP graph builder (graph_mtp::graph_mtp)
- `common/speculative.cpp` — MTP speculative decoding implementation
- `ggml/src/ggml-sycl/ggml-sycl.cpp` — SYCL backend main file (supports_op, compute callbacks)
- `ggml/src/ggml-sycl/cpy.cpp` — Copy operations
- `ggml/src/ggml-sycl/concat.cpp` — Concat operation
- `ggml/src/ggml-sycl/rope.cpp` — Rope operations (including rope_multi for mrope)
- `ggml/src/ggml-sycl/fattn.cpp` — Flash attention

## GitHub Token
Stored in remote URL: `[REDACTED]`
