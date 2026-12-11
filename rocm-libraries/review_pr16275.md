> This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-libraries#16275](https://github.com/ROCm/rocm-libraries/pull/16275)

- **Reviewed head:** [`34a39b19288`](https://github.com/ROCm/rocm-libraries/commit/34a39b19288848ee39decdf68e2b045faefef41f)
- **Base:** [`3a2535d7e79`](https://github.com/ROCm/rocm-libraries/commit/3a2535d7e793fbd56a48d766a4e789a0531d826c), the current head of #16273, which this PR is stacked on
- **Scope:** independent review of the seven commits this PR adds over #16273 (15 files): `heuristic()`, `matmul()` and its checks, `DeviceArray.empty()`, `MatmulDesc.compute_type`/`scale_type`, `gemm()`, the docs and the tests. Correctness and code quality. The PR's comments were not read.
- **Suggestion branch:** [`review/pr16275-suggestions`](https://github.com/newling/rocm-libraries/tree/review/pr16275-suggestions), based on the reviewed head ([changes](https://github.com/newling/rocm-libraries/compare/34a39b19288848ee39decdf68e2b045faefef41f...cc4cbf953848847912f350c045e9e321afce7a6e))

| Item | Commit |
| --- | --- |
| Refuse an operand type `matmul()` can't size-check | [`cc4cbf95384`](https://github.com/newling/rocm-libraries/commit/cc4cbf953848847912f350c045e9e321afce7a6e) |

## Tests

The bindings were built with `scripts/ci_lane.sh` against the pinned nightly `10.4.0a20261207` with the `gfx1201` device wheel, and tested on a local gfx1201 GPU with `HIPBLASLT_PY_REQUIRE_GPU=1`. Both the reviewed head and the suggestion branch gave 410 passed, 15 skipped and 1 xfailed, matching the description. The README's `matmul()` example runs as written. Root `pre-commit` passes on the suggestion commit. The PR's own `pre-commit` check fails on the trailing blank line in `csrc/init.hpp` that it inherits from #16273, and the first item of the #16273 review fixes it.

## Summary

The two failures the description starts from are handled where they arise. `check_scale_type` ties the scale type to the compute type before any scalar is converted, so a `COMPUTE_64F` descriptor can't receive a float32 alpha. The workspace size passed to hipBLASLt is always the buffer's own. `check_operand` computes the last byte each layout reaches with overflow checks, refuses the layouts it can't reason about (pointer-array batches, swizzled orders), and refuses D batches that overlap while still allowing interleaved batches and a C shared by every batch. Working the overlap rule by hand on a few stride and leading-dimension combinations near its boundary, it refused each one whose batches share an element and accepted the interleaved ones. It can also refuse some disjoint layouts, which is the safe direction. Caching the compute and scale types in `MatmulDesc` is necessary, because hipBLASLt, unlike cuBLASLt, has no descriptor attribute that reads them back, so the cached values can't go stale through `set_attribute`.

`gemm()` passes its uninitialized output as C with `beta = 0`. A probe filled C and D with NaN and ran every solution the heuristic returned for 64x64x64 float32 (32), float16 (32) and float64 (1) with `beta = 0`, and no output contained a NaN, so the kernels don't read C when beta is zero.

Holding the GIL through `hipblasLtMatmul` and the stream synchronization is also what keeps another Python thread from calling `free()` on an operand mid-GEMM, so it shouldn't be released there without adding the copies' locking to `matmul()`.

## Actionable items

None beyond the inherited `pre-commit` failure, which is fixed in #16273's review.

## Suggestions

### Refuse an operand type `matmul()` can't size-check

[`csrc/matmul.cpp:322`](https://github.com/ROCm/rocm-libraries/blob/34a39b19288848ee39decdf68e2b045faefef41f/projects/hipblaslt/python/csrc/matmul.cpp#L322)

`check_operand` skips the size check when `host_itemsize(type)` is 0 (`if(itemsize && ...)`). That can't happen today, since `from_numpy` and `empty()` both refuse a type outside `host_types()`. The description and `DESIGN.md` name fp4, fp6 and int4 as the next types, and those are packed, so the natural first step of adding one to `empty()` without a byte size would silently switch off the check that keeps `matmul()` from writing past an allocation. Refusing the zero case makes that a visible error instead.

[`cc4cbf95384`](https://github.com/newling/rocm-libraries/commit/cc4cbf953848847912f350c045e9e321afce7a6e) raises `ValueError` ("... has type DataType.R_4F_E2M1, whose size matmul() can't check") and removes the `itemsize &&` guard. The new branch is unreachable today, so the commit has no test of its own.

## Commentary

As in #16273, the description's "`matmul()` checks, before calling `hipblasLtMatmul`:" bullet is missing the list that should follow it.
