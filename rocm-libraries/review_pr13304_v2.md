> This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-libraries#13304](https://github.com/ROCm/rocm-libraries/pull/13304)

**Reviewed head:** [`78c91711ecf`](https://github.com/ROCm/rocm-libraries/commit/78c91711ecff902674635455895e514351f35362) (`<pr-head-ref>`), the same head as the [first agent review](review_pr13304.md). The baseline JSON was generated at [`3d2caa16375`](https://github.com/ROCm/rocm-libraries/commit/3d2caa163759a781dba97534913a838971d9920b) (2026-10-26). Develop was compared at [`99dbfca5385`](https://github.com/ROCm/rocm-libraries/commit/99dbfca5385211cf8659aea7e3b05081ef0c1520) (2026-12-09).

**Review scope:** This second review asks whether the kernel-count check is worth maintaining, based on the reviewer's PR conversation and the author's replies: what the baseline means, who keeps it current, and what the check would have caught. It does not repeat the first review's line-level findings; most of them become moot if the design changes as suggested here.

**Suggestion branch:** None. The main item is a design decision for the author, so the local review branch stays at the reviewed head with no commits.

## Tests

The counts were checked against the repository's history rather than the PR's own test plan. A small wrapper ([appendix](#appendix-counting-solutions-without-building-kernels)) runs the real `Tensile` command line and stops each benchmark step right after `SolutionStructs`. It prints the same `# Actual Solutions: X / Y after SolutionStructs` lines as `--cpu-only --build-only` without generating or assembling kernels. Its counts match full `--build-only` runs on `benchmark_runs/fp32_tn.yaml` (80 / 160) and on all three steps of `gemm/fp16_tn.yaml`.

YAMLs were selected with the PR's own filters (`_is_gfx950_yaml`, `_is_ductile_backend`) at each revision:

| Revision | YAMLs selected | Wall time (8 jobs × 4 cores) | Matches the shipped baseline by position |
| --- | ---: | ---: | ---: |
| `3d2caa16375` (baseline revision, 2026-10-26) | 170 | 104 s | 691 / 691 entries |
| `99dbfca5385` (develop, 2026-12-09) | 195 | 70 s | 691 / 691 entries |

The develop selection also includes `gemm/gfx950/custom_xfp32.yaml`. It was present at the baseline revision but is stored under the bare key `custom_xfp32.yaml`, which the validator's filename fallback still matches.

## Summary

The goal is a good one. A change to solution validity rules can quietly reject solutions that should be kept. Today Tensile fails only when a step is left with zero valid solutions, so a partial loss — for example, 2048 accepted solutions becoming 1500 — goes unnoticed. The PR's response is a whole-suite change detector. It records, for each gfx950 `Tests/common` YAML and each benchmark step, how many fork combinations were attempted (`expected`) and how many survived `SolutionStructs` (`actual`). Any later drop in `actual` fails.

The author's work makes this question easy to answer with data: the baseline is reproducible, and the counts are deterministic and cheap to obtain. That data, however, points away from a monolithic count baseline as the way to protect validity logic. Over the six weeks after the baseline was taken, the check would have caught no count change, while still demanding ongoing maintenance. The items below show the evidence and propose a more targeted alternative that keeps the motivation and the useful parts of this work.

## Actionable items

### The count baseline would have detected nothing in six weeks, yet fails on every new gfx950 test YAML

Between the baseline revision (2026-10-26) and develop (2026-12-09):

- 82 develop commits touched `tensilelite/SolutionStructs`, and 99 touched `Tests/common`.
- In the 170 YAMLs present at both revisions, **all 817 benchmark steps produced the same attempted and accepted counts**. The baseline still reproduces exactly (691/691 positional entries).
- Develop added **25 gfx950 YAMLs**, which the validator reports as `[MISSING]`. It then exits 1 ([L976](https://github.com/ROCm/rocm-libraries/blob/78c91711ecff902674635455895e514351f35362/projects/hipblaslt/tensilelite/scripts/kernel_count_validator.py#L976)). Run on develop today, it would fail with no regression present.

The period included deliberate validity changes in both directions. These include new rejections such as [#16907](https://github.com/ROCm/rocm-libraries/pull/16907) (power-of-two vector widths), [#15558](https://github.com/ROCm/rocm-libraries/pull/15558) (TDM cache hints) and [#16546](https://github.com/ROCm/rocm-libraries/pull/16546), and newly allowed combinations such as [#17343](https://github.com/ROCm/rocm-libraries/pull/17343) and [#17214](https://github.com/ROCm/rocm-libraries/pull/17214). None of them moved a count in these YAMLs. That is consistent with how features usually land: new parameters default off, and existing test grids rarely enable them. A suite-wide count snapshot is therefore mostly insensitive to the changes it is meant to watch. If wired into CI, its main effect would be to make every PR that adds a gfx950 test YAML also edit a shared 3,500-line JSON.

**Needed change:** Reconsider whether a repository-wide count baseline should be the mechanism. A proposed direction follows under Scope decisions.

### Count increases are never recorded, so the baseline only moves when someone edits it by hand

[`_run_single_yaml` L811-L827](https://github.com/ROCm/rocm-libraries/blob/78c91711ecff902674635455895e514351f35362/projects/hipblaslt/tensilelite/scripts/kernel_count_validator.py#L811-L827)

The contract is "a step's accepted count may never fall below the snapshot". A higher count prints `[WARN]` and passes, and the JSON stays as it was. In practice:

- **No ratchet:** when a fix admits more valid solutions, the floor stays at the old, lower value. If those solutions are later lost again, the check passes.
- **Deliberate rejections need a JSON edit:** a deliberate new rejection rule fails until its author regenerates the affected entries. That cost lands on every validity change, intended or not.
- **Counts, not identities:** a change that wrongly rejects one solution and newly admits a different one leaves the count unchanged and passes.

Who owns the baseline and when it is refreshed is not written down anywhere. If the count approach is kept in any form, the PR should state that contract: who regenerates the counts, when, and whether increases must be recorded.

### Baseline entry names do not describe their counts in 12 YAMLs

[`_save_baseline` L57](https://github.com/ROCm/rocm-libraries/blob/78c91711ecff902674635455895e514351f35362/projects/hipblaslt/tensilelite/scripts/kernel_count_validator.py#L57)

This affects the question raised in the conversation about what an entry means. Read by name, **183 of 694** `problem_N_*` entries, in 12 YAMLs, carry another problem's counts even at the baseline's own revision. Examples include `gemm/bufferLoadStore0.yaml`, `gemm/gfx950/dtl.yaml` and `gemm/gfx950/subtile_mxfp4.yaml`. Two causes combine. `sort_keys=True` orders `problem_10_*` before `problem_2_*`, and YAMLs with several `ProblemSizeGroup`s have more Tensile steps than baseline entries. The validator compares entries by position, so it passes. A person reading the JSON to understand or update an entry is misled. The first review describes both causes in more detail.

## Suggestions

### Test the reject rules where they change

Repository practice already offers a stronger pattern. For example, [#16907](https://github.com/ROCm/rocm-libraries/pull/16907) added a new rejection together with [`test_f6_vector_width.py`](https://github.com/ROCm/rocm-libraries/blob/99dbfca5385211cf8659aea7e3b05081ef0c1520/projects/hipblaslt/tensilelite/tensilelite/Tests/unit/test_f6_vector_width.py). Those tests build specific solutions and assert both sides: a configuration that must be accepted (`Valid is True` with the expected derived widths) and one that must be rejected (`Valid is False` with the exact rejection message). [`test_fp4_SourceSwap_nonsquare_guard.py`](https://github.com/ROCm/rocm-libraries/blob/99dbfca5385211cf8659aea7e3b05081ef0c1520/projects/hipblaslt/tensilelite/tensilelite/Tests/unit/test_fp4_SourceSwap_nonsquare_guard.py) is a CPU-only guard that a known-good configuration keeps surviving validation.

These tests fail exactly when the rule they cover changes, name the rule in the failure, and need no shared baseline. Asking that each change to a validity rule come with such a test — showing it accepts and rejects exactly what is intended — targets the motivating risk more directly than a suite-wide count.

### If a count guard is still wanted, make it small and local

If over-rejection of particular important configurations is a real concern — for example, configurations that previously lost solutions to a regression — pin a short, curated list of them. Keep the expected count next to the test, and compute it in-process as the appendix wrapper does, which takes seconds and needs no kernel builds. A local list like this avoids a shared JSON, never breaks PRs that only add unrelated YAMLs, and keeps each expected value reviewable alongside the reason it matters.

## Scope decisions

The main decision is the author's: whether to keep the whole-suite count baseline at all. The evidence above suggests replacing it with rule-level unit tests, plus at most a small curated count guard. If the whole-suite baseline is kept, the minimum before wiring it into CI is:

1. Count only up to `SolutionStructs` in-process rather than building every kernel.
2. Fix the entry naming and multi-size-group mapping.
3. Regenerate the baseline on current develop.
4. Document who refreshes it and how increases are recorded.

## Commentary

This PR has already shown something useful: solution counts in `Tests/common` are stable and cheap to compute, and the existing YAML grids rarely exercise new validity rules. That is useful input for deciding where validity tests should live, and the author's investigation made it measurable.

## Appendix: counting solutions without building kernels

Wrapper used for all counts in this review. Run it with the TensileLite source on `PYTHONPATH` and `rocisa` importable:

```python
"""Run the real Tensile CLI, but stop each benchmark step after SolutionStructs."""
import sys

from tensilelite import BenchmarkProblems
from tensilelite.backends import tensile_backend

try:
    from tensilelite import run
except ImportError:  # older trees name the CLI module Tensile
    from tensilelite import Tensile as run

_orig_backend_run = tensile_backend.TensileBackend.run


def _count_only_run(self, backend_config, benchmark_config, benchmark_runner, **kwargs):
    return _orig_backend_run(
        self, backend_config, benchmark_config, lambda *a, **k: (None, 0), **kwargs
    )


tensile_backend.TensileBackend.run = _count_only_run
_orig_bp_main = BenchmarkProblems.main


def _bp_main_then_exit(*args, **kwargs):
    _orig_bp_main(*args, **kwargs)
    print("# COUNT_ONLY_DONE", flush=True)
    sys.exit(0)


BenchmarkProblems.main = _bp_main_then_exit

if __name__ == "__main__":
    sys.argv[0] = "Tensile"
    run.main()
```

```bash
# From $SRC_DIR/projects/hipblaslt/tensilelite
PYTHONPATH=$PWD python count_only_tensile.py \
    tensilelite/Tests/common/benchmark_runs/fp32_tn.yaml "$WORK_DIR" \
    --gpu-targets gfx950 --cpu-only --build-only
# Prints: # Actual Solutions: 80 / 160 after SolutionStructs
```

For the history comparison, this wrapper ran on every YAML selected by the PR's `_is_gfx950_yaml` and `_is_ductile_backend` filters at each revision, with `rocisa` rebuilt for that revision. The per-step `(actual, attempted)` lists were then compared YAML by YAML.

---

**Handoff summary:** No suggestion commits. The local review branch is at the reviewed head `78c91711ecf`. The central finding is measured, not inferred: from 2026-10-26 to 2026-12-09, the PR's own YAML selection showed zero count changes across 817 steps, while 25 new YAMLs would fail as `[MISSING]`. Validation was limited to gfx950 and to `SolutionStructs` counts. `KernelWriter` counts were not compared across revisions.
