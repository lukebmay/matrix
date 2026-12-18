# handbook-update

**Rank:** 3

## Goal

The catalog installed here is 0.9.23. It was 0.9.20.
A later agent reads `agent-handbook changelog 0.9.20`
and brings the code in line with that range. This plan
does not make those product edits. It does not copy the
changelog. Each correction is a `handbook-<topic>` plan,
and this file lists them. This plan stays off the queue.

## Guide

[`handbook-updates.md`](../../handbook-updates.md). The
range is `agent-handbook changelog 0.9.20`. A newer entry
replaces an older one on the same rule.

## Checks

`catalog_version` in `agents/installed/.meta.toml` is
`0.9.23`. `agent-handbook update` refreshed `git` to
2.3.1 and `scripting` to 2.11.0. It did not pass
`--all`, so `local-agents` stays uninstalled. That is
not a plan. It left root `AGENTS.md`. It did not migrate
a legacy layout. No file moved out of
`agents/installed/`. This plan is absent from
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
  installed handbook. Rank 1, already off the queue.
  Not rewritten. Not dropped.

`agents/handbook.md` matched the pre-0.9.23 seed, so
its Handbook updates section is the pointer.
`agents/handbook-updates.md` is that procedure.
`agents/roles/delegate.md`, `agents/roles/orchestrator.md`,
and `agents/architecture.md` are rewritten. They were
left.

No product file namespaces a home by hostname.
`src/js/env.mjs` uses the page hostname only to tell
localhost from production. Deploy rsyncs `dist/`. It
does not copy an uncommitted tree onto another checkout.

## Corrections

No `handbook-<topic>` plan was opened.
