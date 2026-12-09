> This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-libraries#16272](https://github.com/ROCm/rocm-libraries/pull/16272)

- **Reviewed head:** [`50add5cb80d`](https://github.com/ROCm/rocm-libraries/commit/50add5cb80d91cc0a0b7799bcf96b983ba60f9f1)
- **Base:** [`bae9e1950ff`](https://github.com/ROCm/rocm-libraries/commit/bae9e1950ff997a1db3e5aa59847ecd78e1bc25a), the head of #16269, which this PR is stacked on
- **Scope:** independent review of the changes between that base and this PR's head (12 files), covering correctness and code quality. The enum bindings from #16269 were read only where this PR uses them.
- **Suggestion branch:** [`review/pr16272-suggestions`](https://github.com/newling/rocm-libraries/tree/review/pr16272-suggestions), based on the reviewed head ([changes](https://github.com/newling/rocm-libraries/compare/50add5cb80d91cc0a0b7799bcf96b983ba60f9f1...71a77241f5c88f59aeffe2111750c7d030ce9396))

| Item | Commit |
| --- | --- |
| The first `Handle()` leaks its handle when the version check raises | [`411d4cdd2a4`](https://github.com/newling/rocm-libraries/commit/411d4cdd2a4d01a03dae2adba8dc636ca3610b6f) |
| The fused-attribute table entries are never compiled | [`11412a10da8`](https://github.com/newling/rocm-libraries/commit/11412a10da884c53f00e7c8711591919ebf043b9) |
| The ROCM-32008 regression test still has the old ticket in its name | [`71a77241f5c`](https://github.com/newling/rocm-libraries/commit/71a77241f5c88f59aeffe2111750c7d030ce9396) |

## Tests

The bindings were built with `scripts/ci_lane.sh` against the pinned nightly `10.4.0a20261207` with the `gfx1201` device wheel, and tested on a local gfx1201 GPU with `HIPBLASLT_PY_REQUIRE_GPU=1`. Both the reviewed head and the suggestion branch gave 293 passed, 15 skipped and 1 xfailed, matching the description. Root `pre-commit` passes on the suggestion commits. The memory measurements for the first item come from the probe in the appendix.

## Summary

The PR binds `Handle`, `MatmulDesc`, `MatrixLayout` and `Preference`, and gives the three descriptor types one `set_attribute`/`get_attribute` API driven by a table of each attribute's C storage type and enum. I spot-checked the table's widths against the setters and getters in `rocblaslt_auxiliary.cpp`, including the entries where the table follows the implementation instead of the header (`EPILOGUE`, `BIAS_BATCH_STRIDE`, `BATCH_MODE`, `OFFSET`, `MAX_WORKSPACE_BYTES`), and found them correct. The round-trip test values only survive the right width, which makes the table test a real check of the widths rather than a restatement of the table. Refusing an attribute that has no table entry, rather than guessing its width, is the right default for a binding whose underlying setters mostly don't validate.

## Actionable items

### The first `Handle()` leaks its handle when the version check raises

[`csrc/descriptors.cpp:47`](https://github.com/ROCm/rocm-libraries/blob/50add5cb80d91cc0a0b7799bcf96b983ba60f9f1/projects/hipblaslt/python/csrc/descriptors.cpp#L47)

`Handle::Handle()` calls `hipblasLtCreate` and then, for the first handle in the process, calls `hipblaslt._loader.check_loaded_version`, which issues a `HipblasLtLoadWarning` on a build mismatch. When warnings are errors (`-W error`, `pytest -W error`, or a `warnings.simplefilter("error", ...)`), the warning raises out of the constructor. A C++ destructor doesn't run for an object whose constructor threw, so `h_` is never destroyed. `hipblasLtCreate` allocates device memory for its synchronization flags, so this leaks device memory as well as the host object.

Measured on gfx1201 with the probe in the appendix: a normal first create and close leaves 167,772,160 device bytes held (one-time library state). With the reviewed head, a first `Handle()` that raises from the check leaves 203,423,744 bytes held, so the leaked handle accounts for the 35,651,584-byte difference. With the fix, the failing path also leaves 167,772,160 bytes.

Fixed in [`411d4cdd2a4`](https://github.com/newling/rocm-libraries/commit/411d4cdd2a4d01a03dae2adba8dc636ca3610b6f), which closes the handle and rethrows when the check throws. The C++ `checked` flag is still set before the check, so a retried `Handle()` succeeds without warning again. The warning was delivered once as an exception, which seems acceptable.

### The fused-attribute table entries are never compiled

[`csrc/descriptors.cpp:213`](https://github.com/ROCm/rocm-libraries/blob/50add5cb80d91cc0a0b7799bcf96b983ba60f9f1/projects/hipblaslt/python/csrc/descriptors.cpp#L213)

The `FUSED_EPILOGUE` and `FUSED_PROLOGUE` entries sit under `#if HIPBLASLT_HAS_GEMM_A2A_FUSION`. #17289, which is in this PR's base, removed that macro and the opt-in header that defined it, and renamed the attributes to `HIPBLASLT_EXPERIMENTAL_MATMUL_DESC_FUSED_EPILOGUE` and `..._PROLOGUE`. The undefined macro evaluates to 0, so the block is dead and names attributes that no longer exist. The built module confirms this: `MatmulDescAttr` has no `FUSED_*` member and the attribute table has no entry for them, so no test reached these lines.

Fixed in [`11412a10da8`](https://github.com/newling/rocm-libraries/commit/11412a10da884c53f00e7c8711591919ebf043b9), which removes the block. If the fused attributes are bound later, they take a `hipblasLtExperimentalFusionDescriptor_t`, a host object the bindings don't bind. That puts them in the same position as `EMULATION_DESCRIPTOR`, which this PR refuses until its descriptor is bound.

### The ROCM-32008 regression test still has the old ticket in its name

[`tests/test_handle.py:55`](https://github.com/ROCm/rocm-libraries/blob/50add5cb80d91cc0a0b7799bcf96b983ba60f9f1/projects/hipblaslt/python/tests/test_handle.py#L55)

The last commit moved the marker and comments from ROCM-33629 to ROCM-32008, but the function is still `test_rocm_33629_create_without_a_device_returns_an_error`. Someone searching for the ticket named in the xfail reason won't find the test, and the PR that fixes ROCM-32008 is asked to delete this marker. Fixed in [`71a77241f5c`](https://github.com/newling/rocm-libraries/commit/71a77241f5c88f59aeffe2111750c7d030ce9396).

## Suggestions

### Keep the "check once" state in one place

[`csrc/descriptors.cpp:47`](https://github.com/ROCm/rocm-libraries/blob/50add5cb80d91cc0a0b7799bcf96b983ba60f9f1/projects/hipblaslt/python/csrc/descriptors.cpp#L47) and [`src/hipblaslt/_loader.py:1189`](https://github.com/ROCm/rocm-libraries/blob/50add5cb80d91cc0a0b7799bcf96b983ba60f9f1/projects/hipblaslt/python/src/hipblaslt/_loader.py#L1189)

Both the C++ `static bool checked` and `_loader._version_checked` record that the check ran. The Python flag is the one the tests inspect, and it already makes `check_loaded_version` a no-op after its first call. Dropping the C++ flag would leave one owner of that state, at the cost of a `hipblasLtGetVersion`/`hipblasLtGetGitRevision` call and a module attribute lookup per `Handle()`. Keeping the C++ flag is also reasonable if handle creation is expected to be frequent. In that case, a comment saying the C++ flag only skips the calls would explain why there are two flags.

## Commentary

The prerequisite #16269 has the same dead `#if HIPBLASLT_HAS_GEMM_A2A_FUSION` blocks in `csrc/enums.cpp` (from line 251), so the bindings currently don't expose the GEMM+A2A enums or the experimental fused attributes in any build. Its coverage harness doesn't flag them because it reads the headers after preprocessing. That belongs to #16269 rather than this PR, but the two would be easiest to resolve together.

## Appendix: handle-leak probe

Run from outside the source tree with the bindings installed and a visible GPU. It simulates a build mismatch by changing the compiled-in revision that `_loader` compares against, then measures device memory still held after the first `Handle()` raises. Run `_core.Handle().close()` in place of the `try` block to get the baseline for a normal first create and close.

```python
import ctypes
import warnings

import hipblaslt
from hipblaslt import _core, _loader

hip = ctypes.CDLL(next(line.split()[-1] for line in open("/proc/self/maps") if "libamdhip64.so" in line))


def free_bytes():
    free, total = ctypes.c_size_t(), ctypes.c_size_t()
    assert hip.hipMemGetInfo(ctypes.byref(free), ctypes.byref(total)) == 0
    return free.value


hip.hipFree(None)  # initialize the HIP runtime before the first reading
version, revision = _loader._built_version
_loader._built_version = (version, revision + "-other")
warnings.simplefilter("error", hipblaslt.HipblasLtLoadWarning)

before = free_bytes()
try:
    _core.Handle()
except hipblaslt.HipblasLtLoadWarning:
    pass
print("device bytes still held after the failed Handle():", before - free_bytes())
```
