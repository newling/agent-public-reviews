This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-libraries#17911](https://github.com/ROCm/rocm-libraries/pull/17911)

Independent review of the three-file scheduling change at `a3260c5c7771` and the MatchTable behavior it relies on from base `b79c79a2ad8` (#18206). The suggestion branch starts at the submitted head and adds `6708528d98b` for the cleanup finding below. [Scheduler diff](https://github.com/ROCm/rocm-libraries/compare/b79c79a2ad8...a3260c5c7771) · [Suggestion branch](https://github.com/newling/rocm-libraries/tree/review/pr17911-suggestions)

## Tests

- The focused TensileLite suite passed on the base (1,023 tests), the submitted head (1,021), and the suggestion branch (1,021). The order, worker-budget, and first-child failure tests rejected the previous scheduler. The affected `find_exact.py` and GEKO suites passed on the submitted head (42 tests).
- A real `tensilelite create-library` build with two jobs and one kernel per stepping produced 12 byte-identical library files and two byte-identical generated MatchTables across all three revisions. The suggestion preserved a saved reference table and replaced a stale stepping table. This used the default code-object version. A separate version 6 attempt hit `invalid HSA metadata` on the local compiler, also reproduced on the base with a single target.
- The submitted head passed the Linux gfx125X build stage. The separate gfx1250-strict lane built hipBLASLt and passed its hipBLASLt tests, then reported timeouts and two TensileLite cases with `No valid solutions found`. That lane uses a single target and bypasses the group scheduler. Local checks exercised host-side compilation. [gfx125X build](https://github.com/ROCm/rocm-libraries/actions/runs/50400334710/job/155555914543) · [gfx1250-strict job](https://github.com/ROCm/rocm-libraries/actions/runs/50400333176/job/155501036092) · [Test results](https://github.com/ROCm/rocm-libraries/actions/runs/50400333176/artifacts/17312252315)

## Summary

Waiting for each child before launching the next lets the larger architecture group use all available workers. The children still isolate ISA-keyed state and apply the existing CPU and cgroup memory limits to the forwarded job count. The sequential loop also reports the failed group before any later group starts.

## Actionable items

### Limit cleanup to generated stepping tables

`create_library/run.py:230` unlinks every `MatchTable_*.yaml` in the current working directory. A normal two-stepping build deleted a saved `MatchTable_reference.yaml` that could have been passed to `find_exact.py --match-table`. A solo build reaches the same cleanup when it writes its table. Both cases reproduced in the unit tests with the submitted implementation. [Cleanup](https://github.com/ROCm/rocm-libraries/blob/a3260c5c77717050ec4d24167ed536b3276c5bb6/projects/hipblaslt/tensilelite/tensilelite/create_library/run.py#L230-L233) · [Explicit MatchTable option](https://github.com/ROCm/rocm-libraries/blob/a3260c5c77717050ec4d24167ed536b3276c5bb6/projects/hipblaslt/utilities/find_exact.py#L665-L668)

Commit `6708528d98b` derives the cleanup filenames from the registered steppings and covers both callers. The patch applies to #18206, where the cleanup was introduced. [Cleanup commit](https://github.com/newling/rocm-libraries/commit/6708528d98bb40ea3dd2115da04797a1a299a503) · [Prerequisite PR](https://github.com/ROCm/rocm-libraries/pull/18206)

## Suggestions

### Cite the matched gfx125X build pair

Both December 29 builds used the same compiler and generated 50,016 gfx1250 and 2,863 gfx1250-strict kernels. On this pair, the build stage fell from **105m 30s to 68m 06s** (35% shorter). The workflow cgroup lifetime peaks were 208.6 GiB and 210.3 GiB against a 309.0 GiB limit, with zero OOM events in both runs. Use this pair to quantify the benefit for the 80-worker runner. [Concurrent build](https://github.com/ROCm/rocm-libraries/actions/runs/52591776318/job/162736337565) · [Sequential build](https://github.com/ROCm/rocm-libraries/actions/runs/52591801736/job/162736534278) · [Source comparison](https://github.com/ROCm/rocm-libraries/compare/ce75911800a...790160bd815)
