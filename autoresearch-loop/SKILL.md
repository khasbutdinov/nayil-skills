---
name: autoresearch-loop
description: Improve code, prompts, configs or models through an autonomous keep/revert experiment loop driven by one objective metric. Use for coding, benchmark, eval, prompt-tuning and ML/R&D tasks where an automated evaluation is fast and repeatable. Not for open-ended writing, research or editorial work with no measurable eval.
license: MIT
---

# Autoresearch Loop

Run a series of small, measured experiments: change one thing, measure it against a fixed eval, keep the change if the metric improves, otherwise revert. Each kept commit becomes the base for the next experiment.

## When to use

Use it when all of these hold:

- There is an automated, objective metric (benchmark score, eval pass rate, latency, loss, accuracy, cost per run).
- One evaluation run is fast and repeatable, so dozens of iterations fit the budget.
- The thing being optimized lives in files you can edit and commit.

Do not use it for content, editorial or open-ended research tasks with no measurable eval. Do not use it when a single evaluation takes so long that iteration is impractical, or when the metric can only be judged by a person.

## Setup

Agree these with the user before the first run. If something is missing and cannot be inferred safely, ask once.

1. **Scope.** Which file(s) may be edited, and which are read-only: the eval harness, tests, benchmark data, scoring code.
2. **Metric.** One primary metric and its direction (lower or higher is better). Add guardrails that must not regress: tests passing, memory, latency, cost, output correctness.
3. **Budget.** A wall-clock limit, an iteration count, or a target metric value. Also set a per-run timeout, roughly 2x the expected run time.
4. **Branch.** Pick a short tag (for example today's date, `dec26`) and create `autoresearch/<tag>` from the current branch. The branch must not already exist.
5. **Baseline.** Run the eval on the unchanged code and record the result as the first row. Every later decision compares against the best kept result.
6. **Log.** Create an untracked `results.tsv` with the header row:

```
commit	metric	status	description
```

Keep `run.log` and `results.tsv` out of git (add them to `.git/info/exclude` if needed).

## Experiment loop

Repeat until the target is reached, the budget is spent, or the user stops the run:

1. Check the current branch and commit. This is the last good state.
2. Form one clear hypothesis and make one small, focused edit to the editable files.
3. Commit it: `git commit -am "<short description of the idea>"`.
4. Run the eval with all output redirected: `<eval command> > run.log 2>&1`. Do not use `tee` and do not let verbose output flood the context.
5. Extract the metric and guardrails from the log, for example `grep "^metric:" run.log`.
6. If the output is missing, the run crashed. Read `tail -n 50 run.log`. Fix a trivial mistake (typo, missing import) and re-run; if the idea itself is broken, log `crash` and move on.
7. Append a row to `results.tsv`: short commit hash, metric value (0 for crashes), status (`keep`, `discard` or `crash`), and a short description of what was tried.
8. Decide:
   - **Keep** if the primary metric improved and no guardrail regressed, and the simplicity criterion passes. The commit stays and becomes the new base.
   - **Discard** if the metric is equal or worse, a guardrail regressed, the gain is negligible against added complexity, or the run timed out or crashed beyond repair. Revert to the last good commit with `git reset --hard HEAD~1`, only on the experiment branch and only for the commit this iteration created.
9. Go to step 1 with the next idea.

Do not pause between iterations to ask whether to continue once the budget is agreed. If ideas run dry, re-read the in-scope files, combine earlier near-misses, or try a more radical change within scope.

## Rules

- **Never modify the eval harness, tests or benchmark** to make a result look better. If the eval itself is broken, stop and report it.
- **No unapproved dependencies.** Use only what the project already has unless the user approves a new one.
- **Simplicity criterion.** All else equal, simpler is better. Keep a change that simplifies the code at an equal or better metric. Reject an ugly hack that buys a negligible gain. Weigh complexity against the size of the improvement.
- **Timeouts.** Kill a run that exceeds the per-run timeout, log it as `discard` (or `crash` if it hung on an error), and revert.
- **Crashes.** Fix trivial errors and retry a few times at most; otherwise log `crash` and move on.
- **Keep `results.tsv` untracked.** Never commit it or `run.log`.
- **Stay on the experiment branch.** Never reset, force-push or rewrite history on `main` or any shared branch.

## Report

When the loop ends, summarize: baseline vs best metric, number of experiments by status, the kept changes (commit hashes and what each did), notable discarded ideas, and the path to `results.tsv`. Leave the branch for the user to review; do not merge it.

Inspired by [karpathy/autoresearch](https://github.com/karpathy/autoresearch).
