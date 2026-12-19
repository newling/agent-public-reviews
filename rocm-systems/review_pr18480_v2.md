This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-systems#18480](https://github.com/ROCm/rocm-systems/pull/18480)

Follow-up review of the gfx1250 race plugin: flush recognition, wave ordering, reporting and tracking cost. [Diff](https://github.com/ROCm/rocm-systems/compare/bc3c6a75a341c1d9b84fa9f7beac14b09441be82...1dae0cb721c8cf554226ed126abca1381f9ba810) from `develop` at `bc3c6a75a34` to `1dae0cb721c`. [Suggestion branch](https://github.com/newling/rocm-systems/tree/review/pr18480-v2-suggestions) · [Four commits relative to the reviewed head](https://github.com/newling/rocm-systems/compare/1dae0cb721c8cf554226ed126abca1381f9ba810...c42644e1cf19555bf990af99543c7bb5e0119ef9).

## Tests

Release build: 829/829 passed on the submitted head (`LdsFlush*:*Race*:*TensorDma*`); 858/858 on the suggestion branch at [`c42644e1cf1`](https://github.com/newling/rocm-systems/commit/c42644e1cf19555bf990af99543c7bb5e0119ef9) with four more tests and `IntervalSet.*` included. These are emulator checks, not hardware validation.

## Summary

A wait can complete the DS store without completing the OR. The [ordering check](https://github.com/ROCm/rocm-systems/blob/1dae0cb721c8cf554226ed126abca1381f9ba810/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/plugins/race_detector/core/race_detector.cpp#L395-L403) gets this distinction right: it asks about the OR's own event, not whether the program contains a particular wait instruction. The [barrier tests](https://github.com/ROCm/rocm-systems/blob/1dae0cb721c8cf554226ed126abca1381f9ba810/emulation/rocjitsu/tests/execution_plugin_race_test.cpp#L15050-L15093) also check both sides of the ordering requirement: the write must precede the OR, and the OR must precede the transfer.

## Actionable items

None found within the documented scope.

## Suggestions

### Test the same partial wait with two instruction orders

The [fixture](https://github.com/ROCm/rocm-systems/blob/1dae0cb721c8cf554226ed126abca1381f9ba810/emulation/rocjitsu/tests/execution_plugin_race_test.cpp#L14721-L14737) supplies the OR's mnemonic, operands and counter by hand. [`4ae7a58425e`](https://github.com/newling/rocm-systems/commit/4ae7a58425e2bc1094a2b563d6007d55b38edf8b) routes a decoded gfx1250 OR through the emulator and adds this pair. A and B are disjoint LDS dwords. The OR uses lanes 0–5, all ORing zero into a third dword.

```asm
; MISSING_FLUSH           ; No report
ds_store_b32 A            ds_store_b32 A
ds_store_b32 B            ds_or_b32
ds_or_b32                 ds_store_b32 B
s_wait_dscnt 1            s_wait_dscnt 1
tensor_store_from_lds A   tensor_store_from_lds A
```

Both tensor stores read A from LDS and write it to global memory. Neither races with the store to A. Only the left-hand sequence can still have the OR pending.

### Check both orders of a racing overwrite

The [existing test](https://github.com/ROCm/rocm-systems/blob/1dae0cb721c8cf554226ed126abca1381f9ba810/emulation/rocjitsu/tests/execution_plugin_race_test.cpp#L15095-L15105) issues the overwrite first, despite its name. After a barrier, let wave 1 overwrite its earlier DS store to A while wave 0 issues a tensor store from A. I observed `RACE` in both orders. If the tensor store issues first, it also reports `MISSING_FLUSH` for the original write. Otherwise the overwrite has already replaced that write. [`6063abce23e`](https://github.com/newling/rocm-systems/commit/6063abce23e48b57b3503bbf6462d24e8864c70a) tests both orders and documents why the extra diagnostic can differ.

### Use the interval endpoint already found

[The overlap search](https://github.com/ROCm/rocm-systems/blob/1dae0cb721c8cf554226ed126abca1381f9ba810/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/plugins/race_detector/core/lds_flush.h#L405-L416) finds the first shared byte, then calls `contains` for each following byte, even [before checking whether a flush covers the write](https://github.com/ROCm/rocm-systems/blob/1dae0cb721c8cf554226ed126abca1381f9ba810/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/plugins/race_detector/core/lds_flush.h#L190-L206). For a 128-byte exact overlap that is 127 extra lookups. [`f62a9f1fd12`](https://github.com/newling/rocm-systems/commit/f62a9f1fd123b2307ef52b083bcde35661774d15) returns both endpoints from the same binary search and tests clipping on either side of a gap. I did not measure an end-to-end speedup.

### Document both switches at initialization

[The declaration](https://github.com/ROCm/rocm-systems/blob/1dae0cb721c8cf554226ed126abca1381f9ba810/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/plugins/race_detector/plugin.h#L165-L169) lists only `lds_waw` alongside `trace_context`. [`c42644e1cf1`](https://github.com/newling/rocm-systems/commit/c42644e1cf19555bf990af99543c7bb5e0119ef9) spells out the distinction: `lds_flush` checks stores from LDS to global memory; checking loads from global memory into LDS requires both switches. It also adds direct includes for the types the new code uses.

## Scope decisions

I would keep the [documented limits](https://github.com/ROCm/rocm-systems/blob/1dae0cb721c8cf554226ed126abca1381f9ba810/emulation/rocjitsu/docs/race-detector.md#L299-L316). Two three-lane ORs do not match the single six-lane OR, and a tensor load into LDS is not tracked as an earlier writer. For example, the plugin does not check for a missing flush between `tensor_load_to_lds A` and `tensor_store_from_lds A`, even with both options enabled. I would treat extending coverage as separate work.

## Commentary

The [flush history](https://github.com/ROCm/rocm-systems/blob/1dae0cb721c8cf554226ed126abca1381f9ba810/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/plugins/race_detector/core/lds_flush.h#L100-L125) no longer grows with every iteration of a loop that writes A once and repeatedly flushes and stores A to global memory. For that write, the first qualifying OR from a given wave is enough. Later ORs from that wave add no coverage, and the tracker reuses their slots.
