> This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-systems#19181](https://github.com/ROCm/rocm-systems/pull/19181)

Independent review of the decoded ALU dependency checks, immediate waits, and execution backend changes. The suggestion branch starts at the submitted head [`6c2d377caf66`](https://github.com/ROCm/rocm-systems/commit/6c2d377caf66cb441d35bc0c71dd4fb633b298ac), whose base is [`a827996260e7`](https://github.com/ROCm/rocm-systems/commit/a827996260e7b154923fab94cb78bdefb5808054). [Suggestion branch](https://github.com/newling/rocm-systems/tree/review/pr19181-suggestions)

## Tests

With the added regression case, 358 of 359 focused Release C++ tests passed against the submitted production code. The delegated read with only a VGPR result pending was the sole failure. All 359 passed on the suggestion branch, along with 101 standalone CU registry and wait-policy tests and the narrow registry symbol check. All 612 generator profile tests and the suggestion branch’s changed-file hooks passed. Performance figures are from the PR’s measurements.

## Summary

The decoded register span makes a clear scoreboard word sufficient to rule out listed register hazards after checking the wave’s allocation and register mapping. For a single static wait, the decoder reuses the existing ISA counter policy and the scoreboard applies the cached limit after backpressure and implicit drains. Model-only decoders still build without simulator execution callbacks. [ALU check](https://github.com/ROCm/rocm-systems/blob/6c2d377caf66cb441d35bc0c71dd4fb633b298ac/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/memory_wait_scoreboard.cpp#L489) · [Wait application](https://github.com/ROCm/rocm-systems/blob/6c2d377caf66cb441d35bc0c71dd4fb633b298ac/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/memory_wait_scoreboard.cpp#L2828)

## Actionable items

### A delegated VGPR read can miss a required wait

Decode `v_add_nc_u32` with a listed source of `v2` and destination of `v4`, then bind the source to `v12` and leave a load into `v12` pending. The short-span check sees the binding and declines to skip operand analysis. The next probe still uses the decoded `v2` because its delegate guard requires `check_scalar`. As a result, it skips the detailed check and reports zero hazards. Adding an unrelated pending SGPR result makes the same read report a hazard. The guard predates the PR and leaves a gap in the fallback this change relies on. [Vector probe](https://github.com/ROCm/rocm-systems/blob/6c2d377caf66cb441d35bc0c71dd4fb633b298ac/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/memory_wait_scoreboard.cpp#L564) · [Submitted test](https://github.com/ROCm/rocm-systems/blob/6c2d377caf66cb441d35bc0c71dd4fb633b298ac/emulation/rocjitsu/tests/memory_wait_scoreboard_test.cpp#L4975)

The fix makes the vector probe defer to the detailed check whenever it encounters a delegated operand. The extended test checks that the read reports the pending `v12` producer both with and without the unrelated SGPR result. [Fix and regression, `d040ab56abe`](https://github.com/newling/rocm-systems/commit/d040ab56abe2b58b274f5a70dd1b47bbd7375e06)

## Suggestions

Include `<cstddef>` for `std::size_t` in the wait decoder and `<cstdint>` for `uint16_t` in the direct scalar access helper. [Include cleanup, `b90796fd30f`](https://github.com/newling/rocm-systems/commit/b90796fd30f54d2a02e3690c6d6d533eea7cbaed)
