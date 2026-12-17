> This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-libraries#17851](https://github.com/ROCm/rocm-libraries/pull/17851)

Focused review of the compile gate `#if defined(HIPBLASLT_TEST_XCD_OVERRIDE) && HIP_VERSION_MAJOR >= 7` at head `8b216079d03ec73dd1074d6619292146f768b06f` on `develop` `cef4852c91e05ab9763085d99483b78b75f2fcec`. The question is whether the gate is needed and whether it can become a runtime skip. The scope covers the files behind the gate: `clients/CMakeLists.txt`, the HIP override and four-XCD test in `matmul_gtest.cpp`, and `TESTING.md`. The library changes in `tensile_host.cpp` and `hipblaslt-ext.hpp` were read for context only and not reviewed. The suggestion branch starts at the submitted head and adds one commit per suggestion. [Suggestion branch](https://github.com/newling/rocm-libraries/tree/review/toga-2-shark76/pr17851-suggestions) · [Combined diff](https://github.com/newling/rocm-libraries/compare/8b216079d03ec73dd1074d6619292146f768b06f...07817d03ff7e4fbb5ea3ef3bcbc691dc8566b9fe)

## Tests

The hosted gfx950 (MI350X) run for the submitted head executed and passed `ClientSchedulingHybrid.smoke_RejectsWorkStealingWithFourXcds` (2.9 s) and `smoke_InitializePacksRequestedMode`, so the gate is true in TheRock's Linux build. [Four-XCD case, shard 3/6](https://github.com/ROCm/rocm-libraries/actions/runs/49887940573/job/153850920155) · [Topology case, shard 2/6](https://github.com/ROCm/rocm-libraries/actions/runs/49887940573/job/153850921210)

Locally, `hipblaslt-test` was built at both revisions with a Linux shared library, lld and ROCm 7.2, without device code. Both tests are listed, `hipDeviceGetAttribute` is exported from the executable, and both skip on gfx1201 because no gfx950 is available. On the suggestion branch, the gfx950 skip was temporarily bypassed to exercise the new check. With the override linked, the check passed and the child process ran; it then failed at algorithm lookup as expected without device code. With the override excluded by `-DHIPBLASLT_TEST_CAN_EXPORT_XCD_QUERY=OFF`, the test was still listed and skipped with its reason. Changed lines pass clang-format and the root pre-commit hooks. The suggestion branch has not run on gfx950 or been built on Windows.

## Summary

The regression needs a device whose XCD count differs from the eight work-stealing queues compiled into the gfx950 Hybrid kernels. CI's gfx950 runners have eight XCDs, so the test defines `hipDeviceGetAttribute` in the test executable. A shared `libhipblaslt` binds to that definition ahead of `libamdhip64`'s, which lets the test report four XCDs to hipBLASLt in a fresh process. Making `checkHybridScheduling` follow the device's topology is a good choice: a device that really has four XCDs gets the rejection check from the unmodified test. The mock is opt-in through an environment variable, and the child asserts `queueUnsupported`, so a mock that stops reaching TensileLite fails instead of passing.

The gate combines two different conditions:

- `HIP_VERSION_MAJOR >= 7` mirrors Origami, which queries `hipDeviceAttributeNumberOfXccs` only when built against HIP 7. For hipBLASLt this is always true; see the first suggestion.
- `HIPBLASLT_TEST_XCD_OVERRIDE` stands for a real platform requirement: ELF symbol interposition and `dlsym(RTLD_NEXT)`, which are unavailable on Windows. Because the executable must define the symbol at link time, a runtime check can't replace the build deciding whether the override exists. The test itself, however, doesn't need to be compiled out; see the second suggestion.

## Actionable items

None.

## Suggestions

### Drop the always-true HIP 7 condition

[`matmul_gtest.cpp:60`](https://github.com/ROCm/rocm-libraries/blob/8b216079d03ec73dd1074d6619292146f768b06f/projects/hipblaslt/clients/tests/src/matmul_gtest.cpp#L60) and [`:1924`](https://github.com/ROCm/rocm-libraries/blob/8b216079d03ec73dd1074d6619292146f768b06f/projects/hipblaslt/clients/tests/src/matmul_gtest.cpp#L1924). hipBLASLt can't be built with headers older than HIP 7. TensileLite reads `hipDeviceAttributePciChipId` with no version check ([`HipHardware.cpp:143`](https://github.com/ROCm/rocm-libraries/blob/8b216079d03ec73dd1074d6619292146f768b06f/projects/hipblaslt/tensilelite/src/hip/HipHardware.cpp#L143)). That attribute and `hipDeviceAttributeNumberOfXccs` are both absent from the HIP 6.4.0, 6.4.3 and 6.4.4 headers and both present in 7.0.0. [HIP 6.4.4 header](https://github.com/ROCm/HIP/blob/rocm-6.4.4/include/hip/hip_runtime_api.h) · [HIP 7.0.0 header](https://github.com/ROCm/HIP/blob/rocm-7.0.0/include/hip/hip_runtime_api.h)

Origami's own [`HIP_VERSION_MAJOR >= 7`](https://github.com/ROCm/rocm-libraries/blob/8b216079d03ec73dd1074d6619292146f768b06f/shared/origami/src/origami/hardware.cpp#L167) serves Origami's standalone builds. A copy in this test suggests that hipBLASLt supports HIP 6, which it doesn't. The suggestion commit removes both occurrences. [Suggestion commit](https://github.com/newling/rocm-libraries/commit/4fce038da5bac8998d949085aff17c6f17974bca)

### Keep the four-XCD test in every build and skip it at run time

[`clients/CMakeLists.txt:292`](https://github.com/ROCm/rocm-libraries/blob/8b216079d03ec73dd1074d6619292146f768b06f/projects/hipblaslt/clients/CMakeLists.txt#L292) and the two `#if` blocks above. When `HIPBLASLT_TEST_XCD_OVERRIDE` is undefined (Windows, static builds, a linker without `--export-dynamic-symbol`), the test disappears from the listing and results. Nothing reports that it was skipped or why, and its body is not compiled in those builds.

The [suggestion commit](https://github.com/newling/rocm-libraries/commit/07817d03ff7e4fbb5ea3ef3bcbc691dc8566b9fe) moves the override unchanged into `tests/src/hip_xcd_query_override.cpp`. CMake adds that file under the PR's existing Linux, shared-library and linker conditions, in place of the compile definition. That leaves no preprocessor conditions in `matmul_gtest.cpp`. The test then sets `HIPBLASLT_TEST_MOCK_FOUR_XCDS`, calls `hipDeviceGetAttribute` from the test executable itself, and uses `GTEST_SKIP` unless the answer is four:

```cpp
constexpr char mockFourXcds[] = "HIPBLASLT_TEST_MOCK_FOUR_XCDS";
{
    test_env::ScopedEnv xcdOverride(mockFourXcds, "1");
    int                 xcds = 0;
    if(hipDeviceGetAttribute(&xcds, hipDeviceAttributeNumberOfXccs, device) != hipSuccess
       || xcds != 4)
        GTEST_SKIP() << "this build cannot report four XCDs to hipBLASLt";
}
```

The executable's own call reaches the override whenever that file is linked, so this check detects only whether the build includes the override. It doesn't depend on whether hipBLASLt sees the override. If the override is linked but hipBLASLt or Origami stops seeing it, the child's `queueUnsupported` assertion and rejection expectations still fail. Skipping whenever the child computed `queueUnsupported == false` would hide that breakage. Builds without the override still run the check on a device that really reports four XCDs. The death-test block is now compiled on Windows as well; other `hipblaslt-test` sources built there already use threadsafe `EXPECT_EXIT` without guards. `TESTING.md` gains one sentence about the skip.

## Commentary

The simplest alternative is to drop the mock and rely on the topology test on real four-XCD hardware. That removes the override and the CMake check, but CI's eight-XCD gfx950 runners would then never exercise the rejection this PR adds. The override lives in the main test binary, unlike the HIP fault injection in `hipblaslt-test-handle-faults`. That is reasonable here because every call without the environment variable is forwarded to HIP unchanged.
