> This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-libraries#16275](https://github.com/ROCm/rocm-libraries/pull/16275)

Follow-up review of `ed07770a5a89ffb136e415044fd19f1f5abc5c1e` against `3c52017085c7140da74a3ec9c8795840ac84d509` from #16273. I read the 25 inline threads, their replies, the submitted review summaries, and both archived agent reviews. The two suggestion commits are based on the reviewed head. [Prior review](https://github.com/newling/agent-public-reviews/blob/7da4ce93d1836ec4016b6fd94d6ea6c25cbafe9e/rocm-libraries/review_pr16275.md) · [Suggestion branch](https://github.com/newling/rocm-libraries/tree/review/pr16275-suggestions-v3) · [Compare both fixes](https://github.com/newling/rocm-libraries/compare/ed07770a5a89ffb136e415044fd19f1f5abc5c1e...d319802272f1e3089e12708a4b5c9df8d6b1ba0f)

## Tests

The submitted head passed 114 focused matmul and GEMM tests on gfx1201 with the pinned `10.4.0a20261216` runtime. The new AUX regression failed against that build because it accepted the changed descriptor. The new handle test timed out after 15 seconds before the teardown fix. The suggestion branch built against the pinned nightly and passed all 172 tests in `test_matmul.py`, `test_gemm_inputs.py`, `test_device_array.py`, and `test_handle.py`, including both regressions. Changed-file hooks passed. The submitted head also passed the Linux CPU, gfx942, gfx950, Windows CPU, and Windows gfx1151 bindings jobs. [Component CI](https://github.com/ROCm/rocm-libraries/actions/runs/50110130776)

The local submitted wheel was built with `10.4.0a20261207` and loaded the pinned runtime through the documented override. An initial run using the older runtime itself hit its known missing AUX getters and unrelated prerequisite-suite failures. The reproducers and final suggestion tests used the pinned runtime.

## Summary

`heuristic()` returns ranked kernel choices and `matmul()` runs one while checking buffer extents, workspace size, and the saved problem. The current head includes the previous review’s size check, alias restrictions, and rejection of operand types whose size the wrapper cannot verify. The wall-time answer is in the PR description. [Author’s reply](https://github.com/ROCm/rocm-libraries/pull/16275#issuecomment-7782854870)

The other review rounds added shape agreement, scalar conversion checks, per-operand layout rules, and tests for stream ordering and capture rejection. The latest code holds each array and the handle until the stream finishes, waits after a partial launch failure, and checks the derived AUX stride before both the query and execution. The original changed-transpose thread and the two AUX-stride threads still show as unresolved, but the current code and tests address those requests. [Changed transpose](https://github.com/ROCm/rocm-libraries/pull/16275#discussion_r4894602649) · [Heuristic stride](https://github.com/ROCm/rocm-libraries/pull/16275#discussion_r4952886355) · [Epilogue selection](https://github.com/ROCm/rocm-libraries/pull/16275#discussion_r4952886364)

## Actionable items

### Reject reuse when the auxiliary output data type changes

The saved problem omits `EPILOGUE_AUX_DATA_TYPE`, even though TensileLite selects kernels for a specific auxiliary data type. On gfx1201, a 64-by-64 FP16 GELU GEMM with all-one inputs accepts a result queried for FP16 AUX after the caller switches the descriptor to FP32 AUX. The call succeeds and writes the FP16 encoding of `64`, which reads back as approximately `2.2e12` under the new FP32 declaration. The probe allocates four bytes per element, so this example demonstrates the wrong output without relying on reading past the allocation. The suggestion records the type for AUX epilogues and adds a regression that rejects the result before dispatch. [Saved problem](https://github.com/ROCm/rocm-libraries/blob/ed07770a5a89ffb136e415044fd19f1f5abc5c1e/projects/hipblaslt/python/csrc/matmul.cpp#L93) · [Native kernel predicate](https://github.com/ROCm/rocm-libraries/blob/ed07770a5a89ffb136e415044fd19f1f5abc5c1e/projects/hipblaslt/tensilelite/src/msgpack/SolutionState.cpp#L1129) · [Fix commit](https://github.com/newling/rocm-libraries/commit/5cd771a638d8c74f98eeb74f11e27415044c32c8)

### Release the Python interpreter lock while destroying a handle

`close()` releases the global interpreter lock (GIL) while waiting for the handle mutex. It takes the GIL back for `hipblasLtDestroy`, whose device frees can wait on work on another stream. A Python callback on that stream needs the GIL to complete. On gfx1201, a callback that only sleeps and returns deadlocked an idle handle’s `close()` with synchronizer diagnostics disabled. The suggestion clears the native pointer while holding the GIL, then releases the GIL around destruction. `close()` holds the handle mutex through teardown, and a subsequent call sees the handle is closed. The subprocess regression times out before the fix and passes with it. [Python teardown](https://github.com/ROCm/rocm-libraries/blob/ed07770a5a89ffb136e415044fd19f1f5abc5c1e/projects/hipblaslt/python/csrc/descriptors.cpp#L83) · [Native teardown](https://github.com/ROCm/rocm-libraries/blob/ed07770a5a89ffb136e415044fd19f1f5abc5c1e/projects/hipblaslt/library/src/amd_detail/rocblaslt/src/handle.cpp#L267) · [Fix commit](https://github.com/newling/rocm-libraries/commit/d319802272f1e3089e12708a4b5c9df8d6b1ba0f)

## Suggestions

Update the Windows results in the PR description to the manual jobs at the reviewed head. Windows CPU reported 287 passed and 52 skipped. The opt-in Windows gfx1151 job reported 415 passed and 55 skipped. The description’s Windows CPU link points at an earlier head, and its statement about the GPU job predates the manual run. [Windows CPU](https://github.com/ROCm/rocm-libraries/actions/runs/50110130776/job/154505078914) · [Windows gfx1151](https://github.com/ROCm/rocm-libraries/actions/runs/50110130776/job/154505078867)

## Publication update

The PR advanced to `d7beb20307b` after this review. That commit locks the native objects and releases the GIL during kernel launch, addressing the earlier diagnostic-launch deadlock. Source inspection at the newer head confirms that the saved problem still omits the auxiliary output type and handle teardown still holds the GIL during destruction. The reproductions and test counts above apply to the reviewed revision and the two suggestion commits. [Launch fix](https://github.com/ROCm/rocm-libraries/commit/d7beb20307b608366590e91847e2200302bbde9f) · [Diagnostic thread](https://github.com/ROCm/rocm-libraries/pull/16275#discussion_r4952886336)

## AUX reproducer

Run this with the installed bindings, ROCm `10.4.0a20261216`, and a visible gfx1201 device. The submitted revision prints about `2.2e12` for the first values as FP32 and `64` when the same bytes are viewed as FP16. The suggestion raises `ValueError` naming `EPILOGUE_AUX_DATA_TYPE`.

```python
import hipblaslt as hb
import numpy as np

c = hb._core
n = 64
f16, f32 = c.DataType.R_16F, c.DataType.R_32F
layout = c.MatrixLayout(f16, n, n, n)
desc = c.MatmulDesc(c.ComputeType.COMPUTE_32F, f32)
pref = c.Preference()
pref.set_attribute(c.PreferenceAttr.MAX_WORKSPACE_BYTES, 64 << 20)
a = hb.from_numpy(np.ones((n, n), dtype=np.float16))
d = c.DeviceArray.empty([n, n], f16)
aux = hb.from_numpy(np.zeros(n * n, dtype=np.float32))
attr = c.MatmulDescAttr
desc.set_attribute(attr.EPILOGUE, c.Epilogue.GELU_AUX)
desc.set_attribute(attr.EPILOGUE_AUX_POINTER, aux.ptr)
desc.set_attribute(attr.EPILOGUE_AUX_LD, n)
desc.set_attribute(attr.EPILOGUE_AUX_BATCH_STRIDE, n * n)
desc.set_attribute(attr.EPILOGUE_AUX_DATA_TYPE, f16)
with c.Handle() as h:
    r = c.heuristic(h, desc, layout, layout, layout, layout, pref)[0]
    ws = c.DeviceArray.empty([r.workspace_size], c.DataType.R_8I) if r.workspace_size else None
    desc.set_attribute(attr.EPILOGUE_AUX_DATA_TYPE, f32)
    c.matmul(h, desc, 1, a, layout, a, layout, 0, d, layout, d, layout, r, ws)
    actual = aux.to_numpy()
    print("AUX declared FP32:", actual[:4])
    print("Same bytes as FP16:", actual.view(np.float16)[:4])
```
