> This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-systems#19061](https://github.com/ROCm/rocm-systems/pull/19061) at [`3b35dde343b8`](https://github.com/ROCm/rocm-systems/commit/3b35dde343b8b1b07801f8c9a86dcd32fa523511), based on [`8b20ccf59e38`](https://github.com/ROCm/rocm-systems/commit/8b20ccf59e3831de957132f537c2eea0178a09e9).

## Summary

How small a benchmark would catch a regression in cross-launch reuse? Four tiny kernels are enough, but the order in which the worker sees them matters.

I cycled through four different `s_mov_b32` literals, putting their entry PCs 8 KiB apart so they compete for the same decode slot. With two consecutive quanta per kernel on one worker, the parent had to decode **8 out of 8** instructions again on the third lap. This PR decoded **0 out of 8**. With just one quantum per kernel both versions decoded **3 out of 4**. The worker [waits for a second consecutive visit](https://github.com/ROCm/rocm-systems/blob/3b35dde343b8b1b07801f8c9a86dcd32fa523511/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/decoded_instruction_cache.h#L258) before giving a new kernel its own window. A small corpus case could easily miss the win by making the kernels too short.

What makes me comfortable with the reuse is that the worker can guess wrong about which kernel is running without executing the wrong instruction. The entry PC helps pick a window. The [actual lookup](https://github.com/ROCm/rocm-systems/blob/3b35dde343b8b1b07801f8c9a86dcd32fa523511/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/decoded_instruction_cache.h#L108) still checks the wave’s VMID and all five words, including any literal. A [new dispatch](https://github.com/ROCm/rocm-systems/blob/3b35dde343b8b1b07801f8c9a86dcd32fa523511/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/compute_unit.cpp#L1517) drops the CU’s cached bytes, not the worker’s decoded objects. The [wider fetch](https://github.com/ROCm/rocm-systems/blob/3b35dde343b8b1b07801f8c9a86dcd32fa523511/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/instruction_cache.h#L361) falls back to a single line or the ordinary fetch when the grant or backing is too short, and leaves already-resident siblings alone.

## What happens when the old cache was already doing well?

I tried the opposite of the four-kernel example: 33 different moves just 16 bytes apart, so each had its own slot in the original cache. Cycling through them eventually left all 33 in **each** of the 32 worker windows. That’s 1,056 entries for 33 instructions, versus 33 on the parent. You wouldn’t spot that difference from the steady-state hit rate: both reached 100%.

That happens because [reassigning a window on the same target](https://github.com/ROCm/rocm-systems/blob/3b35dde343b8b1b07801f8c9a86dcd32fa523511/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/decoded_instruction_cache.h#L265) keeps the old decodes. It’s a contrived example, but it made me curious about the spread behind the 66-case geometric mean. Were there any repeatable slowdowns, or cases that stood out for peak host memory? I’d be especially interested in programs that launch lots of different kernels and rarely come back to them.

At the other extreme, do you have the fraction of GPT-OSS lookups needing a full decode before and after this change, like the 6.73% → 2.06% you reported for Qwen3 in [#18210](https://github.com/ROCm/rocm-systems/pull/18210)? I’d love to know how much of the 16.68% drop in request time survives with [`kMaxResidentKernels`](https://github.com/ROCm/rocm-systems/blob/3b35dde343b8b1b07801f8c9a86dcd32fa523511/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/decoded_instruction_cache.h#L226) set to 1. That would keep the wider instruction fetches in both runs.

I wouldn’t hold up this PR for more measurements or a different cache policy. Here are the experiments I’d come back to if we revisit it.

<details>
<summary>Future experiments: when to grow a window, when to share space, and what to measure</summary>

### What’s worth keeping cheap?

A CU can [borrow a worker’s window for a quantum](https://github.com/ROCm/rocm-systems/blob/3b35dde343b8b1b07801f8c9a86dcd32fa523511/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/compute_unit.h#L680). The ISA family and target determine which decodes are legal. The entry PC and VMID help predict which window is useful. The first kernel gets one immediately. A newcomer normally uses the CU fallback until a second consecutive visit. Once all 32 windows are occupied, the next promotion reassigns the least recently used one.

Within a window, the primary index is `(pc / 4) & (slots - 1)`. A hit [moves the decoded object out of the slot](https://github.com/ROCm/rocm-systems/blob/3b35dde343b8b1b07801f8c9a86dcd32fa523511/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/decoded_instruction_cache.h#L56); an eligible completed instruction goes back at the end of issue. Even a hit writes to the slot, but workers never have to synchronise with one another to do it. I’d protect that fast path. In the small experiment below, a hit and return took about 2.6 ns versus 36 ns for a forced conflict.

### Would a bigger window have prevented this eviction?

The [current growth rule](https://github.com/ROCm/rocm-systems/blob/3b35dde343b8b1b07801f8c9a86dcd32fa523511/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/decoded_instruction_cache.h#L179) counts replacements, not misses. After 2,048 displacements the table grows from 256 to 2,048 slots and starts cold. It doesn’t shrink during normal use. A long-lived window can get there with a very low miss rate, even across several kernels, since same-target reassignment keeps the counter too.

A hit-rate threshold sounds tempting, but consider alternating two distinct instructions in one window:

| Distance between PCs | 256 slots | 2,048 slots |
| --- | --- | --- |
| 1 KiB | Evict each other every time | Both hit after warmup |
| 8 KiB | Evict each other every time | Still evict each other every time |

Same miss rate, opposite answer to “should we grow?” One experiment: on installation, save the three extra index bits the larger table would use, `(pc >> 10) & 7`. On replacement, count only pairs whose bits differ. That leaves primary hits alone. It tells us the pair would separate, not whether either instruction will be used again.

There’s a second use for those bits: together with the old slot number they give the new slot number. Growth could keep warm entries instead of throwing them away. I’d first try this on a trace, then weigh the decodes saved against the extra storage and the cost of moving entries and rebuilding the secondary hints.

### How much isolation is worth paying for?

Four small kernels 8 KiB apart can thrash one large table yet fit in four small ones. Now reverse the problem: a loop of 300 four-byte instructions can grow its table to 2,048 slots while a neighbouring loop of 3,000 instructions keeps missing and can’t borrow any spare space. I’d compare these options at a fixed memory budget per worker:

- **Keep independent windows, with smaller growth steps.** Try 256 → 512 → 1,024 → 2,048, and let a cold window give up space to a larger hot loop. The lookup stays the same. If every resize starts cold, more steps also mean more warmups.
- **Let kernels share a flat table within a worker.** Try `((pc / 4) + kernel_offset) & (total_slots - 1)`, with a stable offset chosen once per quantum. A long loop can use space its neighbours don’t need. Kernels can evict each other again, though: an offset moves the collisions without eliminating them. Keep incompatible decoder targets apart.
- **Try a two- or four-way set-associative table.** Give each instruction a choice of slots. This can help with PCs that still alias in the largest direct-mapped window, at the cost of extra probes and choosing a victim. Measure the common hit path as well as the misses saved.

Sharing *between workers* is a different problem. On this build an 8-byte CDNA4 literal move became a 336-byte [decoded object](https://github.com/ROCm/rocm-systems/blob/3b35dde343b8b1b07801f8c9a86dcd32fa523511/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/isa/arch/amdgpu/generated/cdna4/sop1.cpp#L15), complete with operands and execution function. If duplicates dominate memory, could we keep a compact, immutable description of the instruction and leave mutable state with the issuing wave? That would let workers share the expensive part without fighting over the same `unique_ptr`. We’d still need to validate the target, VMID and freshly fetched words, and keep the description alive until its last user finishes.

### Which experiment would I run first?

I’d capture short per-worker traces and replay them with 1, 8, 16 and 32 windows. Two distributions matter: the hot instruction footprint within each kernel and the number of distinct other kernels a worker sees before coming back to it (reuse distance). Record the CU, kernel, PC, fetched words and eligibility for reuse. Preserve quantum boundaries so the replay can reproduce the promotion rule and CU fallback. The 32/33 example below is a useful sanity check.

Include a long scalar loop such as [MT19937](https://github.com/ROCm/rocm-systems/pull/12632), a [rocPRIM sort](https://github.com/ROCm/rocm-systems/pull/14801), a stream of short one-off launches and repeated inference, at both low and high worker counts. Look at primary hits, secondary hits, full decodes including the CU fallback, and occupied versus allocated slots. Then time the promising policies without instrumentation, reporting elapsed seconds and peak host memory per workload. A policy that saves decodes can still lose if it makes every hit a little slower.

</details>

<details>
<summary>What I tried</summary>

I compared the parent and PR cache policies directly with the same CDNA4 decoder and a single CU-local fallback. The trace repeated each kernel’s literal move once or twice before switching to the next kernel. I counted [calls into the decoder](https://github.com/ROCm/rocm-systems/blob/3b35dde343b8b1b07801f8c9a86dcd32fa523511/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/decoded_instruction_cache.h#L160), not elapsed time. Counting calls to `decode_miss()` would overstate misses because the secondary lookup can still find a hit there. A separate CU run on the PR, using a counting wrapper around the built-in decoder with worker borrowing enabled, reproduced the counts.

At 32 colliding kernels and two quanta each, the third lap was 64/64 fresh decodes on the parent and 0/64 here. At 33 it was 66/66 on both. In the separate 16-byte-spacing example above, the new policy needed 33/66 fresh decodes on lap 32 and none on lap 33. I counted occupied worker entries separately from the CU-local fallback.

The 8 KiB per CU describes only the instruction bytes. On this build each worker window allocates an 8 KiB table on first decode and can grow to 64 KiB, before the decoded objects themselves. Across 48 workers that’s 96 MiB of tables if every window grows, not a measurement of actual usage.

I separately timed four CDNA4 `s_mov_b32 s0, literal` instructions with literals 1000–1003 in one cache. PCs 16 bytes apart give hits; 8 KiB apart force replacements. Each iteration reads the decoded literal and returns or destroys the object. The direct-construction cases already know the opcode. No instruction fetch, window selection or execution is timed.

| Host ns/operation | Run 1 | Run 2 | Run 3 | Run 4 | Run 5 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Hit and return | 2.60 | 2.73 | 2.62 | 2.63 | 2.61 |
| Conflict, full decode and replace | 36.11 | 36.26 | 36.02 | 36.00 | 36.34 |
| Decode and destroy, no cache | 28.21 | 31.50 | 33.74 | 31.70 | 28.56 |
| Construct on heap and destroy | 22.07 | 22.39 | 24.60 | 22.06 | 22.82 |
| Construct on stack and destroy | 16.15 | 16.18 | 16.14 | 16.09 | 16.04 |

Release build, `-O3`, one pinned CPU on a shared Threadripper PRO 9995WX. Each cell averages 1,000,000 operations after 10,000 warmups. Each run starts one row further down and wraps around. These are alternative paths, not additive costs or an estimate of model speedup.

I also checked a literal split across the end of the byte cache, changing it across grant republication, debugger attach/detach and a launch of another kernel before returning to the same PC. A second check compared 100,000 mixed 4-, 16-, 20- and 64-byte fetches against the backing bytes through aliasing, invalidation and changes of grant generation. Both passed.

All 330 focused Release tests passed locally, including the 85 instruction-cache tests and checks of VM translation, grants and dispatch. Release, ASan/UBSan, GCC UBSan and TSan corpus jobs passed on the submitted head. I didn’t remeasure model performance or peak memory.

</details>
