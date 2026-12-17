> This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-libraries#17568](https://github.com/ROCm/rocm-libraries/pull/17568)

- **Reviewed head:** [`ec0b38c4a19`](https://github.com/ROCm/rocm-libraries/commit/ec0b38c4a195f974aa29078bef66612005c4ba15)
- **Base:** [`ed07770a5a8`](https://github.com/ROCm/rocm-libraries/commit/ed07770a5a89ffb136e415044fd19f1f5abc5c1e), the head of #16275, which this PR is stacked on
- **Scope:** independent review of the seven commits this PR adds over #16275 (13 files): `hipblaslt._core.ext`, `Algo` UID/index/workspace fields, `matmul()`'s `matmulIsAlgoSupported` enforcement, `src/hipblaslt/_ext.py`, `src/hipblaslt/_loader.py`'s import-error explanation, docs, and tests. Correctness and code quality. Existing PR reviews, inline threads, and discussion were not read.
- **Suggestion branch:** [`review/pr17568-suggestions`](https://github.com/newling/rocm-libraries/tree/review/pr17568-suggestions), based on the reviewed head ([changes](https://github.com/newling/rocm-libraries/compare/ec0b38c4a195f974aa29078bef66612005c4ba15...c1597ed5b2bdbac6d665f1328b255c85da4c09d0))

| Item | Commit |
| --- | --- |
| Three workspace tests in `tests/test_ext.py` fail on gfx1201 | [`60f478294a0`](https://github.com/newling/rocm-libraries/commit/60f478294a0733e9698cfe98cc69f99cc32f2174) |
| `ext.matmul_is_algo_supported()` approves layouts and descriptors that `matmul()` refuses | [`e0a13a2ebce`](https://github.com/newling/rocm-libraries/commit/e0a13a2ebce82762774e59b6af5a225893c606a7) |
| Validate argument types in `format_uid()` and `parse_uid()` (suggestion) | [`ec229e8580c`](https://github.com/newling/rocm-libraries/commit/ec229e8580c59db10ec59d14775cb6cf47bd3d49) |
| Gate the listed-solution `NOT_SUPPORTED` message and require matching sizes for fixed-point emulation (suggestion) | [`09e8431fdbc`](https://github.com/newling/rocm-libraries/commit/09e8431fdbc2424c8991373ff8830f04161fbfb3) |
| Direct standard-library includes and empty-symbol guard (suggestion) | [`c1597ed5b2b`](https://github.com/newling/rocm-libraries/commit/c1597ed5b2bdbac6d665f1328b255c85da4c09d0) |

## Tests

Built against TheRock nightly `10.4.0a20261216` with `device-gfx1201` and tested on a Radeon AI PRO R9700 (`gfx1201`) with `HIPBLASLT_PY_REQUIRE_GPU=1`.

- **Reviewed head (`ec0b38c4a19`):** 486 passed, **3 failed**, 15 skipped on GPU; 335 passed, 15 skipped on the CPU-only lane (`HIP_VISIBLE_DEVICES=-1`, `-m "not gpu"`). All three GPU failures are in `tests/test_ext.py` (`test_matmul_holds_a_solution_to_the_workspace_this_problem_needs`, `test_a_check_made_for_another_problem_doesnt_carry_over`, `test_a_recommendation_is_checked_against_the_problem_it_runs`). The README example passes.
- **Suggestion branch (`c1597ed5b2b`):** 496 passed, 15 skipped on GPU; 335 passed, 15 skipped on the CPU-only lane. The README example passes. Each new regression test was verified to fail against the reviewed head's built extension before rebuilding with its fix. `csrc/matmul.hpp` compiles standalone with `g++ -std=c++17 -fsyntax-only`. Pinned `clang-format` 18.1.4, `black`, and `git diff --check` pass.
- **Validation limits:** GPU testing ran on `gfx1201` only. Fixed-point emulation (`COMPUTE_32F_EMULATED_FIXEDPOINT` / `COMPUTE_64F_EMULATED_FIXEDPOINT`) does not activate on `gfx1201`, so the emulation workspace reuse path was inspected from hipBLASLt's source rather than exercised on hardware that runs emulation. Windows import-error handling was covered only by the existing unit tests.

## Summary

The PR adds a thin `hipblaslt._core.ext` submodule wrapping `hipblaslt-ext.hpp`'s solution-index and SolutionUID APIs, attaches `solution_index`, `solution_uid`, and `checked_workspace` to `Algo`, and adds `all_algos_for()`, `find_algo_by_uid()`, `format_uid()`, and `parse_uid()`. Factoring the shared `Algo`, `HeuristicResult`, scale-type, and scalar-conversion code into `csrc/matmul.hpp` keeps `matmul.cpp` and `ext.cpp` cleanly decoupled.

Several design choices hold up well under inspection:

- `matmul()` checks every solution (heuristic or listed) against its own descriptor, layouts, `alpha`, and `beta` via `hipblaslt_ext::matmulIsAlgoSupported`, enforcing the workspace reported for that call rather than trusting a listing's `workspace_size` or an earlier `checked_workspace`.
- Known disagreements between `heuristic()` and `matmulIsAlgoSupported` (TF32 falling back to FP32 kernels, and ROW-order `A`/`B`) are narrowly scoped to heuristic recommendations and keep the full recorded-size check when the fallback fires, preserving #16275's out-of-bounds reuse protection (verified on `gfx1201`: the 256x256x256 fp16 top pick still fails with `ValueError` at 4x256x256).
- The base62 alphabet and `0u` encoding in `csrc/matmul.cpp` and `src/hipblaslt/_ext.py` match `projects/hipblaslt/docs/solution-uid.md` and `SolutionIdGen.py`, and `find_algo_by_uid()` rejects UID 0 and duplicate matches.
- `explain_core_import_error()` attributes Linux undefined-symbol errors to `libhipblaslt` only when the missing symbol names `hipblaslt`, leaving unrelated library errors intact.

Two defects showed up in testing and contract probes on `gfx1201`: three workspace tests in `tests/test_ext.py` assume every architecture has workspace-requiring/growing `float16` NN solutions at fixed shapes and fail on `gfx1201`, and `ext.matmul_is_algo_supported()` omits `matmul()`'s layout and `AUX`-stride checks and converts `alpha`/`beta` after descriptor checks, allowing it to approve problems that `matmul()` immediately refuses.

## Actionable items

### Three workspace tests in `tests/test_ext.py` fail on gfx1201

[`tests/test_ext.py:221`](https://github.com/ROCm/rocm-libraries/blob/ec0b38c4a195f974aa29078bef66612005c4ba15/projects/hipblaslt/python/tests/test_ext.py#L221), [`tests/test_ext.py:247`](https://github.com/ROCm/rocm-libraries/blob/ec0b38c4a195f974aa29078bef66612005c4ba15/projects/hipblaslt/python/tests/test_ext.py#L247), [`tests/test_ext.py:433`](https://github.com/ROCm/rocm-libraries/blob/ec0b38c4a195f974aa29078bef66612005c4ba15/projects/hipblaslt/python/tests/test_ext.py#L433)

All three workspace-enforcement tests hardcode `float16` NN (`op_a="N", op_b="N"`) at fixed shapes and fail on `gfx1201` with TheRock nightly `10.4.0a20261216`:

- `test_matmul_holds_a_solution_to_the_workspace_this_problem_needs` fails with `no listed solution needs more workspace than its listing says`: all 702 listed `float16` NN solutions on `gfx1201` report `0` bytes at `256x256x256`.
- `test_a_check_made_for_another_problem_doesnt_carry_over` fails with `no solution needs more workspace for the bigger problem`: all 702 listed `float16` NN solutions report `0` bytes at both `256x256x256` and `2048x2048x256`.
- `test_a_recommendation_is_checked_against_the_problem_it_runs` fails with `AssertionError: no recommendation needs more workspace for the bigger problem`: across all four small `float16` NN shapes (`64x64x1024`, `128x128x4096`, `32x32x2048`, `64x128x8192`), none of the recommended solutions requires strictly more workspace at `256x256x8192` (each either needs `0` at both shapes, `524288` at both shapes, or drops from `65536` to `0`).

On `gfx1201`, `float16` NN at `256x256x8192` (12 listed solutions needing up to 4 MiB), `float16` TN (13 listed solutions at `256x256x256`, 31 growing recommendations for `256x256x8192`), and `float32` NN (30 listed solutions growing from 1-2 MiB at `256x256x256` to 64-128 MiB at `2048x2048x256`, and 120 growing recommendations for `256x256x8192`) all exercise the exact same workspace protections.

[`60f478294a0`](https://github.com/newling/rocm-libraries/commit/60f478294a0733e9698cfe98cc69f99cc32f2174) keeps the existing `float16` NN shapes first (so architectures where they already match do no extra work) and falls back across `(float16, TN)` and `(float32, NN)` (plus `float16` NN at `256x256x8192` for `_needs_more_than_listed`), and stops `test_a_recommendation_is_checked_against_the_problem_it_runs` as soon as both `grew` and `shrank` are exercised. All 34 tests in `tests/test_ext.py` pass on `gfx1201` with this change.

### `ext.matmul_is_algo_supported()` approves layouts and descriptors that `matmul()` refuses

[`csrc/ext.cpp:94`](https://github.com/ROCm/rocm-libraries/blob/ec0b38c4a195f974aa29078bef66612005c4ba15/projects/hipblaslt/python/csrc/ext.cpp#L94), [`csrc/matmul.cpp:323`](https://github.com/ROCm/rocm-libraries/blob/ec0b38c4a195f974aa29078bef66612005c4ba15/projects/hipblaslt/python/csrc/matmul.cpp#L323), [`csrc/matmul.cpp:348`](https://github.com/ROCm/rocm-libraries/blob/ec0b38c4a195f974aa29078bef66612005c4ba15/projects/hipblaslt/python/csrc/matmul.cpp#L348)

`DESIGN.md` states that `ext.matmul_is_algo_supported()` applies `matmul()`'s checks first "so it never approves what `matmul()` would refuse." Five concrete cases break that contract on `gfx1201` (all returning `0` bytes and setting `checked_workspace = 0` from `ext.matmul_is_algo_supported()`, then failing with `ValueError` in `matmul()`):

- `BatchMode.POINTER_ARRAY` on a layout (`matmul()` supports only `STRIDED`).
- A leading dimension smaller than the matrix (`MatrixLayout(R_16F, 256, 256, 1)`).
- Overlapping `D` batches (`BATCH_COUNT = 2`, `STRIDED_BATCH_OFFSET = 1`).
- An `AUX`-using epilogue whose implied stride overflows 32 bits (`EPILOGUE = RELU_AUX`, non-null `EPILOGUE_AUX_POINTER`, `EPILOGUE_AUX_LD = 2^31`, `EPILOGUE_AUX_BATCH_STRIDE = 0`; 1 of 702 listed fp16 NN solutions on `gfx1201` returns `0`).
- A `numbers.Real` `alpha` or `beta` whose `__float__` mutates `desc` or a layout: `ext.cpp:97-101` runs `check_pointer_mode` and `check_dimensions` before `scalar(alpha)` / `scalar(beta)`, whereas `matmul()` deliberately converts scalars first so Python callbacks cannot invalidate earlier checks.

In addition, swizzled orders (`COL16_4R32`, etc.) reach hipBLASLt and raise `HipblasLtError: HIPBLAS_STATUS_INTERNAL_ERROR` instead of `ValueError`, and two error paths still hardcode the `"matmul: "` prefix when called from `matmul_is_algo_supported`: `check_dimensions()` (`matmul.cpp:369-379`) and the non-integer `Fraction` guard in `scalar()` (`matmul.cpp:323`).

[`e0a13a2ebce`](https://github.com/newling/rocm-libraries/commit/e0a13a2ebce82762774e59b6af5a225893c606a7) splits the buffer-independent checks out of `check_operand()` into a shared `check_layout()` helper (which still accepts `Order.ROW` for `A` and `B`, so ROW-order operands continue to reach `matmulIsAlgoSupported` and raise `HipblasLtError: NOT_SUPPORTED` as tested), adds `caller` to `check_dimensions()` and fixes `scalar()`'s hardcoded prefix, and updates `ext.cpp::matmul_is_algo_supported()` to convert `alpha` and `beta` before calling `check_pointer_mode`, `check_layout` (for `A`/`B`/`C`/`D`), `check_dimensions`, and `check_aux_stride`. It also updates the corresponding sentence in `DESIGN.md` and adds regression tests in `tests/test_ext.py` (all 7 new checks fail against the reviewed head and pass with the fix).

## Suggestions

### Validate argument types in `format_uid()` and `parse_uid()`

[`src/hipblaslt/_ext.py:14`](https://github.com/ROCm/rocm-libraries/blob/ec0b38c4a195f974aa29078bef66612005c4ba15/projects/hipblaslt/python/src/hipblaslt/_ext.py#L14), [`src/hipblaslt/_ext.py:26`](https://github.com/ROCm/rocm-libraries/blob/ec0b38c4a195f974aa29078bef66612005c4ba15/projects/hipblaslt/python/src/hipblaslt/_ext.py#L26)

`find_algo_by_uid()` explicitly refuses `bool` and non-`int` UIDs with `TypeError`, but public `format_uid()` does not: `format_uid(True)` returns `"0u1"`, `format_uid(False)` returns `"0u0"`, and `format_uid(3.0)` fails inside `_BASE62[r]` with `TypeError: string indices must be integers, not 'float'`. Similarly, `parse_uid(b"0u3E")` raises `ValueError` and `parse_uid(123)` fails on `text[:2]` with `TypeError: 'int' object is not subscriptable`. [`ec229e8580c`](https://github.com/newling/rocm-libraries/commit/ec229e8580c59db10ec59d14775cb6cf47bd3d49) adds explicit `isinstance` guards in both functions and extends `test_uid_text_is_checked`.

### Gate the listed-solution `NOT_SUPPORTED` message and require matching sizes for fixed-point emulation

[`csrc/matmul.cpp:667`](https://github.com/ROCm/rocm-libraries/blob/ec0b38c4a195f974aa29078bef66612005c4ba15/projects/hipblaslt/python/csrc/matmul.cpp#L667), [`csrc/matmul.cpp:676`](https://github.com/ROCm/rocm-libraries/blob/ec0b38c4a195f974aa29078bef66612005c4ba15/projects/hipblaslt/python/csrc/matmul.cpp#L676)

Two small guards tighten `matmul()`'s post-check logic:

1. Line 667 catches `status == HIPBLAS_STATUS_NOT_SUPPORTED` unconditionally after the `known_disagreement` branch, so if a heuristic recommendation ever gets `HIPBLAS_STATUS_NOT_SUPPORTED` for a reason other than ROW-order `A`/`B`, the error message still calls it a "listed solution" and advises "use one heuristic() recommends". Gating that branch on `!result.algo.heuristic_rank` lets unexpected heuristic `NOT_SUPPORTED` statuses report through `check_status()`.
2. For fixed-point emulation (`COMPUTE_32F_EMULATED_FIXEDPOINT` / `COMPUTE_64F_EMULATED_FIXEDPOINT`), `hipblasLtMatmulAlgoGetHeuristic` overrides `workspaceSize` with `fixedPointEmulationWorkspaceSize(...)` for the heuristic's `(m, n, k)` (`library/src/amd_detail/hipblaslt.cpp:1648-1652`), while `matmulIsAlgoSupported` checks only the native kernel (`rocblaslt_auxiliary.cpp:3518`). Reusing a heuristic result from a smaller problem at a larger size passes `matmulIsAlgoSupported` with `HIPBLAS_STATUS_SUCCESS`, computes `need = std::max(need, result.workspace_size)` using the smaller problem's emulation workspace, and skips `check_problem(*result.problem, *now, true)` because `status == HIPBLAS_STATUS_SUCCESS`. On hardware where fixed-point emulation activates, `hipblasLtMatmul` would then see an undersized workspace and fall back to the native kernel (`rocblaslt_mat.cpp:166-225`). Requiring matching sizes for fixed-point emulation heuristic results (`status != HIPBLAS_STATUS_SUCCESS || emulated`) closes that gap consistently with the TF32 and ROW-order fallbacks.

[`09e8431fdbc`](https://github.com/newling/rocm-libraries/commit/09e8431fdbc2424c8991373ff8830f04161fbfb3) applies both guards and adds `test_an_emulated_fixedpoint_recommendation_is_refused_at_another_size` (which fails against the reviewed head and passes with the fix; note that emulation itself does not activate on `gfx1201`).

### Direct standard-library includes and empty-symbol guard

[`csrc/matmul.hpp:12`](https://github.com/ROCm/rocm-libraries/blob/ec0b38c4a195f974aa29078bef66612005c4ba15/projects/hipblaslt/python/csrc/matmul.hpp#L12), [`csrc/ext.cpp:18`](https://github.com/ROCm/rocm-libraries/blob/ec0b38c4a195f974aa29078bef66612005c4ba15/projects/hipblaslt/python/csrc/ext.cpp#L18), [`src/hipblaslt/_loader.py:1140`](https://github.com/ROCm/rocm-libraries/blob/ec0b38c4a195f974aa29078bef66612005c4ba15/projects/hipblaslt/python/src/hipblaslt/_loader.py#L1140)

- `csrc/matmul.hpp` uses `size_t` without directly including `<cstddef>`, and `csrc/ext.cpp` uses `size_t` and `uint64_t` without directly including `<cstddef>` / `<cstdint>` while including unused `<string>`.
- `explain_core_import_error()` indexes `text.split("undefined symbol:", 1)[1].split()[0]`, which would raise `IndexError` if an `ImportError` message ended immediately after `"undefined symbol:"`.

[`c1597ed5b2b`](https://github.com/newling/rocm-libraries/commit/c1597ed5b2bdbac6d665f1328b255c85da4c09d0) adds the direct standard-library includes, drops `<string>` from `ext.cpp`, and guards empty tokens after `"undefined symbol:"` with a unit check.

### Drop or guard `gemm_type=GROUPED_GEMM` in `find_algo_by_uid()`

[`src/hipblaslt/_ext.py:73`](https://github.com/ROCm/rocm-libraries/blob/ec0b38c4a195f974aa29078bef66612005c4ba15/projects/hipblaslt/python/src/hipblaslt/_ext.py#L73)

`find_algo_by_uid()` accepts `gemm_type: GemmType = GemmType.GEMM`, lists via `all_algos_for(..., gemm_type)`, and then validates the match with `_core.ext.matmul_is_algo_supported()`, which only validates single-GEMM (`ContractionProblemGemm`) problems. On `gfx1201` for `float16` NN `256x256x256`, `all_algos_for(..., gemm_type=GemmType.GROUPED_GEMM)` returns 682 solutions, and `matmul_is_algo_supported()` rejects 665 of them (approving only the 17 that also appear in the regular `GEMM` listing). Since grouped GEMM layouts and launch are not bound yet, either omitting `gemm_type` from `find_algo_by_uid()` until grouped GEMM is bound or explicitly rejecting `GemmType.GROUPED_GEMM` would avoid misleading `"doesn't support this problem"` errors on grouped-only UIDs. Left unimplemented because changing the public signature or exception policy is a decision for the author.

## Commentary

- The PR description still carries the bold notice "This is a draft until the pinned nightly has `getUidFromAlgo`" even though the PR is no longer a draft and the Test Result section notes the nightly pin moved in #18003.

---

The suggestion branch [`review/pr17568-suggestions`](https://github.com/newling/rocm-libraries/tree/review/pr17568-suggestions) holds the five commits listed above on top of `ec0b38c4a19`. Local GPU validation ran on `gfx1201` only, so fixed-point emulation runtime behavior and non-`gfx1201` catalogs were not executed locally; the `find_algo_by_uid(..., gemm_type=GROUPED_GEMM)` API choice is left unimplemented for the author.
