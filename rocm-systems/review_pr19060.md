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

### Optional follow-up: declare other register-explicit instructions

The CDNA5 machine-readable ISA marks only EXEC, SCC, M0, VCC and PC as implicit operands. The instructions below name every other register they access, but none is declared at the reviewed head. The counts are static occurrences in the 140 gfx1250 TensileLite code objects of the [test corpus](https://github.com/ROCm/rocjitsu-test-corpus/tree/b7fd094ada7cfc6b0f070943353ad3ac9164199d/corpus/tensile/artifacts), about 18.9 million instructions in total. They are not weighted by execution, so counting exact-check entries per opcode during a model run would rank them better. [CDNA5 XML](https://github.com/ROCm/rocm-systems/blob/bc14c3d2257b7a82e3cbccc63c9d492675138800/shared/machine-readable-isa/isa/amdgpu_isa_cdna5.xml)

| Instructions | Path at the reviewed head | Static count in the corpus GEMMs |
| --- | --- | ---: |
| Buffer loads and stores | Listed-vector probe, but the exact check whenever a scalar result is pending | 881,815 |
| SWMMAC whose accumulator is no wider than its result | Listed-vector probe, but the exact check whenever a scalar result is pending | 39,278 |
| `V_CVT_PK_BF16_F32`, `V_CVT_PK_F16_F32` | Exact check whenever a memory result is pending | 115,780 |
| `V_FMA_MIX*` | Exact check whenever a memory result is pending | 67,792 |
| `V_READFIRSTLANE_B32` | Quick probe only while a scalar result is also pending. The scalar rule special-cases it, but it lacks `DIRECT_REGISTER_ACCESSES`. | 46,528 |
| `DS_LOAD_TR*`, `GLOBAL_LOAD_TR*` | Exact check whenever a memory result is pending | 3,966 (DS only) |
| Async global-LDS transfers, 16-bit packed arithmetic, `V_CVT_SCALEF32_*`, `V_BITOP3_*`, `V_MBCNT_*`, `V_MAD_NC_U64_U32`, `V_PERMLANE*`, `V_CMPX_*` | Exact check whenever a memory result is pending | Not used by these GEMMs |
| Global, buffer and flat atomics, returning DS atomics, scratch and flat transfers | Exact check whenever a memory result is pending | Not used by these GEMMs |

These GEMMs contain no global loads, stores or VOPD, so of this PR's declarations they reach only packed FP32 add and multiply (223,840), dense WMMA and a few tensor transfers. `V_MOVREL*`, `V_SWAPREL_B32`, the block transfers and the cluster loads take an M0-dependent register or lane set and should stay on the exact path.

### Optional follow-up: out-of-range CDNA5 sources

Independent of this PR. The CDNA5 ISA (section 3.3.2.2) specifies that an out-of-range VALU source reads as VGPR0, and that an out-of-range VOPD source reads VGPR (address % 4). On CDNA5 the emulator reads zero instead. RDNA1 and RDNA2 use VGPR0, and RDNA3.5 applies the VOPD rule. In a local probe, a CDNA5 wave owned 16 VGPRs with `v[r] = 100.0 + r`:

- `v_add_f32_e32 v2, v22, v1` wrote 101.0. The ISA expects 201.0, reading `v0`.
- `v_dual_add_f32 v4, v22, v5 :: v_dual_mov_b32 v7, v1` wrote `v4` = 105.0. The ISA expects 207.0, reading `v2`.

The listed-vector probe already sends out-of-range indices to the exact check, so this PR's fast path is unaffected. Execution and the exact check, however, cannot protect the register the hardware reads. Only programs that read past their VGPR allocation are affected. [VGPR0 fallback selection](https://github.com/ROCm/rocm-systems/blob/bc14c3d2257b7a82e3cbccc63c9d492675138800/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/register_access.h#L1950)

## Commentary

I also compared the declarations with the public [CDNA5 ISA](https://www.amd.com/content/dam/amd/en/documents/instinct-tech-docs/instruction-set-architectures/amd-instinct-cdna5-instruction-set-architecture.pdf) (27-July-2026) and its XML. Apart from the out-of-range rule above, no declared instruction accesses a register outside its listed operands and EXEC, VCC, SCC and M0. These checks matched:

- VOPD and VOPD3 apply each VGPR-MSB field to both slots. FMAMK's second source uses the SRC2 bits, and accumulating forms use the DST bits (section 3.3.2.3; the VOPD rows of that table are in the PDF).
- VOPD3 `V_DUAL_CNDMASK_B32` can take any SGPR as its select (section 7.8.1). The decoder lists it as an explicit operand.
- Each WMMA scale selector chooses lanes 0-15 or 16-31, except that the 32-row F4 A scale uses all 32 lanes. Scale sources ignore VGPR-MSB, read only bits [7:0] of an SGPR and treat inline zero as 0x7F (section 7.12.6.2). Bit 2 of each scale OPSEL field is a reuse hint, not a selector, as `scale_selection()` assumes.
- F8, F6 and F4 factors occupy 16, 12 and 8 VGPRs, and `V_WMMA_BF16F32_16X16X32_BF16` takes an eight-VGPR F32 C.
- Tensor instructions read two or four SGPR descriptor groups and no VGPRs (section 10.11.1).
- Global transfers use a 64-bit VGPR address, or an SGPR base with a 32-bit VGPR offset (section 10.2).
- VCC shares SGPR storage only on CDNA3, so the condition-register gate does not disable the new path on gfx1250.

The scaled WMMA scale lanes also hold under the register borrowing from #19058. For 32-bit scales, when nothing observes register access, the handler passes the whole packed scale VGPRs to the arithmetic kernel along with the selected half in `controls`. A local probe ran both scaled matrix shapes with all four half selections. Changing every unselected scale lane left the result bit-identical, changing one selected lane changed it, and the borrowed result matched the observed per-lane path, which zeroes unselected lanes. The scoreboard therefore protects exactly the scale lanes that affect the result.
