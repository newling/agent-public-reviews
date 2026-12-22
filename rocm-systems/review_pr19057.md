> This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-systems#19057](https://github.com/ROCm/rocm-systems/pull/19057) together with [#19058](https://github.com/ROCm/rocm-systems/pull/19058), [#19060](https://github.com/ROCm/rocm-systems/pull/19060), [#19061](https://github.com/ROCm/rocm-systems/pull/19061), [#19063](https://github.com/ROCm/rocm-systems/pull/19063) and [#19065](https://github.com/ROCm/rocm-systems/pull/19065).

**If we accidentally undid #19061 six months from now, would we notice?** It cuts the reported time for a whole GPT-OSS request by 16.68%, but moves the 66-case GCC geometric mean by just 0.66%. The [two GPT-OSS cases in the corpus](https://github.com/ROCm/rocjitsu-test-corpus/blob/970fb7cb6d94f818a6dd65f9a928eeee26edce7a/benchmarks/suites/performance-v2.toml#L6-L25) each run one attention kernel. What’s interesting about decoding a token is that by the time we come back to that kernel, we’ve run a whole lot of *other* kernels. That’s exactly when I’d like to know what’s still in the instruction cache.

Getting rocjitsu to serve a complete GPT-OSS 20B request is itself something I’d like us to keep. **Could we put that request in the corpus first, even if it’s opt-in?** The weights could stay outside the repo. With the model and server versions pinned, the same 71 input tokens and the 55 expected output tokens, we’d have a way to go back and ask what any future change did to inference.

How long do we actually wait for the first token, and for the whole answer, on develop and with all six changes? Seconds for a few warm runs and peak host memory would help decide how often we could afford to run it. Memory is particularly interesting because #19061 lets each worker keep [up to 32 kernel caches](https://github.com/ROCm/rocm-systems/blob/3b35dde343b8b1b07801f8c9a86dcd32fa523511/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/decoded_instruction_cache.h#L226) where it used to keep one.

If the full model is too expensive for CI, I’d try replaying a short sequence of *different* kernels from one decode step in a loop. A useful test of that smaller benchmark: does it pick up the win from #19061?

## How much of the speedup could we keep with less code?

I’d start with the proposed trio of #19063, #19057 and #19061. Batching transfers and keeping instructions warm give the two biggest wins on the full request. Reusing handlers across waves helps the most across the wider suite.

I’m curious what #19058, #19060 and #19065 each buy us **on top of those three**. Each reports a roughly 3–4% slowdown on a gfx1100 case under GCC in isolation. It’s encouraging that the combinations beat develop, but the first three changes could be doing all the work there. How do those cases and the full request compare with the trio alone?

The two places I’d most like to see that tradeoff teased apart are #19063 and #19065. How far does batching transfers get us before we need the [reader/writer protocol for strided reads](https://github.com/ROCm/rocm-systems/blob/2043850b685173abf09a04ad41191e2449035e22/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/legacy_address_space.h#L2035)? Once we have worker affinity and batched locking, how much more do we get from [moving a partially completed quantum between workers](https://github.com/ROCm/rocm-systems/blob/5e3112b08962054e80a42f17dca3ec9d15c9599e/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/compute_unit.h#L764)? Those are the bits I’d expect to spend the most time reasoning about when we next change the memory system or scheduler.

<details>
<summary>What each change buys on its own</summary>

