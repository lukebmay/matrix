# handbook-update

**Rank:** 3

## Goal

The installed handbook is catalog 0.9.37. Before this
update it was 0.9.36. The tester sentences were carried
into the role files in this update. A behavior change
does not get a tester. This update does not make product
edits. It stays off the queue. The older notes stay below.

matrix's installed handbook was catalog 0.9.36. Before that
update it was 0.9.33. A later agent reads
`agent-handbook changelog 0.9.33` and brings the code in line
with that range. This plan does not make those product edits.
It does not copy the changelog. Each correction is a
`handbook-<topic>` plan, and this file lists them. This plan
stays off the queue.

The previous update in this file was 0.9.25 to 0.9.28. That
range is done. The handbook plans opened for 0.9.18 are
finished. Later handbook plans use the `handbook-` prefix.
Plans opened before 0.9.18 may lack that prefix.

## Guide

[`handbook-updates.md`](../../handbook-updates.md). The range
is `agent-handbook changelog 0.9.28`. A newer entry replaces
an older one on the same rule.

## Checks

`catalog_version` in `agents/installed/.meta.toml` is
`0.9.37`. Root `AGENTS.md` names
`agents/installed/handbook.md`. That file is installed.
`agents/handbook.md` is absent. It had no `extends:`.
`agent-handbook update` did not pass `--all` or `--force`.
No file moved out of `agents/installed/`. This plan is absent
from [`../../priority.md`](../../priority.md).

## This tree

`agents/architecture.md` is a rewritten guide. This update
does not edit it and does not open a plan to remove it.
`agents/architecture/facts.md` is not in this repo.

`0.9.29` is a disposable pass: the same check fails before
the fix and passes after. This repo's `plans/README.md` is
rewritten, so that seed was not copied. The nest sentence
does not apply here. No product miss uses that pass. No plan.

`0.9.30` says a shared shell example is fenced as `bash`,
and `zsh` only when bash cannot run it. The product README
already fences its shell examples as `bash`. No plan.

`0.9.31` matches the check to the kind of change and adds
the tester role. `agent-handbook update` installed
`testing.md`. `agents/roles/tester.md` was copied from the
seed because this repo had no rewritten copy. That does not
change product code. No plan.

`0.9.32` marks an open issue before an edit that can change
its behavior, and scans living plans when a decision
changes. It also tells the orchestrator to read
`architecture/facts.md`. Open issues are none. The guide
stays the rewritten `architecture.md`. No plan.

`0.9.33` puts `Accepted: YYYY-MM-DD` on a goal while it
differs from current behavior, compares an unmarked row to
that goal before a test, and completes a slice when
`testing.md` says so. This repo has no goal block and no
open issue. No plan.

## Corrections

No `handbook-<topic>` plan was opened.

## Catalog 0.9.36

The installed catalog was 0.9.36. Before that update it was
0.9.33. A later agent reads `agent-handbook changelog 0.9.33`.
A newer entry replaces an older one on the same rule. This
plan does not make product edits.

`0.9.36` replaces the 0.9.29 close. A nest pass does not
close a miss the person still sees. That sighting does not
become a new row.

The developer stops when the edit is named. The symbol
search stays in the repository. The review is the diff.
Those sentences were added to the role files. The files
were not replaced. A sentence the project added stays.

`0.9.34` and `0.9.35` are the facts seed. A rewritten
`architecture/facts.md` was left as it is. This update did
not create `agents/architecture.md`.

`plans/README.md` is rewritten, so the disposable-pass
seed was not copied over it. Where that file already
keeps a miss open when the person still sees it, that
sentence stays.

## Catalog 0.9.37

The installed catalog is 0.9.37. Before this update it was
0.9.36. A later agent reads `agent-handbook changelog 0.9.36`.
A newer entry replaces an older one on the same rule. This
plan does not make product edits.

`0.9.37` replaces the rule that a behavior change gets a
tester. The developer, while developing, runs tests to see
the baseline, to experiment, and to verify the behavior.
The reviewer, when the code looks like it might be wrong,
runs a test to confirm that problem. The reviewer does not
run the suite as a routine. The orchestrator does not assign
a tester for a behavior change. A tester is a suite run or
an acceptance run, outside that loop. A rename, a test-only
edit, and a tool bump still do not get a tester.

The tester sentences were carried into the role files in this
update: `agents/roles/developer.md`,
`agents/roles/code-reviewer.md`, `agents/roles/orchestrator.md`,
`agents/roles/tester.md`, and `agents/handbook-updates.md`.
The files were not replaced. A sentence the project added
stays. No duty to re-run the whole acceptance list was
added. That duty was not added to the regression role.
No product edit. No new topic plan. This plan stays off
the queue.
