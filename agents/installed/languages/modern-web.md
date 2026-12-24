---
title: Modern web
order: 200
---

# Modern web

When to use: Implementing or changing browser UI, forms, accessibility, or frontend performance.

**Precedence:** the project design system, accessibility policy, and in-repo lint config override this file on look and conventions. This file overrides model memory on which web platform feature to use.

Related: `html.md`, `css.md`, `javascript.md`, `typescript.md`, `react.md`, `web-frontend.md`.

The guide text lives in the Modern Web Guidance plugin. Chrome publishes it. Edge, Firefox, and MDN maintain it with them. Do not copy those guides into the handbook.

## Before writing

- Search Modern Web Guidance, then retrieve the matching guide, before writing a dialog, popover, form, theme, animation, image-loading choice, or other browser UI behavior.
- Follow the retrieved guide, including its fallback, unless the project names a different browser target.
- Name each guide id you applied in the task note. When the skill asks for a Modern Web Guidance section in the reply, include that too, with its short quote.
- Leave volatile features and origin trials off unless the project asks for them.
- Run a modernization scan only when the task is to modernize. A feature task does not upgrade unrelated code.

## House style

- Styling stays with the project. Tailwind, or the utility system `web-frontend.md` names, still styles the page. The guide chooses the platform feature.
- Adapt a vanilla guide to the project's framework. Keep the platform feature.
- Browser security technique, such as sanitization and CSP, follows the retrieved guide. Secrets and privilege stay in `security.md`.

## Baseline

The project's Baseline target is a sentence in that project's guide (`project.md` or `architecture/facts.md`). There is no `architecture.md`. When the guide is silent, Widely available stands. Do not put that sentence in root `AGENTS.md`. `agent-handbook update` overwrites that file.
