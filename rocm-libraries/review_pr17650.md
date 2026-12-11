> This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-libraries#17650](https://github.com/ROCm/rocm-libraries/pull/17650)

- **Reviewed head:** [`657c76a810d`](https://github.com/ROCm/rocm-libraries/commit/657c76a810d422e053d741534f1e988d67056cdf)
- **Base:** `develop`
- **Scope:** independent review of all 21 changed files, covering correctness of the create and destroy contract and code quality. I traced every resource the handle acquires from `hipblasLtCreate` through `_rocblaslt_handle`'s constructor, `release_all()` and the member destructors, and checked the callers of the changed members. The PR's comments were not read.
- **Suggestion branch:** [`review/pr17650-suggestions`](https://github.com/newling/rocm-libraries/tree/review/pr17650-suggestions), based on the reviewed head ([changes](https://github.com/newling/rocm-libraries/compare/657c76a810d422e053d741534f1e988d67056cdf...5023e593521e5222bbe3beb27400e7eb7b5b3049))

| Item | Commit |
| --- | --- |
| Use `DeviceGuard` for the on-demand drain too | [`5023e593521`](https://github.com/newling/rocm-libraries/commit/5023e593521e5222bbe3beb27400e7eb7b5b3049) |

## Tests

`hipblaslt-test` and `hipblaslt-test-handle-faults` built host-only (Release, gfx1201, rocRoller off, no device library) and run on a local gfx1201 GPU. At both the reviewed head and the suggestion branch, all seven `HandleLifecycle` cases pass, except `smoke_DestroyFromAnotherDeviceRestoresIt`, which skips with one GPU. That includes the fault-injection helper's 12 cases and the error-log, unwritable-log and no-device helpers. `aux_check_numerics_gemm` fails locally on both revisions because this build has no gfx1201 kernel library (`Cannot read "TensileLibrary_lazy_gfx1201.dat"`), so the on-demand drain the suggestion touches isn't exercised here, and its device switch would need two GPUs. Root `pre-commit` passes on the suggestion commit.

The 84 failing checks are all in TheRock's `Linux::asan` test lane, across unrelated components (rccl, rocprim, hip-tests, rocprofiler, ...), and the rocprim log shows `kpack: archive not found: .../prim_test_gfx942:sramecc+:xnack+.kpack`, a packaging problem in that lane. hipBLASLt's own `HOST_ASAN` lanes, all twelve gfx94X/gfx950 release shards and the three required summaries pass.

## Summary

Moving every handle resource into `_rocblaslt_handle`, in acquisition order, is what makes the two promises in `hipblaslt.h` hold together. Before, the Synchronizer and Stream-K tables lived outside the handle under an `exit()` macro, so neither a half-finished create nor a failed destroy could be handled. Now:

- `rocblaslt_create` sets `*handle` to null before `new`, so every failure leaves it null, including a `std::bad_alloc` or a non-status exception from rocRoller, which `hipblasLtCreate`'s `catch(...)` maps.
- Members are declared in the order the constructor acquires them (Synchronizer, Stream-K flags, rocRoller, check-numerics flag and mirror, adaptive SM), so a constructor that throws part way releases exactly what it acquired, in reverse order, through the member destructors. `release_all()` uses the same order explicitly.
- `rocroller_create_handle` now holds its handle in a `unique_ptr` until `preloadCustomKernels` returns, so a throw there no longer leaks it.
- The device rule is the right one. Frees run whatever the switch returned, because HIP frees by address. Only the drain, which would synchronize the wrong GPU, is skipped. The first failure wins, and a restore failure that an earlier one masks is still logged.
- Every status path maps through `get_rocblaslt_status_for_hip_status`, so the documented `HIPBLAS_STATUS_ALLOC_FAILED` comes from `hipErrorMemoryAllocation`/`hipErrorOutOfMemory` as the header says.

The contract matches `cublasLtDestroy` and suits every in-repo caller described, none of which could use a handle that outlived a failed destroy. The fault-injection binary checks each create step and each free directly. Keeping it out of `hipblaslt-test` so its interposed HIP symbols can't affect other tests is the right structure.

## Actionable items

None.

## Suggestions

### Use `DeviceGuard` for the on-demand drain too

[`check_numerics_matrix.hpp:483`](https://github.com/ROCm/rocm-libraries/blob/657c76a810d422e053d741534f1e988d67056cdf/projects/hipblaslt/library/src/amd_detail/rocblaslt/src/include/check_numerics_matrix.hpp#L483)

`hipblaslt_check_numerics_drain_handle` still hand-writes the device switch and restore that `rocblaslt::DeviceGuard` now owns, and its failed `hipSetDevice` calls leave HIP's last error set for the caller's next HIP call, which is the thing the PR is careful to avoid everywhere else. [`5023e593521`](https://github.com/newling/rocm-libraries/commit/5023e593521e5222bbe3beb27400e7eb7b5b3049) replaces those lines with a guard. The drain still runs when the switch fails, as it did before, so the only behavior change is that a failed switch or restore no longer leaves the last error set. Making the drain skip on a failed switch, as `release_all()` does, would be a policy change to `hipblasLtCheckNumericsDrain`'s result, so I didn't make it.

## Commentary

The stacked Python bindings (#16272 onward) carry `test_rocm_32008_create_without_a_device_returns_an_error` as a `strict=True` xfail whose comment says to delete the marker "in the PR that fixes ROCM-32008". Those tests aren't on `develop` and run against a pinned nightly, so this PR can't remove the marker. Once the pinned nightly includes this fix, the strict xfail will turn into a failure in the bindings lanes until the marker is removed there.

`handle_lifecycle_gtest.cpp` adds another `posix_spawn` helper with its own `GTEST_` filtering. #17631 and #17634 each add one too, and `local_kernel_test_common.hpp` already has one that doesn't filter the sharding variables. A shared helper would be a separate change. The detail that matters here is already right: this one drops the `GTEST_` variables.
