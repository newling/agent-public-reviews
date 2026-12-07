> This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-libraries#16384](https://github.com/ROCm/rocm-libraries/pull/16384)

**Reviewed head:** `a7daec2db5b60ae8a6b679041ac06491725b67b1`, on the [#10534](https://github.com/ROCm/rocm-libraries/pull/10534) branch at `26cd281cff03d9932f54e91d74dbc2ba18ee3bcd`. The diff reviewed is `26cd281..a7daec2`.

**Review scope:** An independent review of all 12 changed files. I also read two consumers of this PR's interface as context: the TheRock job that runs it ([ROCm/TheRock#10154](https://github.com/ROCm/TheRock/pull/10154) at `6977312be6d`) and the follow-on [#16456](https://github.com/ROCm/rocm-libraries/pull/16456) at `16834606baf`. For timing evidence, I used the draft [#14411](https://github.com/ROCm/rocm-libraries/pull/14411), an earlier experiment with the same gfx1250 suite under rocjitsu, and its hosted run at `31c1359b9de`. I did not read the PR's discussion. I did not run the emulator myself.

**Suggestion branch:** Based on `a7daec2db5b`. [review/pr16384-suggestions](https://github.com/newling/rocm-libraries/tree/review/pr16384-suggestions)

| Commit | Item |
| --- | --- |
| [`c9c21635df2`](https://github.com/newling/rocm-libraries/commit/c9c21635df24c409641cc34f2576629161096293) | An explicit worker count drops the memory cap |

## Tests

On the submitted head, all 36 tests in `Tests/unit/test_rocjitsu_emulation.py` pass with pytest 9.1.1 and pytest-xdist 3.8.0. These include the real pytest runs through the launcher with a stand-in `rocjitsu`. I ran them with `--noconftest` because the unit `conftest.py` imports a built `rocisa`, and the test file does not use it. On the suggestion branch, 40 tests pass. The 4 new ones fail against the submitted launcher. The applicable pre-commit hook passes. The submitted head passes CI apart from the codecov project checks, which do not cover these Python files.

I did not run the gfx1250 configs under rocjitsu myself. The per-config times quoted from [#14411](https://github.com/ROCm/rocm-libraries/pull/14411) come from its one hosted run ([job log](https://github.com/ROCm/rocm-libraries/actions/runs/44834949988/job/136671850596)). That run used 96 cores, 16 xdist workers × 6 emulator threads, one engine thread and a 45-minute per-test limit. Its 303 tests finished in 63 minutes: 280 passed, 17 failed as expected, 3 were skipped and 3 timed out. Its rocjitsu was built from rocm-systems develop on 2026-11-21 and launched through `mirage`, so it is not a controlled comparison with this PR's recorded durations. The shard wall times in the Commentary come from simulating pytest-xdist 3.8's `worksteal` scheduler with the PR's recorded durations, not from measured runs (see the Appendix).

## Summary

The PR ships a TensileLite-owned launcher and pytest plugin in the test artifact, so TheRock can run the gfx1250 `Tests/common` configs under rocjitsu on CPU runners. The launcher sizes xdist workers and emulator threads from CPU affinity and cgroup limits. It runs the command as a child subreaper under a suite timeout and decides pass/fail from a progress file that survives an interrupted run. The plugin shards by recorded duration and orders tests so the long configs start early.

Some design choices are worth keeping. The progress file, instead of JUnit, provides counts from a run the suite timeout stopped. The subreaper reaps clients that detached from pytest, and real-process tests cover this after both success and timeout. A run that passes nothing, or does not finish, fails. Every xdist worker computes the same shard from the same inputs. The duration-versus-marker test keeps `rocjitsu_slow` from silently going stale.

The lane only checks numerical results. The launcher copies rocjitsu's stock gfx1250 device configuration, which loads no plugins, so the race detector is off. A race in a gfx1250 kernel would show up only if it produced wrong numbers under the emulator. Race detection for hipBLASLt runs in separate jobs (see Scope decisions).

I first suspected that the long/short pairing would stack the longest configs on worker 0, because `worksteal` initially gives each worker one contiguous block. Simulation disproved this. With the recorded durations and one, two or three shards, the pairing lands within 1 to 6 minutes of the lower bound in five of six shards and 17 minutes above it in the sixth. A plain longest-first order finishes 24 to 46 minutes later than the pairing in every shard (see Commentary). Further sharding and threading tuning can wait until later.

## Actionable items

### An explicit worker count drops the memory cap

[`run_rocjitsu.py` L167-L172](https://github.com/ROCm/rocm-libraries/blob/a7daec2db5b60ae8a6b679041ac06491725b67b1/projects/hipblaslt/tensilelite/tensilelite/Tests/emulation/run_rocjitsu.py#L167-L172)

The description says the worker count is "also capped at one worker per 10 GiB of the container's memory limit". That cap lives in `split_cpus`. When `PYTEST_NUM_WORKERS` is set, `emulation_setup` replaces that result with the requested count, so the memory cap no longer applies. The only planned consumer, TheRock's `tensilelite-rocjitsu` job, always sets `PYTEST_NUM_WORKERS=16`. So in CI the cap never runs. One emulated client peaked at about 9.4 GiB, so on a runner with less than about 150 GiB, 16 workers can trigger the OOM killer instead of running fewer workers.

The same override also handles invalid values poorly:

- `0` raises `ZeroDivisionError`.
- `many` raises a `ValueError` traceback.
- `-2` silently runs with a negative worker count.

TheRock's [`pytest_runner.py`](https://github.com/ROCm/TheRock/blob/6977312be6dd8e39c7fd3c64552d90afeda2aaa0/build_tools/github_actions/test_executable_scripts/pytest_runner.py) ignores all three values, but it never sees them, because the launcher always re-exports its own value.

**Fix ([`c9c21635df2`](https://github.com/newling/rocm-libraries/commit/c9c21635df24c409641cc34f2576629161096293)):** `split_cpus` takes the requested count in place of the default count, and memory still caps the result. The launcher prints a line when it runs fewer workers than requested. A value that is not a positive integer raises a usage error. The new tests cover 16 workers requested on 128 cores with 64 GiB (expecting 6 workers × 21 threads) and the three invalid values.

### The launcher's defaults do not fit the TheRock job this PR documents

[`run_rocjitsu.py` L59-L62](https://github.com/ROCm/rocm-libraries/blob/a7daec2db5b60ae8a6b679041ac06491725b67b1/projects/hipblaslt/tensilelite/tensilelite/Tests/emulation/run_rocjitsu.py#L59-L62), [L134-L143](https://github.com/ROCm/rocm-libraries/blob/a7daec2db5b60ae8a6b679041ac06491725b67b1/projects/hipblaslt/tensilelite/tensilelite/Tests/emulation/run_rocjitsu.py#L134-L143), [`TESTING.md`](https://github.com/ROCm/rocm-libraries/blob/a7daec2db5b60ae8a6b679041ac06491725b67b1/projects/hipblaslt/tensilelite/TESTING.md#L575-L584)

`TESTING.md` and the description name TheRock's `tensilelite-rocjitsu` job as this launcher's caller. The job in [TheRock#10154](https://github.com/ROCm/TheRock/pull/10154) does not match the launcher at this head:

| Setting | This PR | [TheRock#10154](https://github.com/ROCm/TheRock/pull/10154) |
| --- | --- | --- |
| Step and suite timeouts | 140-minute suite timeout, described as fitting "inside a 150-minute job step" | `timeout_minutes: 100` |
| Per-test timeout and `rocjitsu_slow` threshold | 2 hours | "over 45 min" |
| Emulator engine threads | `num_threads` is always `1` | Sets `ROCJITSU_ENGINE_THREADS=8` |
| Expected runtime | About 15 test-hours with 2-hour per-test caps | Expects about 40-minute shards |

The engine-thread setting does nothing at this head. No code in this PR, [#16456](https://github.com/ROCm/rocm-libraries/pull/16456), or rocm-systems develop reads `ROCJITSU_ENGINE_THREADS`. TheRock's comment cites a 22–32% speedup from runs [46727155163](https://github.com/ROCm/rocm-libraries/actions/runs/46727155163) and [46732788402](https://github.com/ROCm/rocm-libraries/actions/runs/46732788402). The faster run came from an end-to-end CI branch whose launcher reads that variable, and that launcher is not in this PR.

The one-engine pin dates from a StreamK flag-store race, and that fix ([#14293](https://github.com/ROCm/rocm-libraries/pull/14293)) is now on develop. Engine threads speed up only time spent emulating kernels. In [#14411](https://github.com/ROCm/rocm-libraries/pull/14411)'s local profiling, the mixed FP8/BF6 StreamK configs (`sk_mxf8b6gemm_tdm_pap`, `sk_mxf6b8gemm_tdm_pap`) spent about 70% of their time computing the CPU reference result, so more engine threads would help them little. The cluster configs spent most of their time running and waiting on kernels, so engine threads could help those.

Running this head under TheRock's job gives this result:

- With the recorded durations and three shards, the simulated busiest shard takes 99 minutes of test time, before artifact fetch and setup.
- GitHub's 100-minute step limit would therefore stop the job before the launcher's 140-minute suite timeout fires.
- In that case, the summary, the incomplete-test list, and the final reaping never run. These are the outputs the launcher exists to produce.
- In a container step, the launcher may receive no signal at all before the container is removed.

[#16456](https://github.com/ROCm/rocm-libraries/pull/16456) changes the limits to 45 and 90 minutes. Even with [#16456](https://github.com/ROCm/rocm-libraries/pull/16456), the engine-thread setting would still be ignored.

Either change keeps each landing consistent:

- **Make this PR self-consistent with the job it documents.** Take the 45/90-minute limits and threshold from [#16456](https://github.com/ROCm/rocm-libraries/pull/16456), and the `ROCJITSU_ENGINE_THREADS` handling from the end-to-end branch, or remove that setting from [TheRock#10154](https://github.com/ROCm/TheRock/pull/10154).
- **Keep this PR as the 2-hour baseline.** Then state in `TESTING.md` and the description that TheRock's job requires [#16456](https://github.com/ROCm/rocm-libraries/pull/16456) and the engine-thread change, and ensure TheRock's pin does not include [#10154](https://github.com/ROCm/TheRock/pull/10154) until those land.

I did not implement either option. Both overlap the author's follow-on work and depend on landing order.

## Suggestions

### Re-record the durations, and generate them from the lane's own results

[`rocjitsu_tensilelite_durations.json`](https://github.com/ROCm/rocm-libraries/blob/a7daec2db5b60ae8a6b679041ac06491725b67b1/projects/hipblaslt/tensilelite/tensilelite/Tests/emulation/rocjitsu_tensilelite_durations.json), [`test_rocjitsu_emulation.py` L390-L402](https://github.com/ROCm/rocm-libraries/blob/a7daec2db5b60ae8a6b679041ac06491725b67b1/projects/hipblaslt/tensilelite/tensilelite/Tests/unit/test_rocjitsu_emulation.py#L390-L402)

The recorded durations decide sharding, ordering and which configs carry `rocjitsu_slow`, and they appear to be about twice as slow as current runs. I compared 86 configs that completed in both this file and [#14411](https://github.com/ROCm/rocm-libraries/pull/14411)'s hosted run, with the same 96-core layout of 16 × 6 threads, recorded times of at least 60 s, and no 10,800 s cutoffs. The hosted run took a median 0.44× of the recorded time: 6.3 hours against 13.8 hours in total. Two marked configs completed unsplit within the per-test limits:

| Config | Recorded | Hosted ([#14411](https://github.com/ROCm/rocm-libraries/pull/14411)) | Marked in |
| --- | ---: | ---: | --- |
| `gemm/gfx12/subtile_bf16_gfx1250_bench.yaml` | 10,800 s (cutoff) | 32m36s | This PR |
| `streamk/gfx1250/core/sk_sgemm_quick.yaml` | 42 min | 32m08s | [#16456](https://github.com/ROCm/rocm-libraries/pull/16456) |

The rocjitsu revision and launch path differ, and this is one run, so it does not establish the correct values. It does show that the file needs re-measuring before the marker decisions are trusted. The marker test cannot catch this, because it checks the marker only against the same file. Four of the five marked entries are also exactly 10,800 s, an earlier 3-hour timeout, so they are lower bounds rather than measured durations.

The plugin's `progress.json` already records each test's phase times. A short script that turns a CI run's progress file into the durations file would make each refresh a single step and keep the file tied to the configuration the lane actually runs.

The file also has an entry for `sparse/gfx1250/spmm_tdm_f16_transposes.yaml`, a config that no longer exists ([#16456](https://github.com/ROCm/rocm-libraries/pull/16456) removes it). A stale entry never matches a collected test, so it does no harm, but nothing detects it, and an entry for a renamed config silently becomes "unrecorded". The existing duration test could check that every key names a config under `Tests/common`. It could also replace `len(slow) == 5` with a non-empty check, because the two assertions that follow already tie the marker to the recorded durations, and the fixed count forces an edit whenever a config gains or loses the marker.

### Drop or explain `parallel_workers: 16` in `rocjitsu-quick`

[`test_categories.yaml` L208](https://github.com/ROCm/rocm-libraries/blob/a7daec2db5b60ae8a6b679041ac06491725b67b1/projects/hipblaslt/tensilelite/test_categories.yaml#L208)

The category only works through the launcher, because `-p rocjitsu_pytest` is importable only from the `PYTHONPATH` the launcher sets. The launcher always exports `PYTEST_NUM_WORKERS`, and `pytest_runner.py` gives that variable precedence over the YAML value. So the `16` never takes effect. Removing it, or adding a short note that the launcher sets the worker count, avoids implying a second source of truth.

## Scope decisions

### Split slow YAML files instead of excluding them (follow-up)

`rocjitsu_slow` applies to a whole YAML file, because the harness runs each file (or each world size) as one `test_config` test. Marking a file therefore removes every shape and variant in it from the per-PR lane, including the parts that run quickly. Keeping the whole-file marker in this PR is reasonable. Splitting is the better long-term approach, and most of it has already been done.

[#14411](https://github.com/ROCm/rocm-libraries/pull/14411) splits five long files into complete benchmark groups or variants. Each part keeps all shapes, validation settings and repetitions. Its local checks found matching derived solutions and emitted assembly after label renaming, matching client settings, and a collection that still maps back to the original configs. The `cluster_entry_handoff` codegen regression was updated to load all twelve parts. Hosted results:

| Original file | Parts | Hosted time per part | Result |
| --- | ---: | --- | --- |
| `gemm/gfx1250/cluster_entry_handoff.yaml` | 12 | 5m21s to 5m53s each | Would no longer need the marker (recorded 3.35 h unsplit) |
| `streamk/gfx1250/core/bf16_vector_epilogue_persistent.yaml` | 2 | 32m23s, 7m18s | Would not need the marker [#16456](https://github.com/ROCm/rocm-libraries/pull/16456) adds |
| `gemm/gfx12/bf16_CLS_gfx1250.yaml` | 2 | 30m59s; part 2 timed out at 45 min | Part 1 could run; part 2 stays slow |
| `gemm/gfx12/decouple_pgr_tdm_fuse_gfx1250.yaml` | 2 | Part 1 timed out at 45 min; part 2 took 4 s | The cut is lopsided and needs a different split |
| `gemm/gfx12/f64_gfx1250.yaml` | 4 | About 25 s each | Not marked |

`gsu_gfx1250.yaml` was not split and still times out at 45 minutes. With these splits and re-measured durations, [#16456](https://github.com/ROCm/rocm-libraries/pull/16456)'s list of seven marked files would likely shrink to three tests. That would bring `cluster_entry_handoff`, the persistent BF16 epilogue and probably `subtile_bf16_gfx1250_bench` back into per-PR coverage. This can be a follow-up PR that reuses the [#14411](https://github.com/ROCm/rocm-libraries/pull/14411) splits.

### Keep race detection separate from this lane for now

hipBLASLt race detection runs in separate jobs with the rocjitsu race plugin. On develop, a nightly job ([`therock-rocjitsu-race-check-linux.yml`](https://github.com/ROCm/rocm-libraries/blob/e82687ddb5e617b06d21be5c1c3769ddeaa3549c/.github/workflows/therock-rocjitsu-race-check-linux.yml), `random-gemms` workload) runs on gfx950. A per-PR race smoke is installed with hipBLASLt and waits on [ROCm/TheRock#9914](https://github.com/ROCm/TheRock/pull/9914). Those jobs run `hipblaslt-bench` on gfx942 and gfx950. This lane runs TensileLite YAML configs on gfx1250 with no plugins. Keeping them separate is fine for this PR.

Both lanes follow the same pattern: a runner owned by rocm-libraries in the test artifact, a TheRock job on CPU runners, advisory status, and a TheRock pin bump to enable the job. They carry separate launcher code (this PR's [`run_rocjitsu.py`](https://github.com/ROCm/rocm-libraries/blob/a7daec2db5b60ae8a6b679041ac06491725b67b1/projects/hipblaslt/tensilelite/tensilelite/Tests/emulation/run_rocjitsu.py) and hipBLASLt's [`clients/scripts/rocjitsu/`](https://github.com/ROCm/rocm-libraries/blob/e82687ddb5e617b06d21be5c1c3769ddeaa3549c/projects/hipblaslt/clients/scripts/rocjitsu) helpers), because each artifact installs only its own scripts. The two should eventually be unified, and race detection on a subset of gfx1250 problems is a future goal. Neither is required here.

## Commentary

The simulation (Appendix) uses the reviewed head's durations without the `rocjitsu_slow` configs: 278 configs, 14.9 test-hours, and 16 workers. It compares the plugin's long/short pairing with plain longest-first order under `worksteal`. All times are in minutes.

| Shards | Shard | Longest config | Pairing | Longest-first | Lower bound |
| --- | --- | --- | --- | --- | --- |
| 1 | 1 | 98 | 99 | 145 | 98 |
| 3 | 1 | 98 | 99 | 123 | 98 |
| 3 | 2 | 46 | 51 | 84 | 46 |
| 3 | 3 | 45 | 62 | 87 | 45 |

With [#16456](https://github.com/ROCm/rocm-libraries/pull/16456)'s durations and 45-minute threshold, all three shards simulate at 39 minutes, which is the longest remaining config. This matches TheRock's estimate of about 40 minutes.

These numbers depend on recorded durations that look pessimistic (see Suggestions). [#14411](https://github.com/ROCm/rocm-libraries/pull/14411)'s hosted run finished the full suite in 63 minutes on a single 96-core runner, including most configs marked here and three 45-minute timeouts. [TheRock#10154](https://github.com/ROCm/TheRock/pull/10154) plans three 128-core shards. With split files and re-measured durations, fewer runners might cover more of the suite. That belongs with the later sharding work, not this PR.

## Appendix: worksteal simulation

This script models pytest-xdist 3.8.0's `WorkStealingScheduling`. Each worker first receives a contiguous, evenly sized block. An idle worker, meaning one with fewer than 2 pending tests, takes the trailing half of the longest queue, and the scheduler redistributes stolen tests to idle workers. Run it as `python simulate_worksteal.py $SRC_DIR/projects/hipblaslt/tensilelite/tensilelite/Tests/emulation 16`.

<details><summary>simulate_worksteal.py</summary>

```python
import heapq
import json
import sys
from pathlib import Path

sys.path.insert(0, sys.argv[1])  # Tests/emulation
import rocjitsu_pytest as plugin  # noqa: E402

MIN_PENDING = 2


class Item:
    def __init__(self, nodeid):
        self.nodeid = nodeid


def simulate(order, durations, workers):
    dur = [durations[plugin.duration_key(i.nodeid)] for i in order]
    pool = list(range(len(order)))
    pending = [[] for _ in range(workers)]
    started = [None] * workers
    events = []
    now = 0.0

    def start(w):
        if pending[w] and started[w] is None:
            i = pending[w][0]
            started[w] = i
            heapq.heappush(events, (now + dur[i], w))

    def distribute(idle):
        for k, w in enumerate(idle):
            n = len(pool) // (len(idle) - k)
            pending[w].extend(pool[:n])
            del pool[:n]

    def check():
        idle = [w for w in range(workers) if len(pending[w]) < MIN_PENDING]
        if not idle:
            return
        if pool:
            distribute(idle)
            idle = [w for w in range(workers) if len(pending[w]) < MIN_PENDING]
            if not idle:
                return
        victim = max(range(workers), key=lambda w: len(pending[w]))
        steal = min(len(pending[victim]) // 2, max(0, len(pending[victim]) - MIN_PENDING))
        if steal:
            pool.extend(pending[victim][-steal:])
            del pending[victim][-steal:]
            distribute(idle)

    check()
    for w in range(workers):
        start(w)
    while events:
        now, w = heapq.heappop(events)
        pending[w].pop(0)
        started[w] = None
        check()
        for v in range(workers):
            start(v)
    return now


def main():
    emulation = Path(sys.argv[1])
    durations = json.loads((emulation / "rocjitsu_tensilelite_durations.json").read_text())
    common = emulation.parent / "common"
    slow = {
        f"test_config[tensilelite/Tests/common/{p.relative_to(common).as_posix()}]"
        for p in common.rglob("*.yaml")
        if "rocjitsu_slow" in p.read_text()
    }
    items = [Item(f"test_config.py::{k}") for k in sorted(durations) if k not in slow]
    workers = int(sys.argv[2]) if len(sys.argv) > 2 else 16
    for total in (1, 2, 3):
        for index in range(1, total + 1):
            shard = plugin.shard_items(items, durations, index, total)
            paired = plugin.longest_paired_with_shortest(shard, durations)
            descending = sorted(shard, key=lambda i: -durations[plugin.duration_key(i.nodeid)])
            ds = [durations[plugin.duration_key(i.nodeid)] for i in shard]
            print(total, index, round(max(ds) / 60),
                  round(simulate(paired, durations, workers) / 60),
                  round(simulate(descending, durations, workers) / 60),
                  round(max(max(ds), sum(ds) / workers) / 60))


main()
```

</details>

The simulation does not model the extra test that an xdist worker holds back until it receives its next test, or the time spent on collection and setup.
