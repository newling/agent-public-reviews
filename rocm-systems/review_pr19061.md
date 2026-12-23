> This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-systems#19061](https://github.com/ROCm/rocm-systems/pull/19061) at [`3b35dde343b8`](https://github.com/ROCm/rocm-systems/commit/3b35dde343b8b1b07801f8c9a86dcd32fa523511), based on [`8b20ccf59e38`](https://github.com/ROCm/rocm-systems/commit/8b20ccf59e3831de957132f537c2eea0178a09e9).

## Summary

How small a benchmark would actually catch this win? It turns out four tiny kernels are enough, but the order in which the worker sees them matters.

I cycled through four different `s_mov_b32` literals, putting their entry PCs 8 KiB apart so they compete for the same decode slot. With two consecutive quanta per kernel on one worker, the parent had to decode **8 out of 8** instructions again on the third lap. This PR decoded **0 out of 8**. With just one quantum per kernel both versions decoded **3 out of 4**. The worker [waits for a second consecutive visit](https://github.com/ROCm/rocm-systems/blob/3b35dde343b8b1b07801f8c9a86dcd32fa523511/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/decoded_instruction_cache.h#L258) before giving a new kernel its own window. A small corpus case could easily miss the win by making the kernels too short.

What makes me comfortable with the reuse is that the worker can guess wrong about which kernel is running without executing the wrong instruction. The entry PC helps pick a window. The [actual lookup](https://github.com/ROCm/rocm-systems/blob/3b35dde343b8b1b07801f8c9a86dcd32fa523511/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/decoded_instruction_cache.h#L108) still checks the wave’s VMID and all five words, including any literal. A [new dispatch](https://github.com/ROCm/rocm-systems/blob/3b35dde343b8b1b07801f8c9a86dcd32fa523511/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/compute_unit.cpp#L1517) drops the CU’s cached bytes, not the worker’s decoded objects. The [wider fetch](https://github.com/ROCm/rocm-systems/blob/3b35dde343b8b1b07801f8c9a86dcd32fa523511/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/instruction_cache.h#L361) falls back to a single line or the ordinary fetch when the grant or backing is too short, and leaves already-resident siblings alone.

## One question

How did you settle on [32 windows](https://github.com/ROCm/rocm-systems/blob/3b35dde343b8b1b07801f8c9a86dcd32fa523511/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/decoded_instruction_cache.h#L226)? I’d be interested in whether 8 or 16 got most of the GPT-OSS win, and what happened to peak host memory.

The reason I ask is that [reassigning a window on the same target](https://github.com/ROCm/rocm-systems/blob/3b35dde343b8b1b07801f8c9a86dcd32fa523511/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/decoded_instruction_cache.h#L265) keeps the old decodes. In a deliberately tiny example, I packed 33 different moves 16 bytes apart so they no longer competed for slots. Cycling through them in order eventually left all 33 in **each** of the 32 worker windows: 1,056 entries for 33 instructions, versus 33 entries on the parent. That’s a tradeoff I’d happily make if the real workload benefits. I wouldn’t infer the memory cost of a model run from this example.

<details>
<summary>What I tried</summary>

I compared the parent and PR cache policies directly with the same CDNA4 decoder and a single CU-local fallback. The trace repeated each kernel’s literal move once or twice before switching to the next kernel. I counted calls into the decoder, not elapsed time. A separate CU run on the PR, using a counting wrapper around the built-in decoder with worker borrowing enabled, reproduced the counts.

At 32 colliding kernels and two quanta each, the third lap was 64/64 fresh decodes on the parent and 0/64 here. At 33 it was 66/66 on both. In the separate 16-byte-spacing example above, the new policy needed 33/66 fresh decodes on lap 32 and none on lap 33. I counted occupied worker entries separately from the CU-local fallback.

The 8 KiB per CU describes only the instruction bytes. On this build each worker window allocates an 8 KiB table on first decode and can grow to 64 KiB, before the decoded objects themselves. Across 48 workers that’s 96 MiB of tables if every window grows.

I also checked a literal split across the end of the byte cache, changing it across grant republication, debugger attach/detach and a launch of another kernel before returning to the same PC. A second check compared 100,000 mixed 4-, 16-, 20- and 64-byte fetches against the backing bytes through aliasing, invalidation and changes of grant generation. Both passed.

All 330 focused Release tests passed locally, including the 85 instruction-cache tests and checks of VM translation, grants and dispatch. Release, ASan/UBSan, GCC UBSan and TSan corpus jobs passed on the submitted head. I didn’t remeasure model performance or peak memory. This was an independent review of fetch coherence and cross-launch reuse. I found no correctness issue requiring a change; the local `review/pr19061-suggestions` branch is at the reviewed head with no suggestion commits.

</details>
