This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-systems#18289](https://github.com/ROCm/rocm-systems/pull/18289)

Reviewed head `ecb0b6ed7dec0e8cc6c58628ab157ce9dc0b9a8f` against stack base `b3cd04d1e60a36d93131841cfcef999b99fb91b2` for correctness and experimental coverage. Existing review comments informed the choice of cases. The PR advanced to `51bcaa329a84c9c3951d8bbf84fb13cb38f1d4d7` before publication. The suggestion branch and validation use the reviewed head. [Suggestion branch](https://github.com/newling/rocm-systems/tree/review/pr18289-toga-3-shark52-suggestions) · [Diff from the reviewed head](https://github.com/newling/rocm-systems/compare/ecb0b6ed7dec0e8cc6c58628ab157ce9dc0b9a8f...38c725f02daa5fede2270c739cf836a9fa995245)

## Tests

Release passed 1,029 focused cases at the submitted head and 1,110 on the suggestion branch, plus both C-header smoke checks on each. I ran the binaries directly after CTest timed out discovering `rocjitsu_tests`. The new regression fails at the submitted head and passes with the suggestion. The suggestion also passed the stream symbol-boundary check and changed-file hooks.

Linked ELF probes checked both gfx1250 and gfx1251 mask tests and gfx1100 TRANS gaps. The tensor warnings survived a mask clobber, the wrong saved EXEC, and `tensorcnt(1)`. A five-instruction TRANS gap or a final EXEC expansion kept the gfx1100 warning. A six-instruction gap with the last two moves under the consumer's unchanged mask became quiet. These were static checks, including the internal RDNA1 tests.

On the ROCm 7.1 hipBLASLt `extop_gfx1100.co` image, the PR removed 10 of 147 warnings across five Softmax kernels. The removed warnings start at `v_rcp_f32 v2, v2` and point to the address calculation after the VALU gap. The warning at the immediately dependent `v_mul_f32 v1, v1, v2` remains for each kernel. In `Softmax_DT_S_MT_8_32`, replacing the `v_and_b32 v4, 31, v0` at file offset `0x3d78` with `s_nop 0` removes one of the six VALU issues. The warning at `v_add_nc_u32` then returns on the submitted head.

Seven reproducers from the waitcheck notes, the gfx942 FP16 StreamK image, and sampled gfx1100/gfx1151 GEMM images gave identical diagnostic sets at base and head. The StreamK image retained 87 SGPR definition warnings, and a selected gfx942 grouped GEMM retained 34 DS-result use warnings. Full scans of the grouped gfx942 and BF16 gfx950 images hit the 45-second cap on both revisions. Selected kernels in those images completed and matched.

The design follow-up passed the same 1,110 focused Release cases. Missing-wait and counter-parity reports matched the precision-fix commit on 40 code objects or selected kernels, including the linked probes and the shipped gfx1100 Softmax kernels.

## Summary

The PR lets `rj_waitcheck` suppress missing-wait warnings when a mask test guarantees a tensor drain, when intervening VALU instructions on gfx1100 guarantee a TRANS result has retired, or when a full store wait releases the EXEC dependency of a proven private FLAT store on RDNA1. The PR also makes the GFX11 FLAT proof respect the configured trap policy.

## Actionable items

### Recognize SCC tests whose AND result goes to `null`

The new tensor proof accepts `s_and_b32 s30, s20, exec_lo` and follows the SCC branch that guards the issue or wait. It skips the same test with `null` as the destination. `s_and_b32` sets SCC from the AND even when the destination discards the result. [Reviewed proof](https://github.com/ROCm/rocm-systems/blob/ecb0b6ed7dec0e8cc6c58628ab157ce9dc0b9a8f/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/code/analysis/waitcheck/path_replay.cpp#L1295) · [CDNA5 ISA, §3.4.5](https://www.amd.com/content/dam/amd/en/documents/instinct-tech-docs/instruction-set-architectures/amd-instinct-cdna5-instruction-set-architecture.pdf)

In the linked probe below, reaching `tensor_load_to_lds` proves that `s20 & EXEC` was nonzero. Restoring the saved EXEC with `s_or_b32` restores every original lane, so the second test also has to be nonzero and the wave must pass through `s_wait_tensorcnt 0`. The base and reviewed head both report a missing wait at `ds_load_b32` on gfx1250 and gfx1251. The reviewed head stays quiet if both ANDs write `s30` and both branches use SCC. The suggested fix recognizes `null` in either test and keeps the warning if `s20` changes between tests. With `EXEC = 3`, `s20 = 1`, and `s21 = 2`, changing `s20` to zero before the second test takes the wait-skipping edge with lanes still active at the read. [Precision fix](https://github.com/newling/rocm-systems/commit/5f5bf394169401878809677118d67b911996b209)

## Suggestions

### Separate the saved-mask rules from the tensor search

`prove_tensor_drain()` uses the same loop to interpret saved EXEC, test SCC or VCC edges, and update the tensor operation's pending bit. The suggested refactor extracts the mask updates and edge feasibility rules. The tensor search still chooses which guard to retain around issue and drain. Both the general replay and the tensor proof use common logic to identify the other operand of `s_and_b32` with `exec_lo` and to track deferred scalar results. [Reviewed tensor search](https://github.com/ROCm/rocm-systems/blob/ecb0b6ed7dec0e8cc6c58628ab157ce9dc0b9a8f/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/code/analysis/waitcheck/path_replay.cpp#L1189) · [Design follow-up](https://github.com/newling/rocm-systems/commit/38c725f02daa5fede2270c739cf836a9fa995245)

## Scope decisions

The gfx1100 TRANS proof carries guaranteed VALU issues across blocks and keeps the VALU issues inferred from the consumer's mask within a single block. In the probe with four moves before `s_mov_b32 exec_lo, s7` and two moves after it, inserting the following scalar diamond before the result read changes a true negative into a false positive. Both arms preserve EXEC, so an active read still implies that all six moves issued. The submitted proof resets the conditional count at the block boundary. Carrying that count across blocks would add a dimension to its search state and deserves separate validation. [Reviewed search](https://github.com/ROCm/rocm-systems/blob/ecb0b6ed7dec0e8cc6c58628ab157ce9dc0b9a8f/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/code/analysis/waitcheck.cpp#L5972)

```asm
    s_cmp_eq_u32 s8, 0
    s_cbranch_scc1 .Lread
    s_nop 0
.Lread:
    v_add_f32_e32 v3, 0.5, v4
```

## Tensor reproducer

Save the following as `tensor-mask.s`. It is a static code-object fixture with symbolic incoming mask and descriptor registers.

```asm
.text
.p2align 8
.globl tensor_mask
.type tensor_mask,@function
tensor_mask:
    s_and_b32 null, s20, exec_lo
    s_cbranch_scc0 .Lend
    tensor_load_to_lds s[0:3], s[12:19]
    s_and_saveexec_b32 s24, s21
    s_or_b32 exec_lo, exec_lo, s24
    s_and_b32 null, exec_lo, s20
    s_cbranch_scc0 .Lread
    s_wait_tensorcnt 0
.Lread:
    v_mov_b32_e32 v12, 0
    ds_load_b32 v4, v12
    s_wait_dscnt 0
.Lend:
    s_endpgm
.size tensor_mask, .-tensor_mask
.rodata
.p2align 6
.amdhsa_kernel tensor_mask
    .amdhsa_group_segment_fixed_size 1024
    .amdhsa_next_free_vgpr 32
    .amdhsa_next_free_sgpr 32
    .amdhsa_wavefront_size32 1
.end_amdhsa_kernel
```

```bash
target=gfx1250  # also gfx1251
llvm-mc -triple=amdgcn-amd-amdhsa -mcpu="$target" -filetype=obj tensor-mask.s -o tensor-mask.o
ld.lld -shared tensor-mask.o -o tensor-mask.hsaco
rj_waitcheck --target "$target" tensor-mask.hsaco
```

Add `s_mov_b32 s20, 0` immediately before the second AND to reproduce the reachable missing wait. To test the submitted precision improvement, use `s30` as the destination of both ANDs and keep both SCC branches.
