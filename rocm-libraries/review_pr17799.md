> This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-libraries#17799](https://github.com/ROCm/rocm-libraries/pull/17799)

Follow-up review of the full test-only diff at `7c748a39d6500d50d1c34bdf3d4ef7fbf7d11260`, with `f744fc2629a03e4b95260611fb9397f4ddbe6475` as the merge base. The suggestion branch starts at the submitted head and adds one diagnostic commit. [Suggestion branch](https://github.com/newling/rocm-libraries/tree/review/pr17799-toga-3-shark76-suggestions)

## Tests

Built `hipblaslt-test` on both revisions. Both cases skipped on gfx1201. With stubbed HIP device properties, both skipped at 128 compute units (CUs) and failed at the expected assertion when the count was zero. The suggestion branch printed the updated messages in both paths. The submitted revision also ran and passed both cases on a 256-CU MI355X in CI. The skip remains unverified on a physical MI350P. [MI355X test log](https://github.com/ROCm/rocm-libraries/actions/runs/49386024566/job/152088296667)

The gfx942 and gfx950 host AddressSanitizer jobs stopped at TheRock configuration because the COMGR tests require FileCheck. A same-day `develop` run hit the same configuration error. [PR run](https://github.com/ROCm/rocm-libraries/actions/runs/49386021836) · [develop run](https://github.com/ROCm/rocm-libraries/actions/runs/49418914666/job/152113983587)

## Summary

Both named kernels are defined in gfx950 library logic with `CUCount: 256`. TensileLite checks that count when it enumerates algorithms for the device. The test guard matches the library predicate and preserves a hard failure when a kernel is missing on a 256-CU device. [FP8 logic](https://github.com/ROCm/rocm-libraries/blob/7c748a39d6500d50d1c34bdf3d4ef7fbf7d11260/projects/hipblaslt/library/src/amd_detail/rocblaslt/src/Tensile/Logic/asm_full/gfx950/gfx950/Range/gfx950_Cijk_Alik_Bljk_F8HS_BH_Bias_H_SAB_UserArgs.yaml#L4) · [FP16 logic](https://github.com/ROCm/rocm-libraries/blob/7c748a39d6500d50d1c34bdf3d4ef7fbf7d11260/projects/hipblaslt/library/src/amd_detail/rocblaslt/src/Tensile/Logic/asm_full/gfx950/gfx950/Range/gfx950_Cijk_Alik_Bljk_HHS_BH_UserArgs.yaml#L4)

## Actionable items

None.

## Suggestions

### Name the kernel and report its device requirement

`row_uniformity_gtest.cpp:1541` and `:1572`. The existing review comment asks whether “skinny-kernel logic” describes what the helper is checking. The assertion checks whether TensileLite supplied a CU count, and each helper already has the kernel name. The suggestion commit puts that name in the failure message and prints both the expected and reported counts when a test skips. [Existing review thread](https://github.com/ROCm/rocm-libraries/pull/17799#discussion_r4923868833) · [Suggestion commit](https://github.com/newling/rocm-libraries/commit/ecaa64d152fa05af8f1f9ffa959bca6495a286c3)
