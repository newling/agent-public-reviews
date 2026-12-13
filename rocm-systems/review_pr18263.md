This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-systems#18263](https://github.com/ROCm/rocm-systems/pull/18263)

Reviewed head `65a6178344d7f395402a1205c986ca301b85e8b8` against base `5c7464188b1677b234560d168d3d008140967c71`. This review emphasized executable counter and register-dependency checks and considered the existing review comments. The suggestion branch adds one commit to the reviewed head for the async-to-async LDS finding. [Suggestion branch](https://github.com/newling/rocm-systems/tree/review/pr18263-suggestions) · [Fix commit](https://github.com/newling/rocm-systems/commit/4df02adae5e7271027a7b267aa645cf7f0edd0ee)

## Tests

The submitted Release build passed 1,051 checker unit tests, 380 focused simulator tests, 49 CLI smoke tests, two C header tests, and the load/unload test. The suggestion build passed 1,052 checker unit tests and the same CLI, C header, and load/unload checks. I ran the binaries directly after CTest timed out during test discovery.

On a gfx1201 R9700, I read a previously issued load after `s_wait_loadcnt 1` with `global_inv` as the younger request. All 1,048,576 lanes across four launches read the expected value with active EXEC, and all 1,048,576 did so with EXEC cleared during the invalidate. Removing the invalidate or raising the threshold to 2 made every tested lane read the sentinel. The full-wait control passed. The base and PR CLIs each reported exactly the three unsafe variants from the same compiled probe.

LLVM-assembled ELF probes on gfx1250 and gfx1251 confirmed that separate waits can cover the two FLAT routes and that leaving DScnt unchecked retains the XCNT diagnostic. A disjoint async store followed by a DS store became quiet on the PR, and the overlapping and explicitly waited controls gave the expected results. Linked gfx1100 and gfx1151 image-sample probes qualified the partial wait through real `MEM_ORDERED` descriptors and preserved the warning when a later global load overwrote the same VGPR. Native testing was on gfx1201. The other targets used static analysis and focused simulator tests.

The base and head emitted identical diagnostics on seven small regressions from the earlier `rj_waitcheck` investigation, including the positive SGPR double-load control and both safe and unsafe branch cases. I also compared four complete ROCm 7.1 hipBLASLt and rocBLAS code objects and three individually selected hipBLASLt kernels. The full images for those three kernels hit the 150-second cap on both revisions. The selected gfx942 grouped FP16 kernel retained all 34 LDS-to-MFMA reports, and the sampled gfx950 and gfx1201 kernels retained their exact sets of diagnostic sites.

## Summary

The split between counter completion and register writeback matters on GFX11. The descriptor can justify a partial `vmcnt` wait for a sampled value while overlapping writes still require ordering. Tracking completion separately for the VMEM and LDS sides of a CDNA5 FLAT request also lets two partial waits prove that the address can be overwritten.

## Actionable items

### Check overlaps between asynchronous LDS transfers

An async load into LDS bytes `[0, 4)` followed by an async store reading the same bytes exits clean on the base and the submitted head. The two instructions use separate global buffers and the store can read the old LDS value. CDNA5 §10.8 permits async loads and stores to access LDS out of order, including two async loads writing LDS. The byte-range check currently reaches ordinary DS consumers, and the second async instruction exits the consumer check before any comparison. [Consumer check](https://github.com/ROCm/rocm-systems/blob/65a6178344d7f395402a1205c986ca301b85e8b8/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/code/analysis/waitcheck.cpp#L4372) · [CDNA5 ISA §10.8, p. 135](https://www.amd.com/content/dam/amd/en/documents/instinct-tech-docs/instruction-set-architectures/amd-instinct-cdna5-instruction-set-architecture.pdf#page=144)

The fix reuses the constant byte-range proof for pairs where at least one transfer writes LDS. It reports `missing s_wait_asynccnt 0 before memory operation` for the example on gfx1250 and gfx1251. The disjoint and explicitly waited controls remain quiet. The unit test also exercises partial overlap, two async reads of LDS, and both directions of read/write dependencies. [Commit `4df02adae5e`](https://github.com/newling/rocm-systems/commit/4df02adae5e7271027a7b267aa645cf7f0edd0ee)

## Suggestions

None.

## Scope decisions

The suggestion requires a proven overlap within the fixed LDS segment of every descriptor for the entry. Launch-dependent LDS sizes and unknown addresses need additional analysis to justify new reports for pairs of async transfers.

## Reproducer

Save the following as `async_overlap.s`. Its kernel arguments are the source and destination global pointers. Lane 0 writes and then reads the same four bytes of LDS.

```asm
.text
.p2align 8
.globl async_overlap
.type async_overlap,@function
async_overlap:
    s_load_b128 s[8:11], s[0:1], 0
    s_wait_kmcnt 0
    s_mov_b32 exec_lo, 1
    v_mov_b32_e32 v8, s8
    v_mov_b32_e32 v9, s9
    v_mov_b32_e32 v10, s10
    v_mov_b32_e32 v11, s11
    v_mov_b32_e32 v3, 0
    v_mov_b32_e32 v4, 0
    global_load_async_to_lds_b32 v3, v[8:9], off
    global_store_async_from_lds_b32 v[10:11], v4, off
    s_wait_asynccnt 0
    s_endpgm
.size async_overlap, .-async_overlap
.rodata
.p2align 6
.amdhsa_kernel async_overlap
    .amdhsa_group_segment_fixed_size 1024
    .amdhsa_user_sgpr_kernarg_segment_ptr 1
    .amdhsa_kernarg_size 16
    .amdhsa_next_free_vgpr 32
    .amdhsa_next_free_sgpr 32
    .amdhsa_wavefront_size32 1
.end_amdhsa_kernel
```

```sh
llvm-mc -triple=amdgcn-amd-amdhsa -mcpu=gfx1250 -filetype=obj async_overlap.s -o async_overlap.o
ld.lld -shared async_overlap.o -o async_overlap.hsaco
rj_waitcheck --target gfx1250 async_overlap.hsaco
```

Change the constant written to `v4` to 8 for the disjoint control, or place `s_wait_asynccnt 0` between the two transfers for the waited control.
