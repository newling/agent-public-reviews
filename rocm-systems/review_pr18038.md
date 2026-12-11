This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-systems#18038](https://github.com/ROCm/rocm-systems/pull/18038)

Reviewed `3a7e21a10666` against its parent `11683178dca5` on `develop`, including the prior PR discussion. This review checks the offline checker and CLI against their stated behavior. The execution-time tools are points of comparison, not a coverage target for waitcheck. The [suggestion branch](https://github.com/newling/rocm-systems/tree/review/pr18038-suggestions) starts at the reviewed head. Its [complete diff](https://github.com/newling/rocm-systems/compare/3a7e21a106660bd024a3104ca5f9dd78c3faf19e...a58feae16a03965cf229c386e3f7bbc066dcef36) contains only the two fixes below.

## Tests

The submitted head passed all 1,040 Release waitcheck CTest entries. The two-fix branch (`a58feae16a0`) passed all 1,041, plus 686 related tests and the existing DS address-wrap execution regression. Both review regressions failed before their fixes. The execution comparisons below used gfx942 emulation; I did not run on hardware or collect a ConSan capture.

## Summary

Waitcheck can find an instruction that uses a result before the hardware is required to make it ready, even before you have a runnable workload. It reads final device code, identifies the producer and consumer, and reports the counter threshold. A corpus scan of 24 shipped gfx942 AITER dQ converters completed all 24 entries and produced 384 warnings. In the FP16 HD64 image, the generated replay command reproduced all eight warnings. The first two connect LDS reads at `.text+0x2e0` and `+0x2e8` to buffer stores at `+0x310` and `+0x31c`, across a workgroup barrier. [Code object](https://github.com/ROCm/rocm-libraries/blob/e9843682a1cfb31422ad0d5c991a57c4fe8bb617/dnn-providers/hip-kernel-provider/src/engines/asm_sdpa_engine/asm/asm_kernels/gfx942/fmha_v3_bwd/bwd_hd64_dq_convert_fp16.co)

I compiled small HIP applications and compared the same binaries offline and in the simulator, including a direct-to-LDS case to check the distinction raised in the [PR discussion](https://github.com/ROCm/rocm-systems/pull/18038#issuecomment-7602000269). These are the results for the unsynchronized versions on the submitted checker.

| gfx942 operation | Offline waitcheck | Simulator core wait checker | Simulator with race plugin |
| --- | --- | --- | --- |
| Scalar load followed by a move from its destination | Required `lgkmcnt(0)` | Warned about the read of `s8` | Reported the core SGPR finding |
| Direct global-to-LDS load followed by a DS read at byte zero | Required `vmcnt(0)` with the zero-base encoding; missed the equivalent address below | Quiet | Reported the LDS read in both cases |
| Two waves write a shared tile and read one another’s elements | Quiet | Quiet | Reported a conflicting LDS read, even though all 128 output values matched |

Adding the appropriate wait cleared the first two cases. Adding `__syncthreads()` cleared the third. The ordinary simulator scoreboard checks executed register accesses using the actual launch. The race plugin consumes those core reports and also observes addresses, waves and workgroup synchronization. The offline checker can explore untaken branches, and its direct-to-LDS check can establish certain first-lane overlaps in a dispatch entry block on gfx942 and gfx950. A clean static result on the tile kernel is consistent with that scope. [Waitcheck coverage and targets](https://github.com/ROCm/rocm-systems/blob/3a7e21a10666/emulation/rocjitsu/docs/sphinx/reference/waitcheck.md#known-limitations) · [Core wait diagnostics](https://github.com/ROCm/rocm-systems/blob/3a7e21a10666/emulation/rocjitsu/docs/memory-wait-diagnostics.md) · [Race detector](https://github.com/ROCm/rocm-systems/blob/3a7e21a10666/emulation/rocjitsu/docs/race-detector.md)

ConSan is the instrumented-execution option. It prepares selected native kernel entries, captures executed accesses and barrier observations, then analyzes the saved capture for cross-wave LDS conflicts and same-store lane collisions within its supported profiles. The simulator’s `isa-undefined` diagnostics cover a different class of errors, such as invalid instruction operands or active-lane combinations. Counter-parity output from waitcheck is advisory: a wait with no attributable dependency in the model can still enforce an ordering that matters in execution. [ConSan scope](https://github.com/ROCm/rocm-systems/blob/3a7e21a10666/emulation/rocjitsu/docs/consan.md#available-analysis) · [ISA diagnostics](https://github.com/ROCm/rocm-systems/blob/3a7e21a10666/emulation/rocjitsu/docs/isa-diagnostics.md)

## Actionable items

### Check the effective DS address before testing LDS bounds

With one active work-item, `m0 = 0` and a direct load into LDS byte zero, these two reads address the same four bytes. The submitted checker exits `4` for the first spelling and `0` for the second.

```asm
v_mov_b32_e32 v3, 0                 // case A
ds_read_b32 v1, v3

v_mov_b32_e32 v3, -4                // case B
ds_read_b32 v1, v3 offset:4
```

The checker rejects the raw VGPR value against the LDS size before adding the instruction offset. Rocjitsu forms the 32-bit offset first; its existing execution regression uses the same `-4 + 4` address. The race plugin reported byte zero in both launches; inserting `s_waitcnt vmcnt(0)` between the direct load and either read cleared the conflict. [Commit cfe39bb9031](https://github.com/newling/rocm-systems/commit/cfe39bb90312b5f3e246cc1781e713daf722fc53) checks the effective address and covers adjacent disjoint and out-of-bounds controls. It changes neither the instructions nor the lanes the checker tracks. [analyzer.h:1094](https://github.com/ROCm/rocm-systems/blob/3a7e21a10666/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/code/analysis/waitcheck/analyzer.h#L1094) · [Simulator address calculation](https://github.com/ROCm/rocm-systems/blob/3a7e21a10666/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/lds_allocation.h#L12) · [Existing execution regression](https://github.com/ROCm/rocm-systems/blob/3a7e21a10666/emulation/rocjitsu/tests/ds_memory_snapshot_test.cpp#L531)

### Include completed kernels in the instruction and memory-event totals

I compiled one ELF with a scalar-load hazard in one entry and an unresolved indirect branch in a second. Checking the first entry alone counted three instructions, one memory event and one hazard. Checking the whole image correctly returned `2`, recovered the hazard and reported `kernels=1/2`, but printed `instructions=0 memory-events=0`. This also occurred with JSONL and counter-parity output enabled. [Commit a58feae16a0](https://github.com/newling/rocm-systems/commit/a58feae16a03965cf229c386e3f7bbc066dcef36) counts the work for each completed or independently recovered entry once. The same image now reports `instructions=3 memory-events=1 diagnostics=>=1` and retains its incomplete exit status. [waitcheck_main.cpp:905](https://github.com/ROCm/rocm-systems/blob/3a7e21a10666/emulation/rocjitsu/tools/waitcheck_main.cpp#L905)

## Suggestions

Add a short pointer from the checker guide to the simulator race detector and ConSan for users investigating missing workgroup barriers. The guide already links to the register scoreboard; the two-wave tile example above shows when the other tools supply the relevant evidence. [Checker guide](https://github.com/ROCm/rocm-systems/blob/3a7e21a10666/emulation/rocjitsu/docs/waitcheck/README.md)

## Scope decisions

For a host binary processed with `llvm-objcopy --strip-sections`, check the original host or its device code object. The host still ran, but the loader discovers embedded HIP bundles by their section name, `.hip_fatbin`. Checking that host alone returned `2`. Sweeping it next to one clean image returned `0` with `ignored=1 code-objects=1/1`: only the clean image was analyzed. Normal `--strip-all` preserved discovery. The sweep totals describe *discovered* images; recognizing HIP payloads without section headers would be a new input-discovery rule, not a fix to a wait check. No loader change is requested. [Sweep contract](https://github.com/ROCm/rocm-systems/blob/3a7e21a10666/emulation/rocjitsu/docs/sphinx/reference/waitcheck.md#report-format) · [Host section discovery](https://github.com/ROCm/rocm-systems/blob/3a7e21a10666/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/code/executable.cpp#L302)

## Commentary

All nine earlier inline threads are resolved. I checked their dispositions on this revision:

- **Loader-visible bytes and incomplete entries.** Current tests reject loader writes into executable text or descriptors, withhold shared-wait recommendations when coverage is incomplete, suppress unreplayable entry/wave aliases, and require an explicit wave size before decoding a selected descriptorless function. The separate partial-sweep finding above concerns work totals after a valid entry has been recovered. [Prior review](https://github.com/ROCm/rocm-systems/pull/18038#pullrequestreview-6284424803)
- **Mixed inputs and reporting.** A compressed Clang bundle with HIP and OpenMP entries listed both kernels in its HIP image. The invalid-UTF-8 path/name and short-prefix file-loading regressions passed. [CLI regressions](https://github.com/ROCm/rocm-systems/blob/3a7e21a10666/emulation/rocjitsu/tests/tools/rj_waitcheck_smoke_test.cpp) · [Prefix-read regression](https://github.com/ROCm/rocm-systems/blob/3a7e21a10666/emulation/rocjitsu/tests/code/file_loading_test.cpp)
- **Index ownership and public target IDs.** Source inspection confirms that the CLI constructs one function inventory per image and shares it across kernel batches, and the public API now uses `rj_code_target_id_t`. The C-header and dynamic-loading checks passed. I did not repeat the earlier large-image timing. [Image inventory](https://github.com/ROCm/rocm-systems/blob/3a7e21a10666/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/code/analysis/waitcheck.cpp#L8177) · [Public API](https://github.com/ROCm/rocm-systems/blob/3a7e21a10666/emulation/rocjitsu/lib/rocjitsu/include/rocjitsu/analysis/rj_waitcheck.h)
