# AGENTS.md — revturbine-skills

Source of truth for the RevTurbine agent-skills catalog. Skills are consumed by
`npx skills` (vercel-labs), which reads `skills/<name>/SKILL.md`.

**Never create agent-specific instruction files** (`CLAUDE.md`, `.cursor/rules`).
`AGENTS.md` is the single source of truth for all AI tools in this repo.

## What these skills are

Customer-facing guidance that a builder's coding agent follows to integrate
RevTurbine into **their** app. Every skill body writes into someone else's
codebase (or tells the agent to), so accuracy and restraint matter more than
completeness.

## Authoring rules

1. **Canonical Playbook only.** RevTurbine config in any example is the canonical
   Playbook (`artifact_type: 'playbook'`, or the `revturbine.playbook.json` the
   scaffold drops). The legacy `{"version": "v1", ...}` wire shape is deprecated
   and MUST NOT appear in a skill — a skill is a worked example, and it teaches
   whatever shape it shows.
2. **Ground every API reference in the shipped SDK/CLI.** `@revturbine/sdk`
   exports `RevTurbineProvider`, `Gate`, `InlineSlot`, `OverlaySlot`,
   `useEntitlement` and `usePlacement`; the browser client exposes `rt.moment()`; local mode is `localRuntime: { playbook }`; the CLI command is
   `revturbine` (`validate` / `launch` / `login` / `status`). Do not invent
   surface.
3. **Thread the guardrails inline.** Additive-only fallback; client check is a
   UX hint and revenue-critical entitlements are re-checked on the backend with a
   request-scoped headless `initRevTurbine(...)` and `rt.can` (there is no `rtServer`);
   config flows through the Playbook, never direct DB writes; hosted is the
   destination; confirm irreversible (launch/promote/Stripe) with a human.
4. **Declare `safety_class` honestly** in frontmatter: `read-only-inspection`,
   `writes-app-code`, or `launches-live`. It calibrates how much an agent may do
   without asking.
5. **Namespace every skill `revturbine-*`** so it can't collide with a
   customer's own skills, and give it a **trigger-rich `description`** — the
   agent routes on that, not the body.
6. **Orchestrators route, never inline.** `revturbine-start-here` hands off to
   other skills by name; it does not copy their steps.
7. **Keep public docs focused on current customer tasks.** Put integration
   guidance in the existing quickstart, guide, or reference. Put any required
   version-specific migration instructions in the release notes. Create a new
   article only for a distinct customer task with no existing home.

## Frontmatter shape

```yaml
---
name: revturbine-<kebab>
description: >
  Trigger-rich: what it does + when to use it + when to skip.
license: MIT
metadata:
  author: revturbine
  version: "0.1.0"
  safety_class: read-only-inspection | writes-app-code | launches-live
---
```

## Registry

`skills.sh.json` groups the catalog for discovery. Add each new skill to the
right grouping.

## Release gate

Run `npm ci && npm test && npm run check` before every change. The gate derives
the command and SDK inventories from the pinned public packages; do not commit
generated inventories or fixture applications. `npm run check:links` adds the
network-dependent URL sweep used by the nightly workflow. `npm run ci:l1` runs
exactly what the `release-gate` check runs on a pull request (EP-1747 check level
L1); other events add `npm run check:links`.

Every new skill must be added to `skills.sh.json` and
`evals/trigger-fixtures.json`. If it writes testable output, also add its
mechanical assertions to `evals/outcome-contracts.json`. Outcome workspaces are
created under the operating system's temporary directory and are never tracked.

## Branching (plan 221)

- Branch from `origin/integration` in a dedicated external worktree
  (`pnpm --dir <devkit> worktree add … origin/integration`). PRs target
  `integration`. Deployment promotes the certified pin to `main`.
- The canonical checkout under `revt-eng/` stays on `integration`, clean, and
  fast-forwarded — refresh with `pnpm --dir <devkit> canonical:refresh`;
  never `git checkout -b` inside it.

## Event graph source bindings

Bindings are **one-way**: this repository's source is the authority, and devkit
reads it. Nothing is installed or pinned here, no index lives here, and no
command has to be run. Authoring the comment is the whole obligation. See the
[shared binding contract](https://github.com/revt-eng/revturbine-devkit/blob/main/docs/graphs/event-data/source-bindings.md).

Declare what a construct *is*, directly above it, naming the node:

```ts
// @revturbine-graph event:stripe:invoice.paid
export function handleInvoicePaid(event: StripeEvent) {
```

Python uses `#`, Markdown an HTML comment, Mermaid `%%`. One identity per
comment; every other node attaches by graph edge. A construct no comment can
reach — strict JSON, a generated pipe, a migration — goes in the hand-authored
`.revturbine/bindings.json`. **Never write a line number anywhere**: the binding
is the symbol, so reformatting and moving code cannot break it.

Renaming or deleting an annotated symbol *does* change the graph, so say so in
the PR body. It will not fail this repository's gate; devkit's scheduled run
catches it afterwards and names the commit.
