> This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-libraries#16275](https://github.com/ROCm/rocm-libraries/pull/16275)

**Reviewed head:** [`d7beb20307b`](https://github.com/ROCm/rocm-libraries/commit/d7beb20307b608366590e91847e2200302bbde9f), the PR's 15 commits on top of #16273's head [`9d054af4cf5`](https://github.com/ROCm/rocm-libraries/commit/9d054af4cf509604fbdf98f3502d597a5706b9f9).

**Mode and scope:** an independent review of all 15 changed files, based on the description, the diff, the surrounding bindings, hipBLASLt's source, local GPU runs and CI. I didn't read the PR's review threads or discussion. Earlier agent reviews covered older heads: the [first review](https://github.com/newling/agent-public-reviews/blob/7da4ce93d1836ec4016b6fd94d6ea6c25cbafe9e/rocm-libraries/review_pr16275.md) and the [follow-up review](https://github.com/newling/agent-public-reviews/blob/4da78d18c88d9f38e3f2d5e71521721190e7e22e/rocm-libraries/review_pr16275_v2.md). This review doesn't re-examine their items, except where the actionable item below overlaps the follow-up's AUX finding.

**Suggestion branch:** [`review/pr16275-suggestions-v4`](https://github.com/newling/rocm-libraries/tree/review/pr16275-suggestions-v4), based on the reviewed head ([all four commits](https://github.com/newling/rocm-libraries/compare/d7beb20307b608366590e91847e2200302bbde9f...63aa14f122c5e3b8d9ac16b467e21c1b16bd83a2)).

| Commit | Item |
|---|---|
| [`27f4b9ac5e5`](https://github.com/newling/rocm-libraries/commit/27f4b9ac5e5f0303edc44399d409408498562d8a) | Actionable: refuse a heuristic result after any descriptor attribute changes |
| [`bcdccc5b088`](https://github.com/newling/rocm-libraries/commit/bcdccc5b0889256b19cb115632bf4dba58927d34) | Suggestion: a host function queued before a matmul can't use its objects |
| [`acb73f8dae5`](https://github.com/newling/rocm-libraries/commit/acb73f8dae57afda6f6ac0b589ccccebea676ac8) | Suggestion: point the README at code that runs |
| [`63aa14f122c`](https://github.com/newling/rocm-libraries/commit/63aa14f122c5e3b8d9ac16b467e21c1b16bd83a2) | Suggestion: include `<mutex>` in `matmul.cpp` |

## Tests

Both revisions were built against the pinned nightly 10.4.0a20261216 (gfx1201 kernels) with clang 23 and run on a Radeon AI PRO R9700 (gfx1201). At the reviewed head, `test_matmul.py`, `test_gemm_inputs.py`, `test_device_array.py`, `test_handle.py` and `test_descriptors.py` passed (257 passed, 5 skipped). At the suggestion tip, the same files passed (259 passed, 5 skipped), including two new tests that fail at the head. The CPU-lane run (`HIP_VISIBLE_DEVICES=-1`, `-m 'not gpu'`) also passed. In the full suite, both revisions fail the same six `test_library_loading.py` cases. Those failures come from this environment loading the host's HSA runtime next to the SDK's HIP runtime, and they don't involve this PR's files. Moving the launch back under the GIL makes `test_a_launch_that_waits_on_the_stream_doesnt_hold_the_gil` time out, so that test detects a regression of the newest change. pre-commit passed on the suggestion range. At the head, CI passed the bindings' Linux CPU, Linux gfx942 and Windows CPU lanes and pre-commit.

## Summary

`heuristic()` wraps hipBLASLt's ranked query and records the problem it was asked about. `matmul()` runs one chosen solution after a series of checks. Each check targets a way hipBLASLt would otherwise compute the wrong answer, or touch memory outside a buffer, without reporting an error. The checks cover:

- the scale type against the compute type, and the conversion of alpha and beta;
- the workspace size;
- each operand's type and extent, and the operands' shapes against each other;
- shared buffers and the computed AUX stride;
- whether the result still fits the problem.

`gemm()` is a thin convenience built on the two. The tests construct each of these cases directly. The numerical tolerances are derived error bounds, and the lock tests hold the GEMM behind a gate on the stream while they check that the lock is held. The locking holds together: every object's lock is taken without the GIL and in address order, the checks and the launch run under those locks, and the GIL is released for the launch and the wait.

The one correctness gap is the recorded problem. It names descriptor attributes by hand, and hipBLASLt doesn't check a generated kernel against the descriptor again at launch. An attribute missing from that list can therefore change under a recorded result.

## Actionable items

### A heuristic result can still run after a descriptor attribute it depends on changes

[`csrc/matmul.cpp:120`](https://github.com/ROCm/rocm-libraries/blob/d7beb20307b608366590e91847e2200302bbde9f/projects/hipblaslt/python/csrc/matmul.cpp#L120) (`problem_of`) records TRANSA, TRANSB, EPILOGUE, the A and B scale modes, and whether each of five pointers is set. It doesn't record the other attributes in the bindings' descriptor table, among them `EPILOGUE_AUX_DATA_TYPE`, `COMPUTE_INPUT_TYPE_A_EXT` and `COMPUTE_INPUT_TYPE_B_EXT`, `BIAS_DATA_TYPE`, `STREAMK_TILE_SCHEDULING_EXT` and `A_INT4_ENCODING_EXT`. When the caller supplies an algo, hipBLASLt checks problem predicates only for hand-written kernels ([`checkHandwrittenKernelPredicates`](https://github.com/ROCm/rocm-libraries/blob/d7beb20307b608366590e91847e2200302bbde9f/projects/hipblaslt/library/src/amd_detail/rocblaslt/src/tensile_host.cpp#L4111)). A generated kernel runs on whatever the descriptor says at launch time. On gfx1201 with the pinned nightly:

- **Narrower AUX type.** A result chosen for an FP16 `GELU_AUX` with an FP16 AUX still runs after `EPILOGUE_AUX_DATA_TYPE` is set to `R_8I` or `R_8F_E4M3`, though hipBLASLt returns no solution for either type. The kernel still writes FP16. Of the 4,096 bytes after the one-byte-per-element extent, 4,091 changed with `R_8I` and 4,082 with `R_8F_E4M3`. A caller who sizes the AUX buffer for the type the descriptor states gets an out-of-bounds write. The [appendix](#appendix-aux-overrun-reproduction) has a reproduction.
- **Wider AUX type.** With `R_32F` instead, the AUX output read as FP32 is off by about 2e4 times the largest pre-activation value. The follow-up review reported this case at an older head, and it is still present at this one.
- **Compute input types.** A result chosen for FP32 inputs still runs after both compute input types are set to `R_16F` or `R_16BF`. It computes at FP32 accuracy (relative error 1.8e-7), though a fresh query for that descriptor returns no solution.

Not every attribute missing from the list causes a problem. Switching `BIAS_DATA_TYPE` between `R_16F` and `R_32F` gave correct results, because the kernel takes the bias type at run time. The weakness is that the hand-written list decides, one attribute at a time, which changes are refused, and attributes added to hipBLASLt later start out unchecked.

[`27f4b9ac5e5`](https://github.com/newling/rocm-libraries/commit/27f4b9ac5e5f0303edc44399d409408498562d8a) derives the descriptor part of the record from the bindings' attribute table (`matmul_desc_values` in `descriptors.cpp`):

- It records every attribute in the table. A pointer counts only as set or unset, and an attribute this hipBLASLt can't read back records as -1, as before.
- `heuristic()` builds the names once, and `matmul()` compares only the values, so the check adds no measurable time (timings below).
- Two new tests cover the AUX type and the compute input type, and both fail at the head.
- `DESIGN.md` now says what's recorded.

As a result, changing any attribute after the query needs a new `heuristic()` call. That includes run-time arguments such as `EPILOGUE_ACT_ARG0_EXT`, which matches how layout sizes are already treated. One existing test, `test_an_aux_stride_hipblaslt_would_compute_past_32_bits_is_refused`, set the AUX pointer and `EPILOGUE_AUX_LD` after querying. It now queries after setting them, and still checks the same thing. If a narrower record is preferred, the minimum change is to add `EPILOGUE_AUX_DATA_TYPE` and the two compute input types to the hand-written list. Each attribute hipBLASLt adds later would then need its own decision.

<details><summary>Per-call matmul() time, 16x16x16 float32</summary>

Each entry is the mean time per call, in microseconds, over 2,000 calls after 200 warm-up calls. Rounds alternate between the two wheels, head first.

| Round | Head | Suggestion tip |
|---|---|---|
| 1 | 29.4, 29.0, 31.0, 30.6, 30.5 | 31.6, 30.6, 30.5, 30.7, 30.4 |
| 2 | 32.0, 30.8, 30.8, 30.8, 30.8 | 31.5, 30.5, 30.1, 30.3, 30.3 |
| 3 | 32.0, 31.0, 30.6, 30.5, 30.9 | 31.6, 30.6, 30.2, 30.2, 30.4 |

A first version of the fix built every name on each `matmul()` call. In a separate run of the same measurement, it took 33.6 to 38.7 microseconds per call against the head's 28.9 to 32.0, so the fix builds the names in `heuristic()` instead.

</details>

## Suggestions

### Say that a host function queued before a matmul can't use its objects

[`DESIGN.md:138`](https://github.com/ROCm/rocm-libraries/blob/d7beb20307b608366590e91847e2200302bbde9f/projects/hipblaslt/python/DESIGN.md?plain=1#L138). `matmul()` holds the handle, buffers, descriptor and layouts until the stream is done, which keeps them alive and unchanged while the GPU uses them. Suppose a Python host function is queued with `hipLaunchHostFunc` on the same stream ahead of the matmul and calls `A.copy_from_host(...)` to fill an input. That host function waits for A's lock while `matmul()` waits for the stream, and the probe hung until its 30-second timeout. The tests already queue Python host functions on streams, so users may try this pattern. [`bcdccc5b088`](https://github.com/newling/rocm-libraries/commit/bcdccc5b0889256b19cb115632bf4dba58927d34) adds one sentence about it to the Threads paragraph.

### Point the README at code that runs

[`README.md:66`](https://github.com/ROCm/rocm-libraries/blob/d7beb20307b608366590e91847e2200302bbde9f/projects/hipblaslt/python/README.md?plain=1#L66). The pinned-solution example runs as written today, but no test runs it, and the DeviceArray section from #16273 links to its tests rather than carrying an example. `gemm()`'s source is the same `heuristic()` and `matmul()` sequence with the same row-major mapping, and `test_every_heuristic_candidate_is_right` runs every candidate. [`acb73f8dae5`](https://github.com/newling/rocm-libraries/commit/acb73f8dae57afda6f6ac0b589ccccebea676ac8) replaces the code block with links to both.

### Include `<mutex>` directly in `matmul.cpp`

[`csrc/matmul.cpp:28`](https://github.com/ROCm/rocm-libraries/blob/d7beb20307b608366590e91847e2200302bbde9f/projects/hipblaslt/python/csrc/matmul.cpp#L28). `matmul.cpp` uses `std::mutex` and `std::unique_lock`, which it gets only through `descriptors.hpp`. It also includes `<map>`, which it doesn't use. [`63aa14f122c`](https://github.com/newling/rocm-libraries/commit/63aa14f122c5e3b8d9ac16b467e21c1b16bd83a2) fixes both.

### Bring the description up to date with the head

The "Threads and the stream" bullet says the launch runs with the GIL held and only the wait releases it, and it lists `HIPBLASLT_CHECK_SYNCHRONIZER=1` as a known limitation. At `d7beb20307b` the launch runs without the GIL, `DESIGN.md` says so, and `test_a_launch_that_waits_on_the_stream_doesnt_hold_the_gil` covers that case. The description's list of what a heuristic result records would also change with the actionable item.

## Commentary

The operand size check relies on hipBLASLt for three conditions, and all three hold:

- **Layout offset.** With the pinned nightly, a nonzero `MATRIX_LAYOUT_OFFSET` on a strided layout is refused with `HIPBLAS_STATUS_INVALID_VALUE`.
- **Batch counts.** In the source, hipBLASLt's argument validation requires A, B, C and D to have the same batch count ([`rocblaslt_mat_utils.hpp`](https://github.com/ROCm/rocm-libraries/blob/d7beb20307b608366590e91847e2200302bbde9f/projects/hipblaslt/library/src/amd_detail/rocblaslt/src/include/rocblaslt_mat_utils.hpp#L679)).
- **C with beta = 0.** No candidate read C. For float32, float16, bfloat16 and float64 at four shapes each, every heuristic candidate left D free of the NaN that C held. `gemm()` and the README rely on this when they pass an uninitialized D as C.

## Appendix: AUX overrun reproduction

Run with the bindings built at the reviewed head on a GPU that has an FP16 `GELU_AUX` solution.

```python
import numpy as np

import hipblaslt

c = hipblaslt._core
T, A = c.DataType, c.MatmulDescAttr
m = n = k = 64
rng = np.random.default_rng(4)
a, b = (rng.uniform(-1, 1, s).astype(np.float16) for s in ((m, k), (k, n)))
da, db = (hipblaslt.from_numpy(np.ascontiguousarray(x.T)) for x in (a, b))
la, lb, ld = (c.MatrixLayout(T.R_16F, r, cc, r) for r, cc in ((m, k), (k, n), (m, n)))
pref = c.Preference()
pref.set_attribute(c.PreferenceAttr.MAX_WORKSPACE_BYTES, 64 << 20)
extent = m * n  # bytes an R_8I AUX needs; the rest of the buffer is a 0x7f sentinel
aux = hipblaslt.from_numpy(np.full(2 * extent, 0x7F, np.int8))
desc = c.MatmulDesc(c.ComputeType.COMPUTE_32F, T.R_32F)
desc.set_attribute(A.EPILOGUE, c.Epilogue.GELU_AUX)
desc.set_attribute(A.EPILOGUE_AUX_POINTER, aux.ptr)
desc.set_attribute(A.EPILOGUE_AUX_LD, m)
desc.set_attribute(A.EPILOGUE_AUX_BATCH_STRIDE, m * n)
with c.Handle() as h:
    desc.set_attribute(A.EPILOGUE_AUX_DATA_TYPE, T.R_8I)
    print("results for an R_8I AUX:", len(c.heuristic(h, desc, la, lb, ld, ld, pref, 8)))
    desc.set_attribute(A.EPILOGUE_AUX_DATA_TYPE, T.R_16F)
    r = c.heuristic(h, desc, la, lb, ld, ld, pref, 1)[0]
    desc.set_attribute(A.EPILOGUE_AUX_DATA_TYPE, T.R_8I)
    dd = c.DeviceArray.empty([n, m], T.R_16F)
    ws = c.DeviceArray.empty([r.workspace_size], T.R_8I) if r.workspace_size else None
    c.matmul(h, desc, 1.0, da, la, db, lb, 0.0, dd, ld, dd, ld, r, ws)
    past = np.count_nonzero(aux.to_numpy().view(np.uint8)[extent:] != 0x7F)
    print(f"bytes changed past the R_8I extent: {past} of {extent}")
```

On gfx1201 at the reviewed head, it prints `results for an R_8I AUX: 0` and then `bytes changed past the R_8I extent: 4082 of 4096`. At the suggestion tip, `matmul()` raises `ValueError: ... EPILOGUE_AUX_DATA_TYPE has changed since; ask heuristic() again`.
