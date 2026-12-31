> This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-systems#19060](https://github.com/ROCm/rocm-systems/pull/19060)

Independent review of `bc14c3d2257b` on develop `bae7eb9fde5e`, covering all 40 changed files. The suggestion branch adds one test commit over the reviewed head, changing one file (+125/-1). [Suggestion branch](https://github.com/newling/rocm-systems/tree/review/pr19060-suggestions) · [Combined diff against the submitted PR head](https://github.com/newling/rocm-systems/compare/bc14c3d2257b7a82e3cbccc63c9d492675138800...f399384a1cfae8cdb33d939c04565d4ba6be6477)

## Tests

A Clang 23 Release build ran the full CTest inventory on the suggestion branch, whose library is identical to the reviewed head. Of 27,389 entries, 2,279 were skipped and all others passed except `SimulatedKfdTest.DaemonGpuDoorbellUsesClientAllocationAddressUntilUnmapped`. That test fails at its doorbell mapping assertion on unmodified develop on the same host and does not involve this change. The memory-wait, wait-check, instrumentor, WMMA and dual-issue suites passed on both revisions, and the changed generator tests passed (1,940 passed, 2 skipped). Rerunning `scripts/generate-amdisa.sh` on the reviewed head changed no files.

Beyond the PR's tests, I ran each newly declared VALU form through the existing execution footprint oracle, `check_vector_footprints`. It executes the instruction under a register-access observer, then places a one-byte pending write on every VGPR, lane and byte. The scoreboard must report a hazard exactly where execution accessed the register. The sweep decoded 2,513 declared forms: 208 CDNA5 VOP3P forms in two operand layouts, 48 scaled WMMA forms, 399 VOPD3 pairs, and every two-dword VOPD pair on RDNA3, RDNA3.5, RDNA4 and CDNA5 (1,858). Eight F8F6F4 encodings with an invalid A format fail execution before reading any register, so the oracle cannot run them. The other 2,505 forms all matched, with and without an unrelated pending scalar result. The CDNA5 forms also matched with VGPR-MSB values `0x55` and `0x41`. CUBE on all ten AMDGPU targets and the RDNA4 FP8/BF8 DOT4 forms also matched.

| Mutation | Result |
| --- | --- |
| Declare `V_SWMMAC_BF16F32_16X16X64_BF16` explicit | The sweep fails: the accumulator word past the destination is read without a report. The PR's flag and sparse-matrix tests also fail. |
| Skip the condition-register check on the explicit path | Four PR tests fail, including the VOPD `CNDMASK` VCC and CDNA5 global memory cases. |

ThreadSanitizer, model timings and a sweep of the declared memory forms (global loads and stores, tensor transfers) were not run.

## Summary

The scoreboard checks every issued instruction for a read or overwrite of a register whose memory result is still pending. Its cheap first step probes the decoded operands. When that probe can miss an access, the precise check runs. This PR lets the generator declare, per instruction class, that the listed operands cover every register access except EXEC, VCC, SCC and M0 (`EXPLICIT_REGISTER_ACCESSES`). With that declaration the operand probe stays on the fast path while unrelated scalar results are pending, provided the condition registers have nothing pending. The declaration covers valid VOPD and VOPD3 pairs, CDNA5 dense and scaled WMMA, packed FP32 add and multiply, tensor transfers, and RDNA4 and CDNA5 global loads and stores.

Two facts that the scoreboard used to restate now come from the generator. [`scale_selection()`](https://github.com/ROCm/rocm-systems/blob/bc14c3d2257b7a82e3cbccc63c9d492675138800/emulation/rocjitsu/lib/python/amdisa/codegen/_generator.py#L6565) drives both the scaled WMMA handler's lane reads and the scoreboard's scale-lane mask. [`emit_masked_ternary32`](https://github.com/ROCm/rocm-systems/blob/bc14c3d2257b7a82e3cbccc63c9d492675138800/emulation/rocjitsu/lib/python/amdisa/codegen/execute/rj_arith_float.py#L4037) emits the CUBE and FP8/BF8 DOT4 handlers together with the `MaskedTernary` declaration the scoreboard reads. That replaces hand-maintained opcode lists in [`check_instruction_pending`](https://github.com/ROCm/rocm-systems/blob/bc14c3d2257b7a82e3cbccc63c9d492675138800/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/memory_wait_scoreboard.cpp#L1249). Operands bound to another backend keep the conservative route: [`redirected_vector_inputs`](https://github.com/ROCm/rocm-systems/blob/bc14c3d2257b7a82e3cbccc63c9d492675138800/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/memory_wait_scoreboard.cpp#L515) sends redirected ordinary VALU inputs to the precise check, and matrix inputs bound to another backend use the encoded bank only when [`bindings_allow_matrix_reads`](https://github.com/ROCm/rocm-systems/blob/bc14c3d2257b7a82e3cbccc63c9d492675138800/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/memory_wait_scoreboard.cpp#L497) accepts the bindings.

The one CDNA5 matrix whose tied accumulator is wider than its destination, `V_SWMMAC_BF16F32_16X16X64_BF16`, stays outside the declaration. The decoder [withdraws its listed-vector probe](https://github.com/ROCm/rocm-systems/blob/bc14c3d2257b7a82e3cbccc63c9d492675138800/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/isa/decoder.cpp#L144) before computing the short register span from #19181. The [tensor shortcut](https://github.com/ROCm/rocm-systems/blob/bc14c3d2257b7a82e3cbccc63c9d492675138800/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/compute_unit.cpp#L2792) in `track_memory_wait` issues the same single event as the general classifier. Under its guards (nonzero EXEC, no execution failure), the general path would issue it the same way and add nothing else.

## Actionable items

None.

## Suggestions

### Check every declared form against execution

The declaration is assigned per generator class: every valid VOPD pair, every dense CDNA5 WMMA, both packed FP32 operations and the GFX12 global transfers. New opcodes in those classes will inherit it. The PR's tests assert the flag by constructor name, run two dual-issue pairs through the execution oracle and cover targeted scenarios. The remaining declared forms rely on the generator being right, and a form with an unlisted access would silently lose its diagnostics. Commit `f399384a1cf` adds `ExplicitRegisterAccessFormsMatchObservedVectorAccesses`, which feeds every declared CDNA5 matrix, scaled matrix and packed form, and every dual-issue operation in both slots, through `check_vector_footprints`. It repeats each check with an unrelated scalar result pending so the new path is taken, and adds that pending-scalar option to the helper. It takes about 3.5 s, below the existing `MfmaBroadcastChecksOnlySelectedSourceLanes` (5 s). The declared memory forms would need a different setup and are not included. [Sweep test commit](https://github.com/newling/rocm-systems/commit/f399384a1cfae8cdb33d939c04565d4ba6be6477) · [Footprint oracle](https://github.com/ROCm/rocm-systems/blob/bc14c3d2257b7a82e3cbccc63c9d492675138800/emulation/rocjitsu/tests/memory_wait_scoreboard_test.cpp#L8453)

### Re-time on current develop

Memory-wait checking is on by default, so this path runs in ordinary emulation. The description's timings were taken against `914883fccd9e`, before #19181 added the decode-time short-span probe. That probe now also applies to newly declared forms whose operands fit within eight registers, and both changes shorten the same per-instruction check. The gain over current develop is therefore unknown. The changes the description recommended landing first (#19057, #19061 and #19063) have also merged, so the gfx1100 FP32 VALU case can now be rechecked as the description proposes.

## Commentary

The scaled WMMA scale lanes also hold under the register borrowing from #19058. For 32-bit scales, when nothing observes register access, the handler passes the whole packed scale VGPRs to the arithmetic kernel along with the selected half in `controls`. A local probe ran both scaled matrix shapes with all four half selections. Changing every unselected scale lane left the result bit-identical, changing one selected lane changed it, and the borrowed result matched the observed per-lane path, which zeroes unselected lanes. The scoreboard therefore protects exactly the scale lanes that affect the result.
