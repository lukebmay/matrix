# handbook-update

**Rank:** 3

## Goal

matrix's installed handbook is catalog 0.9.33. Before this
update it was 0.9.28. A later agent reads
`agent-handbook changelog 0.9.28` and brings the code in line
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
`0.9.33`. Root `AGENTS.md` names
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
