This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-libraries#17242](https://github.com/ROCm/rocm-libraries/pull/17242)

Independent review of all eight changed files at `15e89791b702fa24960c7f6c5287d9cbb5159e35`, against the `develop` merge base `254a7eb51829c167c8b10a16c2832ba0225c1c44`. The [suggestion branch](https://github.com/newling/rocm-libraries/tree/review/pr17242-suggestions) starts at that PR head. [Compare all three suggestions](https://github.com/newling/rocm-libraries/compare/15e89791b702fa24960c7f6c5287d9cbb5159e35...5dba8988ab7f20fab108289b384125f221b19cce).

## Tests

The gfx1250-strict hardware report records passes for all six TF32 special-value fills, including `neg_inf` and `inf_neg_inf`, and for the separate TF32 infinity regression. All four required GitHub checks passed. The separate FFM gfx1250 check recorded 271 passes and 12 timeouts. Two project-wide Codecov checks fell below their 80% targets. [Hardware run](https://github.com/ROCm/rocm-libraries/actions/runs/47439492597/job/145413359157) · [PR checks](https://github.com/ROCm/rocm-libraries/pull/17242/checks)

Locally, the submitted client passed all 35 selected parser and matmul tests on gfx1201 with the SDK device library. The suggestion branch passed all 36, including the integer-fill regression that failed on the submitted implementation. Both revisions also passed 35 focused TensileLite tests and generated and assembled the gfx1250 infinity-test kernel.

## Summary

The kernel fix gives each infinite operand a finite high part with the same sign. Its residual keeps the original infinity, so both cross products have the sign of the true product when both operands are infinite. The conditional select preserves the original bits for other input classes. With beta zero, the new mixed-sign case expects negative infinity in every output element. The client’s reference check distinguishes that result from both positive infinity and NaN.

## Actionable items

### Stop the benchmark when the requested fill cannot be represented

The unsupported-type branch prints a warning and returns to the caller with the buffer unfilled. On gfx1201, the command below printed the warning three times, selected an int8 solution, reported a timing and exited 0. An automated benchmark therefore records a successful run for inputs the client never initialized. [Commit `1c3109c5077`](https://github.com/newling/rocm-libraries/commit/1c3109c50771ff28b5f7b11e973dece232ededce) rejects unsupported storage and routes supported operands through the existing positive- and negative-infinity fills. The same command then exits with an error naming the four supported types. [Device initializer, line 1362](https://github.com/ROCm/rocm-libraries/blob/15e89791b702fa24960c7f6c5287d9cbb5159e35/projects/hipblaslt/clients/common/src/hipblaslt_init_device.cpp#L1362)

```sh
hipblaslt-bench --initialization inf_neg_inf --a_type i8_r --b_type i8_r \
  --c_type i32_r --d_type i32_r --compute_type i32_r -m 64 -n 64 -k 64 --iters 1 --cold_iters 0
```

### Reject the mixed-sign mode in the fixed-M/K grouped benchmark

Adding `inf_neg_inf` to the shared string parser also makes `hipblaslt-bench-groupedgemm-fixed-mk` accept it. That executable fills its own host vectors. Its initializer has no case for this mode, so newly resized float vectors still contain zeros when copied to the GPU. The CPU reference also reads those vectors. I checked the first element of each A, B and C transfer and found `0x00000000` in all three. [Commit `64c0da1ef88`](https://github.com/newling/rocm-libraries/commit/64c0da1ef88d3076035d0c487ea2bd26ca4e440b) rejects this option during argument parsing and directs the caller to `hipblaslt-bench`. [Shared parser, line 426](https://github.com/ROCm/rocm-libraries/blob/15e89791b702fa24960c7f6c5287d9cbb5159e35/projects/hipblaslt/clients/common/include/hipblaslt_datatype2string.hpp#L426) · [Grouped client, line 304](https://github.com/ROCm/rocm-libraries/blob/15e89791b702fa24960c7f6c5287d9cbb5159e35/projects/hipblaslt/clients/bench/src/client_groupedgemm_fixed_mk.cpp#L304)

## Suggestions

### Use an inline mask for the two infinity bit patterns

The selected replacement only needs to be correct for `0x7f800000` and `0xff800000`. ANDing either with `0xbf800000`, the bit pattern of `-1.0f`, yields exactly `+1.0f` or `-1.0f`. On gfx1250, `v_and_b32_e32 v2, -1.0, v0` encodes in four bytes. The submitted `v_bfi_b32` with its literal mask takes twelve. [Commit `5dba8988ab7`](https://github.com/newling/rocm-libraries/commit/5dba8988ab7f20fab108289b384125f221b19cce) makes that substitution. The generated `xfp32_inf_support_gfx1250.yaml` kernel contained 960 such instructions and its assembled text shrank from 130,524 to 123,204 bytes. A direct instruction probe on emulated gfx1250 and physical gfx1201 confirmed both guards produced the expected bits for all 16 inputs, including signed zeros, finite values, infinities and NaNs. The size measurement is for that kernel only. Its execution time on gfx1250 remains unmeasured. [Kernel generator, line 569](https://github.com/ROCm/rocm-libraries/blob/15e89791b702fa24960c7f6c5287d9cbb5159e35/projects/hipblaslt/tensilelite/tensilelite/Components/LocalRead.py#L569)

## Reproducing the grouped-client transfers

On x86-64 Linux with a HIP device, run this against the submitted executable. The three 16,384-byte host-to-device copies are A, B and C in that order. GDB prints the first float’s raw bits at each call.

```sh
gdb -nx -q -batch -ex 'set breakpoint pending on' \
  -ex 'break hipMemcpy if $rdx == 16384 && $rcx == 1' \
  -ex run -ex 'p/x *(unsigned*)$rsi' \
  -ex continue -ex 'p/x *(unsigned*)$rsi' \
  -ex continue -ex 'p/x *(unsigned*)$rsi' \
  --args hipblaslt-bench-groupedgemm-fixed-mk --initialization inf_neg_inf -m 64 -n 64 -k 64 -V
```