| PR | Head | Change | First token | Full request | 66 cases | Net source lines |
|---|---|---|---:|---:|---:|---:|
| [#19063](https://github.com/ROCm/rocm-systems/pull/19063) | [`2043850b6851`](https://github.com/ROCm/rocm-systems/commit/2043850b685173abf09a04ad41191e2449035e22) | Batch tensor and LDS transfers | 18.65% | 17.73% | 2.70% | +631 |
| [#19057](https://github.com/ROCm/rocm-systems/pull/19057) | [`c6a1ab8daef1`](https://github.com/ROCm/rocm-systems/commit/c6a1ab8daef15aaab17bb701289dd612fc16bb91) | Reuse the handler across adjacent waves | 4.68% | 9.42% | 4.35% | +445 |
| [#19061](https://github.com/ROCm/rocm-systems/pull/19061) | [`3b35dde343b8`](https://github.com/ROCm/rocm-systems/commit/3b35dde343b8b1b07801f8c9a86dcd32fa523511) | Keep instruction caches warm across launches | 9.78% | 16.68% | 0.66% | +132 |
| [#19058](https://github.com/ROCm/rocm-systems/pull/19058) | [`17962db4371e`](https://github.com/ROCm/rocm-systems/commit/17962db4371e805d4396e53d44b7b168a6adf2f4) | Borrow register tuples and vectorize single-column products | 4.55% | 3.05% | 1.69% | +303 |
| [#19060](https://github.com/ROCm/rocm-systems/pull/19060) | [`badef789c083`](https://github.com/ROCm/rocm-systems/commit/badef789c08384d6258a47d1e193e2f536c2bc35) | Rule out register dependencies earlier | 3.96% | 4.28% | 2.22% | +336 |
| [#19065](https://github.com/ROCm/rocm-systems/pull/19065) | [`5e3112b08962`](https://github.com/ROCm/rocm-systems/commit/5e3112b08962054e80a42f17dca3ec9d15c9599e) | Keep CUs on stable workers and share work | 6.83% | 8.65% | 1.55% | +461 |

The percentages are reported reductions in elapsed time, each measured separately against [develop before the rebase](https://github.com/ROCm/rocm-systems/commit/914883fccd9e673a7a0e4a69bcc52994bb082995). They don’t add up to a combined result. The request ran on emulated gfx1250 with GCC 13 and 48 workers on reserved cores at 2.50 GHz. The 66-case column is the geometric mean reduction for the local GCC suite. Source counts exclude tests, generated output and documentation.

</details>

<details>
<summary>Two interactions I’d check with the changes together</summary>

- Do the wait checker and the instruction agree on which lanes they read? #19060’s [scale-lane test](https://github.com/ROCm/rocm-systems/blob/badef789c08384d6258a47d1e193e2f536c2bc35/emulation/rocjitsu/tests/memory_wait_scoreboard_test.cpp#L4315) uses Scale16, which bypasses #19058’s [register borrowing](https://github.com/ROCm/rocm-systems/blob/17962db4371e805d4396e53d44b7b168a6adf2f4/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/isa/arch/amdgpu/generated/cdna5/vop3p_exec.cpp#L3239). I’d try an ordinary packed B scale with distinct values in lanes 15 and 16 and switch the selected half. Only a pending write to the selected lane of that pair should trigger a hazard. After the wait, the borrowed and ordinary reads should give the same result.
- Would we still diagnose the same bug even if the model produced the right tokens? #19057 [disables adjacent-wave reuse with plugins](https://github.com/ROCm/rocm-systems/blob/c6a1ab8daef15aaab17bb701289dd612fc16bb91/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/compute_unit.cpp#L4144), and #19063 [changes how observers see tensor accesses](https://github.com/ROCm/rocm-systems/blob/2043850b685173abf09a04ad41191e2449035e22/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/isa/arch/amdgpu/shared/tensor_dma.h#L939). For one multi-wave tensor DMA example, I’d compare what the plugins see on develop and on the combined build: which addresses were touched, which races were reported and which waits were missing.

</details>

<details>
<summary>Review scope and tests</summary>

This was a focused, independent review of performance and maintenance cost. All six changes start from [the same base](https://github.com/ROCm/rocm-systems/commit/8b20ccf59e3831de957132f537c2eea0178a09e9). The local `review/prNNNN-suggestions` branches point to the heads in the table, with no suggestion commits.

Local checks on the submitted heads covered gfx1250 WMMA (#19058), the generator (#19060) and array writeback (#19063): 1,997 passed and two skipped. The rocjitsu corpus jobs passed on all six heads in Release, ASan/UBSan, TSan and GCC UBSan. The six diffs applied together without conflicts in a temporary Git index. I didn’t build the combined tree, reproduce the timings or do a full correctness review.

</details>
