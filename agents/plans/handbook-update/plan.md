# handbook-update

**Rank:** 3

## Goal

The catalog installed here was 0.9.23 and is now 0.9.24.
A later agent reads `agent-handbook changelog 0.9.23`
and brings the code in line with that range. This plan
does not make those product edits. It does not copy the
changelog. Each correction is a `handbook-<topic>` plan,
and this file lists them. This plan stays off the queue.

`agents/agent-handbook.toml` was written from the ids
already installed. The declaration script printed no
`note:` line, so no id was left out.

## Guide

[`handbook-updates.md`](../../handbook-updates.md). The
range is `agent-handbook changelog 0.9.23`. A newer entry
replaces an older one on the same rule.

## Checks

`catalog_version` in `agents/installed/.meta.toml` is
`0.9.24`. `agent-handbook update` refreshed `scripting` to
2.12.0. It did not pass `--all`, so `local-agents` stays
uninstalled. That is not a plan. It left root `AGENTS.md`.
It did not migrate a legacy layout. No file moved out of
`agents/installed/`. Catalog 0.9.24 changed no handbook
seeds, so the project handbook, role files, plans guide,
and architecture files were left. This plan is absent from
[`../../priority.md`](../../priority.md).

## This tree

The handbook plans opened for 0.9.18 are finished.
That `handbook-update` is archived. `handbook-file-size`
from that range is done and archived. Later handbook
plans use the `handbook-` prefix.

Read on this update. Archived plans and
`agents/.quarantine/` were not reopened.

- `interactive-play` changes the center slot to an
  optional portrait. It does not disagree with the
  installed handbook. It does not tell an agent to keep
  a reserved-name list, to reject a user label that
  equals a command word, or to put a user label in a
  command slot. Rank 1, already off the queue. Not
  rewritten. Not dropped. The parked `ascii-portrait`
  task does not disagree either.

The product has no slot that takes a user label and no
slot that takes a command word. Nothing lags the
command-words rule.

## Corrections

No `handbook-<topic>` plan was opened.
