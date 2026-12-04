> This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-libraries#16750](https://github.com/ROCm/rocm-libraries/pull/16750)

**Reviewed head:** `64f099c2d14fa843c82db381c3a3ec3eb56df4c7` on `develop` at `a4519186cf23c74f3d5d46d6f16b44d86eb5d71c`.

**Review scope:** Independent review of all 12 changed files, with attention to handle ownership, downstream callers, and how the fault tests run in CI.

**Suggestion branch:** Based on `64f099c2d14`. [review/pr16750-suggestions](https://github.com/newling/rocm-libraries/tree/review/pr16750-suggestions)

| Commit | Item |
| --- | --- |
| [`29b78acb064`](https://github.com/newling/rocm-libraries/commit/29b78acb0647042e0b1562739147708d5197b425) | Keep optional setup warnings from failing handle creation |
| [`a8c9f3d759d`](https://github.com/newling/rocm-libraries/commit/a8c9f3d759d98a87dc910d4fc8b6a211bfe9240e) | Keep the adaptive SM probe when HIP refuses its free during capture |

## Tests

Built the shared hipBLASLt host library, `hipblaslt-test`, and `hipblaslt-test-handle-faults` with ROCm 7.2 on a Radeon AI PRO R9700 (`gfx1201`). The submitted revision passed all three `HandleCreateErrors` smoke tests. The suggestion branch passed 152 tests with `HandleCreateErrors.*:*HostUnit*`. The new mirror-allocation regression and the adaptive-probe reproduction both failed against the submitted library and passed against the suggestion branch. The local build disabled rocRoller and device-library generation.

The submitted head passed the required CI checks. All three handle smoke tests ran and passed in the gfx942 host AddressSanitizer job. `ci:asan` adds coverage for the ownership changes and the multi-arch run retained default downstream coverage. Codecov reported 71.59% against its 80% project target, and the gfx1250 TensileLite FFM check reported ten timeouts. [gfx942 host ASan](https://github.com/ROCm/rocm-libraries/actions/runs/47194992602/job/144624833173) · [Multi-arch run](https://github.com/ROCm/rocm-libraries/actions/runs/47194995542) · [Codecov](https://app.codecov.io/gh/ROCm/rocm-libraries/pull/16750)

## Summary

The PR turns fatal HIP errors during handle creation and destruction into status returns. It also lets callers retry destruction after a stream capture prevents a free. The fault helper exercises the public functions with real allocations and verifies which buffers survive a failure. The process-isolated smoke tests catch the old process exit and verify a retry against the HIP runtime. The ownership rule warrants checking every buffer owned by the handle, including allocations made by optional features.

## Actionable items

### A failed warning can turn an optional allocation failure into a leak

When `HIPBLASLT_CHECK_NUMERICS_STOP_ON_FIRST=1`, the constructor first allocates a device flag, then tries to allocate its pinned host mirror. A failed mirror allocation should leave device-side checking available. The warning for that fallback writes to a stream that can throw. If the write fails, the constructor never finishes and its destructor cannot free the device flag. Forcing `hipHostMalloc` to fail and logging to `/dev/full` made `hipblasLtCreate` return `HIPBLAS_STATUS_INTERNAL_ERROR` with a null handle and one device allocation live. [Handle constructor](https://github.com/ROCm/rocm-libraries/blob/64f099c2d14fa843c82db381c3a3ec3eb56df4c7/projects/hipblaslt/library/src/amd_detail/rocblaslt/src/handle.cpp#L190-L221)

Commit [`29b78acb064`](https://github.com/newling/rocm-libraries/commit/29b78acb0647042e0b1562739147708d5197b425) guards the check-numerics setup warnings and the adaptive SM logger used during setup. The fault helper now verifies that the mirror failure still returns a usable handle and that destroy releases its remaining buffers. The `/dev/full` rerun exercises the same case with throwing logs.

### Destroy loses the adaptive SM probe on a capture refusal

`HIPBLASLT_ADAPTIVE_SM_COUNT=1` adds pinned host memory for the GPU to publish probe results. The controller destructor ignores the result of `hipHostFree`. Starting a real global capture immediately before that free made HIP return `hipErrorStreamCaptureUnsupported` while `hipblasLtDestroy` returned `HIPBLAS_STATUS_SUCCESS`. The caller lost both the handle and its chance to retry the free. [Controller destructor](https://github.com/ROCm/rocm-libraries/blob/64f099c2d14fa843c82db381c3a3ec3eb56df4c7/projects/hipblaslt/library/src/amd_detail/rocblaslt/src/rocblaslt_adaptive_sm_controller.cpp#L146-L150)

Commit [`a8c9f3d759d`](https://github.com/newling/rocm-libraries/commit/a8c9f3d759d98a87dc910d4fc8b6a211bfe9240e) checks the probe free alongside the check-numerics frees. It keeps the controller and any buffers whose frees failed when a capture refusal occurs. The reproduction below returns `HIPBLAS_STATUS_NOT_SUPPORTED` with the fix, then successfully destroys the handle after capture ends.

## Suggestions

The fault helper comments say that freeing the check-numerics flag proves the host handle was deleted. The explicit buffer release runs before `delete handle`, so use the allocation list to verify buffer ownership and LeakSanitizer to look for abandoned host handles. [Fault helper](https://github.com/ROCm/rocm-libraries/blob/64f099c2d14fa843c82db381c3a3ec3eb56df4c7/projects/hipblaslt/clients/tests/src/handle_faults_test.cpp#L355-L374)

## Scope decisions

A capture that interrupts creation can still prevent cleanup of the two coordination buffers, which total 33 MiB. Creation has no handle it can return for a later cleanup attempt. Reclaiming those allocations requires a separate ownership design that outlives the failed create call. [Create cleanup](https://github.com/ROCm/rocm-libraries/blob/64f099c2d14fa843c82db381c3a3ec3eb56df4c7/projects/hipblaslt/library/src/amd_detail/hipblaslt.cpp#L774-L817)

The retry path applies to callers that can keep a partially destroyed handle until capture ends. rocBLAS still aborts on a non-successful destroy, and hipDNN's cleanup drops its reference after logging a plugin destroy failure. Recovery through those callers requires a separate decision about who retains the handle and retries. [rocBLAS destroy](https://github.com/ROCm/rocm-libraries/blob/64f099c2d14fa843c82db381c3a3ec3eb56df4c7/projects/rocblas/library/src/handle.cpp#L263-L274) · [hipDNN provider](https://github.com/ROCm/rocm-libraries/blob/64f099c2d14fa843c82db381c3a3ec3eb56df4c7/dnn-providers/hipblaslt-provider/HipblasltHandleFactory.cpp#L35-L49) · [hipDNN cleanup](https://github.com/ROCm/rocm-libraries/blob/64f099c2d14fa843c82db381c3a3ec3eb56df4c7/projects/hipdnn/backend/src/plugin/EnginePluginResourceManager.cpp#L407-L436)

## Appendix — adaptive probe reproduction

<details>
<summary>Source and commands for the real capture probe</summary>

The executable intercepts the first pinned host free during destroy and starts capture before forwarding to the real HIP function. Save the source as `adaptive_probe.cpp` and run against each host build on a HIP-capable GPU. `SRC_DIR` is the checkout root and `BUILD_DIR` is the standalone hipBLASLt build directory.

```sh
"$ROCM_PATH/bin/amdclang++" -std=c++17 -D__HIP_PLATFORM_AMD__ \
  -I"$ROCM_PATH/include" -I"$SRC_DIR/projects/hipblaslt/library/include" \
  -I"$BUILD_DIR/library/include" adaptive_probe.cpp -rdynamic \
  -L"$BUILD_DIR/library" -Wl,-rpath,"$BUILD_DIR/library" \
  -L"$ROCM_PATH/lib" -Wl,-rpath,"$ROCM_PATH/lib" \
  -lhipblaslt -lamdhip64 -ldl -o adaptive_probe
env -u HIPBLASLT_CHECK_NUMERICS HIPBLASLT_ADAPTIVE_SM_COUNT=1 ./adaptive_probe
```

```cpp
#include <hip/hip_runtime_api.h>
#include <hipblaslt/hipblaslt.h>

#include <dlfcn.h>

#include <cstdio>
#include <cstdlib>

namespace
{
    hipStream_t stream = nullptr;
    bool startCapture = false;
    void* refused = nullptr;
    hipError_t freeStatus = hipSuccess;
}

extern "C" hipError_t hipHostFree(void* ptr)
{
    static auto real = reinterpret_cast<decltype(&hipHostFree)>(dlsym(RTLD_NEXT, "hipHostFree"));
    if(!real)
        std::abort();
    if(!startCapture)
        return real(ptr);
    startCapture = false;
    if(hipStreamBeginCapture(stream, hipStreamCaptureModeGlobal) != hipSuccess)
        std::abort();
    freeStatus = real(ptr);
    if(freeStatus != hipSuccess)
        refused = ptr;
    return freeStatus;
}

int main()
{
    hipblasLtHandle_t handle = nullptr;
    if(hipStreamCreateWithFlags(&stream, hipStreamNonBlocking) != hipSuccess
       || hipblasLtCreate(&handle) != HIPBLAS_STATUS_SUCCESS)
        return 2;

    startCapture = true;
    const auto status = hipblasLtDestroy(handle);
    if(startCapture)
        return 2;
    hipGraph_t graph = nullptr;
    const auto end = hipStreamEndCapture(stream, &graph);
    if(graph)
        static_cast<void>(hipGraphDestroy(graph));
    static_cast<void>(hipStreamDestroy(stream));

    std::printf("hipHostFree=%d hipblasLtDestroy=%d hipStreamEndCapture=%d\n",
                int(freeStatus), int(status), int(end));
    if(status == HIPBLAS_STATUS_NOT_SUPPORTED)
    {
        const auto retry = hipblasLtDestroy(handle);
        std::printf("hipblasLtDestroy retry=%d\n", int(retry));
        return freeStatus == hipErrorStreamCaptureUnsupported && retry == HIPBLAS_STATUS_SUCCESS
                   ? 0 : 1;
    }
    if(refused)
        static_cast<void>(hipHostFree(refused));
    return 1;
}
```

</details>
