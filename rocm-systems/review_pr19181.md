> This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-systems#19181](https://github.com/ROCm/rocm-systems/pull/19181)

Independent review of the decoded ALU dependency checks, immediate waits, and execution backend changes. The suggestion branch starts at the submitted head [`6c2d377caf66`](https://github.com/ROCm/rocm-systems/commit/6c2d377caf66cb441d35bc0c71dd4fb633b298ac), whose base is [`a827996260e7`](https://github.com/ROCm/rocm-systems/commit/a827996260e7b154923fab94cb78bdefb5808054). [Suggestion branch](https://github.com/newling/rocm-systems/tree/review/pr19181-suggestions)

## Tests

With the extended delegate test, 358 of 359 focused Release C++ tests passed against the submitted production code. The sole failure was the case that installs a substitute VGPR operand before the wait check and leaves only a vector result pending. All 359 passed on the suggestion branch, along with 101 standalone CU registry and wait-policy tests and the narrow registry symbol check. All 612 generator profile tests and the suggestion branch’s changed-file hooks passed.

## Summary

The decoded register span makes a clear scoreboard word sufficient to rule out listed register hazards after checking the wave’s allocation and register mapping. For a single static wait, the decoder reuses the existing ISA counter policy and the scoreboard applies the cached limit after backpressure and implicit drains. Model-only decoders still build without simulator execution callbacks. [ALU check](https://github.com/ROCm/rocm-systems/blob/6c2d377caf66cb441d35bc0c71dd4fb633b298ac/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/memory_wait_scoreboard.cpp#L489) · [Wait application](https://github.com/ROCm/rocm-systems/blob/6c2d377caf66cb441d35bc0c71dd4fb633b298ac/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/memory_wait_scoreboard.cpp#L2828)

## Actionable items

None.

## Suggestions

### Handle delegated reads consistently when only vector results are pending

The short-span check defers to the operand probe when a delegate is active. That probe looks for a delegate only when a scalar result is pending. The C++ test redirects a vector add’s source from `v2` to `v12` before the checker runs. With a load into `v12` as the sole pending result, the probe checks `v2` and misses the hazard. Adding an unrelated pending scalar result makes it report the hazard. The scalar guard predates this PR. [Operand probe](https://github.com/ROCm/rocm-systems/blob/6c2d377caf66cb441d35bc0c71dd4fb633b298ac/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/memory_wait_scoreboard.cpp#L564) · [Existing test on the base](https://github.com/ROCm/rocm-systems/blob/a827996260e7/emulation/rocjitsu/tests/memory_wait_scoreboard_test.cpp#L4897)

The built-in delegate call sites I traced prepare temporary values inside execution, after the ALU wait check. The register-to-register binding in the test is installed explicitly before that check. The suggested fix makes the fallback consistent for this use of the delegate API. The extended test checks that both cases report the pending `v12` load. [Wait check at issue](https://github.com/ROCm/rocm-systems/blob/6c2d377caf66cb441d35bc0c71dd4fb633b298ac/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/compute_unit.cpp#L4411) · [Fix and test, `d040ab56abe`](https://github.com/newling/rocm-systems/commit/d040ab56abe2b58b274f5a70dd1b47bbd7375e06)

I compared the generated x86-64 code at `-O3`. AMD Clang 24 already loads the delegate pointer in the vector-only operand loop, and the suggested change simplifies the branch sequence. With GCC 13.3 the change adds a memory comparison and a branch for each operand visited in that loop. Runtime impact is unmeasured.

### Include standard types directly

Include `<cstddef>` for `std::size_t` in the wait decoder and `<cstdint>` for `uint16_t` in the direct scalar access helper. [Include cleanup, `b90796fd30f`](https://github.com/newling/rocm-systems/commit/b90796fd30f54d2a02e3690c6d6d533eea7cbaed)
