> This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-libraries#16275](https://github.com/ROCm/rocm-libraries/pull/16275)

- **Reviewed head:** [`72c7f89dda0`](https://github.com/ROCm/rocm-libraries/commit/72c7f89dda054a1a902cfd40b8561fe6682bb2d5)
- **Base:** [`ed70c7292c8`](https://github.com/ROCm/rocm-libraries/commit/ed70c7292c8d9d83e427f5cf635d08f16532b56c), the current head of #16273, which this PR is stacked on
- **Scope:** independent review of the eight commits this PR adds over #16273 (15 files): `heuristic()`, `matmul()` and its checks, `DeviceArray.empty()`, `MatmulDesc.compute_type`/`scale_type`, `gemm()`, the docs and the tests. Correctness and code quality. The PR's comments were not read. This revision replaces an earlier, unposted version of this review written for `34a39b19288`.
- **Suggestion branch:** [`review/pr16275-suggestions-v2`](https://github.com/newling/rocm-libraries/tree/review/pr16275-suggestions-v2), based on the reviewed head ([changes](https://github.com/newling/rocm-libraries/compare/72c7f89dda054a1a902cfd40b8561fe6682bb2d5...4511f7708b33e32a568a7864a0eca5dcaa93cb37))

| Item | Commit |
| --- | --- |
| A heuristic result can be run at another size, and can read out of bounds | [`b77bda87aca`](https://github.com/newling/rocm-libraries/commit/b77bda87aca8641b9cc0b38c6f8d59753b5bc6f2) |
| D, or the workspace, can be the same buffer as an input | [`18425753599`](https://github.com/newling/rocm-libraries/commit/18425753599d69f26c466d8dfb4e3208efd66117) |
| Refuse an operand type `matmul()` can't size-check (suggestion) | [`4511f7708b3`](https://github.com/newling/rocm-libraries/commit/4511f7708b33e32a568a7864a0eca5dcaa93cb37) |

## Tests

The bindings were built against TheRock nightly `10.4.0a20261207` with the `gfx1201` device wheel and tested on a Radeon AI PRO R9700 (gfx1201) with `HIPBLASLT_PY_REQUIRE_GPU=1`. The reviewed head gave 433 passed, 15 skipped and 1 xfailed, matching the description, and the suggestion branch gave 438 passed, 15 skipped and 1 xfailed. The CPU-lane selection (`HIP_VISIBLE_DEVICES=-1`, `-m 'not gpu'`) gave 319 passed, 15 skipped and 1 xfailed on the suggestion branch. All five new tests fail against the reviewed head's `matmul.cpp`, without a fault. The README's `matmul()` example runs as written. The pinned clang-format 18.1.4 and black 25.12.0 pass on the suggestion commits.

## Summary

The PR turns the prototype's two silent failures into refusals at the point where they arise. `check_scale_type` ties the scale type to the compute type before any scalar is converted, so a `COMPUTE_64F` descriptor can't receive a float32 alpha. The size passed to hipBLASLt is always the workspace buffer's own. `check_operand` computes the last byte each layout reaches with overflow checks and refuses the layouts it can't model. Its D-overlap rule is exact at both ends: batches are accepted when the stride covers a whole matrix, or when every batch fits in its own rows of the shared leading dimension. Caching the compute and scale types in `MatmulDesc` is necessary, because hipBLASLt has no attribute that reads them back. The threading design holds up: `matmul()` releases the GIL before it takes the array locks, in address order, and calls `raw()` only after the locks are held. A `free()` that slips in between the checks and the locks therefore produces the "has been freed" error instead of a launch on freed memory.

The checks assume that each recorded fact is enough to make a call safe. Both items below are places where that assumption fails on real kernels. A heuristic result is checked against the problem type but not the sizes it was chosen for, and only the C/D pair is checked for buffer sharing.

## Actionable items

### A heuristic result can be run at another size, and can read out of bounds

[`csrc/matmul.cpp:47`](https://github.com/ROCm/rocm-libraries/blob/72c7f89dda054a1a902cfd40b8561fe6682bb2d5/projects/hipblaslt/python/csrc/matmul.cpp#L47), [`csrc/matmul.cpp:511`](https://github.com/ROCm/rocm-libraries/blob/72c7f89dda054a1a902cfd40b8561fe6682bb2d5/projects/hipblaslt/python/csrc/matmul.cpp#L511)

`ProblemType` records the transposes, epilogue, compute and scale types, and each operand's type and order. `matmul()` refuses a result only when one of those changes, so a result chosen for one size runs at any other. hipBLASLt does not recheck a solution's problem predicates when `hipblasLtMatmul` receives an algo, except for hand-written kernels ([`checkHandwrittenKernelPredicates`](https://github.com/ROCm/rocm-libraries/blob/72c7f89dda054a1a902cfd40b8561fe6682bb2d5/projects/hipblaslt/library/src/amd_detail/rocblaslt/src/tensile_host.cpp#L4090)). A generated kernel only gets its workspace size checked ([`tensile_host.cpp:7281`](https://github.com/ROCm/rocm-libraries/blob/72c7f89dda054a1a902cfd40b8561fe6682bb2d5/projects/hipblaslt/library/src/amd_detail/rocblaslt/src/tensile_host.cpp#L7281)). The PR's own TRANSB test relies on the same fact.

On gfx1201, the heuristic's top fp16 result for 256x256x256 (`Cijk_Ailk_Bljk_HHS_BH_Bias_HA_S_SAV_UserArgs_MT16x16x32_..._GRVWA8_...`) passes every `matmul()` check at 4x256x256 and then faults with `HSA_STATUS_ERROR_MEMORY_FAULT`. The HIP context is lost, so every later call in the process fails, including `hipMalloc`. The same happens at m = 1 and m = 2, and at m = 4 with `lda = 8`. All 64 results run correctly at m = 8. Results chosen at m = 1, 2, 4, 7 and 8 themselves are all correct, so the fault comes from the reuse. The reproducer is in the appendix.

[`b77bda87aca`](https://github.com/newling/rocm-libraries/commit/b77bda87aca8641b9cc0b38c6f8d59753b5bc6f2) records each layout's rows, columns, leading dimension, batch count and batch stride with the existing fields, so a result runs only on the problem `heuristic()` approved. It replaces the parallel `problem_fields`/`values` arrays with a list of named values, so the refusal names the field that changed ("A's rows has changed since"). The commit adds `test_a_result_for_another_size_is_refused` and updates the `DESIGN.md` bullet. The PR description's "A heuristic result is for one problem type" bullet would need the same update.

A broader alternative is to keep sizes out of the record and call `hipblaslt_ext::matmulIsAlgoSupported`, which hipBLASLt documents for checking a heuristic algo against a problem. In a probe, it refused the m = 4 reuse and the TRANSB change, but it accepted a changed EPILOGUE, which the bindings' record catches. It also returns `NOT_SUPPORTED` for any ROW-order layout, so the bindings would have to repeat `hipblasLtMatmul`'s ROW-to-column-major rewrite before calling it. Recording the exact problem keeps one mechanism, at the cost that one result can't be tried at several sizes without asking `heuristic()` again.

### D, or the workspace, can be the same buffer as an input

[`csrc/matmul.cpp:454`](https://github.com/ROCm/rocm-libraries/blob/72c7f89dda054a1a902cfd40b8561fe6682bb2d5/projects/hipblaslt/python/csrc/matmul.cpp#L454)

`check_in_place` refuses C and D sharing a buffer under different layouts, and nothing else checks buffer sharing. The GEMM writes D, and the workspace, while other workgroups still read A, B and C, so on gfx1201 some solutions give a wrong D with no error:

- With D the same `DeviceArray` as A, 4 of the 16 float32 512x512x512 solutions are wrong (ranks 6, 12, 13 and 14, with maximum errors from 257 to 1.8e4).
- With D the same as B, 2 of the 16 are wrong.
- With the workspace the same as D, 2 of 8 split-K fp16 solutions for 256x256x65536 are wrong.

[`18425753599`](https://github.com/newling/rocm-libraries/commit/18425753599d69f26c466d8dfb4e3208efd66117) renames `check_in_place` to `check_shared_buffers`. It refuses D as A or B and the workspace as any operand, and keeps the C/D rule. Since each `DeviceArray` owns its memory, comparing array identities is exact. The commit adds a parametrized test and a sentence to `DESIGN.md`.

## Suggestions

### Refuse an operand type `matmul()` can't size-check

[`csrc/matmul.cpp:411`](https://github.com/ROCm/rocm-libraries/blob/72c7f89dda054a1a902cfd40b8561fe6682bb2d5/projects/hipblaslt/python/csrc/matmul.cpp#L411)

`check_operand` skips the size check when `host_itemsize(type)` is 0 (`if(itemsize && ...)`). That can't happen today, since `from_numpy` and `empty()` both refuse a type outside `host_types()`. `DESIGN.md` names fp4, fp6 and int4 as unsupported because they're packed, so adding one to `empty()` without a byte size would silently switch off the check that keeps `matmul()` from writing past an allocation. Refusing the zero case makes that a visible error instead. [`4511f7708b3`](https://github.com/newling/rocm-libraries/commit/4511f7708b33e32a568a7864a0eca5dcaa93cb37) raises `ValueError` ("... has type DataType.R_4F_E2M1, whose size matmul() can't check") and removes the `itemsize &&` guard. The new branch is unreachable today, so the commit has no test of its own.

## Appendix: reproducers

Both scripts need a GPU and the built bindings. At the reviewed head, the first faults the GPU and the second prints the maximum error for each solution. With [`b77bda87aca`](https://github.com/newling/rocm-libraries/commit/b77bda87aca8641b9cc0b38c6f8d59753b5bc6f2) and [`18425753599`](https://github.com/newling/rocm-libraries/commit/18425753599d69f26c466d8dfb4e3208efd66117), each raises `ValueError` instead.

```python
# A result for 256x256x256 run at 4x256x256.
import hipblaslt

c = hipblaslt._core
t = c.DataType.R_16F


def layouts(m, n, k):
    return (c.MatrixLayout(t, m, k, m), c.MatrixLayout(t, k, n, k),
            c.MatrixLayout(t, m, n, m), c.MatrixLayout(t, m, n, m))


with c.Handle() as handle:
    desc = c.MatmulDesc(c.ComputeType.COMPUTE_32F, c.DataType.R_32F)
    pref = c.Preference()
    pref.set_attribute(c.PreferenceAttr.MAX_WORKSPACE_BYTES, 64 << 20)
    r = c.heuristic(handle, desc, *layouts(256, 256, 256), pref)[0]
    m, n, k = 4, 256, 256  # the same problem type at another size
    la, lb, lc, ld = layouts(m, n, k)
    da, db, dd = (c.DeviceArray.empty([x], t) for x in (m * k, k * n, m * n))
    ws = c.DeviceArray.empty([r.workspace_size], c.DataType.R_8I) if r.workspace_size else None
    c.matmul(handle, desc, 1.0, da, la, db, lb, 0.0, dd, lc, dd, ld, r, ws)
```

```python
# D passed as the same DeviceArray as A.
import numpy as np
import hipblaslt

c = hipblaslt._core
t = c.DataType.R_32F
n = 512
rng = np.random.default_rng(3)
a = rng.uniform(-1, 1, (n, n)).astype(np.float32)
b = rng.uniform(-1, 1, (n, n)).astype(np.float32)
want = b.astype(np.float64) @ a  # column-major A @ B, stored as rows
with c.Handle() as handle:
    lay = c.MatrixLayout(t, n, n, n)
    desc = c.MatmulDesc(c.ComputeType.COMPUTE_32F, t)
    pref = c.Preference()
    pref.set_attribute(c.PreferenceAttr.MAX_WORKSPACE_BYTES, 64 << 20)
    for r in c.heuristic(handle, desc, lay, lay, lay, lay, pref, 16):
        da, db = hipblaslt.from_numpy(a), hipblaslt.from_numpy(b)
        ws = c.DeviceArray.empty([r.workspace_size], c.DataType.R_8I) if r.workspace_size else None
        c.matmul(handle, desc, 1.0, da, lay, db, lay, 0.0, da, lay, da, lay, r, ws)  # D is A
        print(r.algo.heuristic_rank, f"{np.abs(da.to_numpy() - want).max():.3g}")
```

The suggestion branch [`review/pr16275-suggestions-v2`](https://github.com/newling/rocm-libraries/tree/review/pr16275-suggestions-v2) holds the three commits above, on top of the reviewed head. Validation is limited to gfx1201. The fault and the wrong results come from specific gfx1201 solutions, and other architectures will choose different ones.
