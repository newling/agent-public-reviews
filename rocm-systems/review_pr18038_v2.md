This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-systems#18038](https://github.com/ROCm/rocm-systems/pull/18038)

Second review of `7d3fa3f07ae2f3520e6d27bb05ba6f4f4c15d1e4`, based on `develop` commit `a54610d825a`. It follows the [first review](https://github.com/ROCm/rocm-systems/pull/18038#pullrequestreview-6291137684) and the [discussion of direct-to-LDS waits versus races](https://github.com/ROCm/rocm-systems/pull/18038#issuecomment-7602000269). The focus here is what a user can learn from a binary, when to switch tools, and what a production scan costs. The [V2 suggestion branch](https://github.com/newling/rocm-systems/tree/review/pr18038-v2-suggestions) adds [one diagnostic-only commit](https://github.com/newling/rocm-systems/compare/7d3fa3f07ae2f3520e6d27bb05ba6f4f4c15d1e4...6a62c4920d38ef26ee5f7090235b897c3927a860) directly to the reviewed head.

## Tests

All **1,043/1,043 waitcheck CTest entries** passed on the submitted head in a Release clang-18 build; **1,044/1,044** passed on the suggestion commit. In the original suggestion-branch test, reverting the message change made both the new assertion and the tightened existing test fail. The production scans were offline. The execution comparisons below are from the first review's gfx942 simulator runs; no GPU run or ConSan capture was performed.

Both earlier fixes also passed their original **CLI** reproducers on the submitted head. A DS read at byte zero after a direct-to-LDS load required `vmcnt(0)` with either address spelling (`0 + 0` or `-4 + 4`, exit `4`); inserting the wait cleared the warning (exit `0`). An image with one completed entry and one unresolved indirect branch now reports `kernels=1/2 instructions=3 memory-events=1 diagnostics=>=1` and returns `2`. Neither finding needs to be reopened.

## Summary

**Use waitcheck when you have final machine code and want to know which instruction might need a stronger wait.** On its [nine supported targets](https://github.com/ROCm/rocm-systems/blob/7d3fa3f07ae/emulation/rocjitsu/docs/sphinx/reference/waitcheck.md#supported-architectures), it can analyze branches your workload never took and name the producer, consumer, and counter threshold. It does not establish that a workload reaches the warning, or that a clean kernel has no races. No new defect in the promised detection behavior was reproduced in this round.

| User question | Tool to use | What the result means |
| --- | --- | --- |
| Could one wave read or overwrite a register too early? | Offline `rj_waitcheck`; simulator core memory-wait checker if a launch is available | The former looks for modeled paths in the binary; the latter checks register accesses during that execution. In the scalar-load probe, both flagged the read of `s8`. |
| Did a direct load into LDS finish before the same wave read those bytes? | Waitcheck for its documented gfx942/gfx950 entry-block case; simulator race plugin for executed LDS addresses | The static check can prove certain overlaps for the first work-item, with known M0 and DS address. The simulator core alone was quiet; the race plugin reported byte zero for both address spellings. |
| Did two waves use overlapping LDS bytes without a workgroup barrier? | Simulator race plugin, or ConSan for a supported instrumented kernel and capture | In the two-wave tile probe, waitcheck was quiet with and without the barrier. Without it, the race plugin reported a read-after-write on LDS byte 508 even though all 128 outputs matched. Adding `__syncthreads()` cleared the report. |
| Did the launch use an instruction or lane configuration with undefined ISA behavior? | Simulator ISA diagnostics | This is a different question from a missing wait or an unordered LDS access. |

[ConSan's LDS analysis](https://github.com/ROCm/rocm-systems/blob/7d3fa3f07ae/emulation/rocjitsu/docs/consan.md#available-analysis) checks cross-wave conflicts and same-instruction store collisions between lanes. It is **not** a general checker for two different instructions in one wave. In particular, its admitted gfx942/gfx950 `buffer_load… offen lds` forms [require the original block to drain VM before another memory operation](https://github.com/ROCm/rocm-systems/blob/7d3fa3f07ae/emulation/rocjitsu/docs/consan.md#L801). The [waitcheck reference](https://github.com/ROCm/rocm-systems/blob/7d3fa3f07ae/emulation/rocjitsu/docs/sphinx/reference/waitcheck.md#known-limitations), [simulator core](https://github.com/ROCm/rocm-systems/blob/7d3fa3f07ae/emulation/rocjitsu/docs/memory-wait-diagnostics.md), and [race plugin](https://github.com/ROCm/rocm-systems/blob/7d3fa3f07ae/emulation/rocjitsu/docs/race-detector.md) describe the respective checks. The checker guide now points readers to the execution tools; a table like this in the handbook would help users choose among them.

**How to read a clean or noisy result.** At a control-flow join, waitcheck merges possibly pending events and takes the minimum age for matching events. A producer can contribute more than one event. For relevant candidates, bounded path checks can disprove an apparent conflict; an inconclusive search is not, by itself, a reason to drop the warning. This differs from an unresolved successor or an exceeded pending-event limit, which marks coverage incomplete. A completed scan is still conditional on the modeled instructions, operands, and addresses. The offline checker and the simulator [share event classification](https://github.com/ROCm/rocm-systems/blob/7d3fa3f07ae/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/memory_wait_scoreboard.cpp#L1884); agreement is useful evidence, not an independent ISA oracle. Counter-parity output is advisory, not a reason by itself to weaken an emitted wait. [Event merge](https://github.com/ROCm/rocm-systems/blob/7d3fa3f07ae/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/code/analysis/waitcheck/state.cpp#L785) · [Path checks](https://github.com/ROCm/rocm-systems/blob/7d3fa3f07ae/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/code/analysis/waitcheck/path_replay.cpp#L3299)

## Actionable items

### Tell the user why control flow is incomplete

On the submitted head, selecting gfx942 image 144 from the ROCm 7.2 hipTensor host library reports `incomplete control flow in .text+0xee80`, `kernels=0/6`, exit `2`. The offset alone doesn't tell the user whether a call target was unknown or the code ran out. On the same input, [commit 6a62c4920d3](https://github.com/newling/rocm-systems/commit/6a62c4920d38ef26ee5f7090235b897c3927a860) adds `(unresolved target of s_swappc_b64)`; the count and exit status are unchanged. The two regression assertions distinguish the unresolved call and `s_setpc_b64` cases. This helps users triage incomplete coverage without implying that the call should have been resolved. For known branch/call targets, the precise condition is “no decoded block starts at the target,” not necessarily “the address is outside `.text`.” [Submitted message](https://github.com/ROCm/rocm-systems/blob/7d3fa3f07ae/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/code/analysis/waitcheck.cpp#L1712) · [Target lookup](https://github.com/ROCm/rocm-systems/blob/7d3fa3f07ae/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/code/basic_block.cpp#L505)

## Suggestions

### Document the difference between the event limit and process memory

On the **submitted head**, these two runs used the same RCCL **host library**, gfx942 image 1, entry `0x2119000` (`ncclDevKernel_Generic_1`), wave64, and one worker:

| `--max-cfg-event-mib` | Wall time | Peak process RSS | Result |
| --- | ---: | ---: | --- |
| 512 (default) | 47.53 s | 19.32 GiB | Pending-event limit exceeded, exit 2 |
| 8192 | 85.31 s | 27.54 GiB | Pending-event limit exceeded, exit 2 |

The [option](https://github.com/ROCm/rocm-systems/blob/7d3fa3f07ae/emulation/rocjitsu/docs/sphinx/reference/waitcheck.md?plain=1#L45) limits **retained pending-event storage per control-flow graph**, not RSS. The [budget check](https://github.com/ROCm/rocm-systems/blob/7d3fa3f07ae/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/code/analysis/waitcheck.cpp#L1633) doesn't include the whole process, and [call-context expansion already has a separate node bound](https://github.com/ROCm/rocm-systems/blob/7d3fa3f07ae/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/code/analysis/waitcheck.cpp#L868). Neither run was killed, and no heap profile was collected. The useful change for CI users is a sentence beside the option: even `-j 1` can need substantially more memory than this setting, and concurrent workers can add to that demand. Raising the setting did not complete this entry.

### Make long scans easier to observe

A hipBLASLt directory scan was stopped after 46 min 40 s without a final summary. It used `--summary-only` and wrote hazards to JSONL, so silence was expected; it is not evidence of a hang. An opt-in current-file or completed-input count on **stderr** would let users monitor a long sweep without changing machine-readable output. [CLI options](https://github.com/ROCm/rocm-systems/blob/7d3fa3f07ae/emulation/rocjitsu/tools/waitcheck_main.cpp#L516)

## Scope decisions

- **Coverage follows discovery.** In the shared-library sweeps below, hipTensor had 248/124 incomplete images (gfx942/gfx950); the sampled call was indirect. RCCL had 2/1 images exceed the pending-event limit. rocFFT had 2/1 without kernel descriptors; its device callbacks are not standalone dispatch entries. Reporting these cases as incomplete is preferable to certifying unchecked code. There is no request to infer new indirect targets or invent entry state for callbacks.
- **Check the denominator as well as the exit code.** `--no-fail` suppresses the hazard exit, not analysis errors. The two shared-library sweeps returned `2`. Conversely, a section-header-stripped HIP host beside one clean device image returned `0` with `ignored=1 code-objects=1/1`: only the discovered image was checked. Use the original host or device ELF for that input. This is a documented [input-discovery limitation](https://github.com/ROCm/rocm-systems/blob/7d3fa3f07ae/emulation/rocjitsu/docs/sphinx/reference/waitcheck.md#known-limitations), not a missing race rule.

## Commentary

**Production coverage and cost.** These are the original ROCm 7.2 sweeps at `3a7e21a1066`, **not** new whole-library runs at the submitted head. “Entries” means distinct kernel entry/wave-size groups, not descriptor names. The shared-library selection was 55 candidate files; 36 were ignored on each target.

| Input | Target / workers | Completed images | Completed entries | Wall time | Peak RSS |
| --- | --- | ---: | ---: | ---: | ---: |
| rocBLAS kernel library | gfx942 / 16 | 203/203 | 17,220/17,220 | 36.43 s | 0.64 GiB |
| Shared-library candidates | gfx942 / 16 | 2,068/2,320 | 149,399/151,743 | 6 min 46 s | 90.37 GiB |
| Same candidates | gfx950 / 4 | 1,201/1,327 | 87,151/88,323 | 4 min 40 s | 43.35 GiB |

The separate gfx942 hipBLASLt per-file log covers **37 of 556** files: 23 completed with zero analysis errors, six `Alik` inputs hit the 600 s timeout (status `124`), and eight runs were terminated (status `143`). Two other `Alik` files did finish (563 s and 578 s at `-j 2`). Four separate StreamK timing logs record SIGTERM at about 271 s; they do **not** establish a ten-minute runtime. In one StreamK file, 48 individually selected entries did finish: 0.07–41.60 s each, with one warning each. Sampling identified a cost worth profiling: in entry `0x2fce00`, instrumentation recorded 453 calls to the diagnostic filter across 227 consumer offsets, for one emitted warning. Seven exploratory debugger samples across the slow cases landed in path checking; that is a lead, not an allocation profile or a reason to redesign the search in this PR.

**One warning worth taking to the library, separately from this PR.** On the submitted head, the StreamK command below reported `missing s_waitcnt lgkmcnt(0) before def of s45`. Disassembly confirms three consecutive instructions in the same block of the shipped gfx942 entry:

```asm
; .text+0x2fd20c
s_load_dwordx8 s[40:47], s[0:1], 0x50   ; s45 receives the dword at base + 0x64
s_load_dwordx4 s[48:51], s[0:1], 0x70
s_load_dword   s45,      s[0:1], 0x8c   ; s45 receives a different dword
```

[MI300 ISA section 8.3](https://www.amd.com/content/dam/amd/en/documents/instinct-tech-docs/instruction-set-architectures/amd-instinct-mi300-cdna3-instruction-set-architecture.pdf#page=70) permits scalar memory operations to complete out of order. The `s_waitcnt lgkmcnt(0)` at `.text+0x2fd2a0` waits for both loads, but does not order their writes to `s45`. If the two argument slots differ, the later-issued load is not guaranteed to win. One subsequent path overwrites `s45` with `s_mov_b32 s45, s13`; the library triage question is whether a real dispatch consumes the contested value. No wrong application result was demonstrated. Similarly, the complete rocBLAS scan processed 80,112,084 instructions and emitted 179,277 diagnostics; those reports were not individually classified. Their count measures neither distinct bugs nor checker accuracy.

## Reproduce the checks

Set `BUILD_DIR` to a Release build of the reviewed revision and `ROCM_PATH` to a ROCm 7.2 installation. The RCCL commands are independent and can need roughly 28 GiB even at one worker. The hipTensor and RCCL checks are expected to exit `2`; run them separately if your shell exits on errors. On the StreamK input, omit `--summary-only` to see the producer and consumer; `--no-fail` keeps a completed scan with a warning at exit `0`.

```sh
RJ="$BUILD_DIR/tools/rj_waitcheck"
"$RJ" --summary-only --no-fail --target gfx942 --code-object-index 144 \
  "$ROCM_PATH/lib/libhiptensor.so.0.1.70200"

for mib in 512 8192; do
  /usr/bin/time -f '%e s, %M KiB peak RSS' "$RJ" --summary-only --no-fail -j 1 \
    --target gfx942 --code-object-index 1 --kernel-entry 0x2119000 --wave-size 64 \
    --max-cfg-event-mib "$mib" "$ROCM_PATH/lib/librccl.so.1.0.70200"
done

sk="$ROCM_PATH/lib/hipblaslt/library/TensileLibrary_B8NB8N_B8NB8N_UA_Type_B8NB8N_HPA_ExperimentalStreamK_Contraction_l_Ailk_Bjlk_Cijk_Dijk_gfx942.co"
"$RJ" --no-fail --target gfx942 --code-object-index 0 --kernel-entry 0x2fce00 --wave-size 64 "$sk"
```

To repeat the shared-library sweep in Bash, use an empty output directory for the JSONL file. The historical gfx942 run with 16 workers peaked at **90.37 GiB**. To investigate on a smaller machine, start with a single entry as above.

```bash
mapfile -d '' -t solibs < <(find "$ROCM_PATH/lib" -maxdepth 1 -type f -name '*.so.*.*' -print0)
/usr/bin/time -v "$RJ" --exhaustive --target gfx942 --summary-only -j 16 --no-fail \
  --diagnostics-jsonl solibs-gfx942.jsonl "${solibs[@]}"
```
