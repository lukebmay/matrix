# handbook-update

**Rank:** 3

## Goal

The catalog installed here was 0.9.24 and is now 0.9.25.
A later agent reads `agent-handbook changelog 0.9.24`
and brings the code in line with that range. This plan
does not make those product edits. It does not copy the
changelog. Each correction is a `handbook-<topic>` plan,
and this file lists them. This plan stays off the queue.

`modern-web` was installed because `css` and `html`
require it. No other id was installed. No id was
uninstalled. No amend file was found.

## Guide

[`handbook-updates.md`](../../handbook-updates.md). The
range is `agent-handbook changelog 0.9.24`. A newer entry
replaces an older one on the same rule.

## Checks

`catalog_version` in `agents/installed/.meta.toml` is
`0.9.25`. `agent-handbook update` refreshed `css`, `html`,
`scripting`, `secrets`, and `testing`. It did not pass
`--all`, so `local-agents` stays uninstalled. That is not
a plan. It left root `AGENTS.md`. It did not migrate a
legacy layout. No file moved out of `agents/installed/`.
Catalog 0.9.25 adds the requires-reading sentences under
Finding a rule. Those sentences are in `handbook.md`.
The extension and override rows no longer describe a
same-path file. `architecture.md` is the filled guide.
There is no `architecture/` directory, so that file stays.
`project.md` already says `What this is`. Stack and
Conventions are filled. This plan is absent from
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
command-words rule. Nothing in the product lags the
requires rule.

## Corrections

No `handbook-<topic>` plan was opened.
