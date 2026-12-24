# handbook-update

**Rank:** 3

## Goal

matrix's installed handbook is catalog 0.9.28. Before this
update it was 0.9.25. A later agent reads
`agent-handbook changelog 0.9.25` and brings the code in line
with that range. This plan does not make those product edits.
It does not copy the changelog. Each correction is a
`handbook-<topic>` plan, and this file lists them. This plan
stays off the queue.

The previous update in this file was 0.9.24 to 0.9.25. That
range is done.

## Guide

[`handbook-updates.md`](../../handbook-updates.md). The range
is `agent-handbook changelog 0.9.25`. A newer entry replaces
an older one on the same rule.

## Checks

`catalog_version` in `agents/installed/.meta.toml` is
`0.9.28`. Root `AGENTS.md` names
`agents/installed/handbook.md`. That file is installed.
`agents/handbook.md` is gone. It had no `extends:`.
`agent-handbook update` did not pass `--all` or `--force`.
No file moved out of `agents/installed/`. This plan is absent
from [`../../priority.md`](../../priority.md).

## This tree

The handbook plans opened for 0.9.18 are finished.
Later handbook plans use the `handbook-` prefix.

`agents/architecture.md` is a rewritten guide. This update
does not edit it and does not open a plan to remove it.

`0.9.26` is shellrc command lists and `workon`. `0.9.27`
is `shellrc install` and `shellrc configure`. This repo does
not ship those commands. No new plan for that range.
`0.9.28` makes `agents/installed/handbook.md` the every-turn
file. That install is this update.

## Corrections

No `handbook-<topic>` plan was opened.

