---
name: to-tickets
description: Break a spec page (or the current conversation) into tracer-bullet Jira tickets with blocking edges, link each back to the spec, and refresh the ticket list on the spec page.
disable-model-invocation: true
upstream-base: mattpocock/skills@e4d08bbd9e963d9c2ffabefe892a6b2e7f3d1ed1 skills/engineering/to-tickets
---

# To Tickets

Break a spec into **tickets**: tracer-bullet vertical slices, each declaring the tickets that **block** it. Tickets go to Jira; the spec stays on Confluence.

Load [confluence-store](../confluence-store/SKILL.md) first. If the project isn't set up, tell the person to run `setup-project-brain`.

## Process

### 1. Gather context

Read **Brain config**: Jira project key, spec issue type, slice issue type, triage label names. Read the spec page the person points to (or ask which), plus the Glossary and relevant Decisions. If the spec's "Jira tickets" section already lists tickets, this is a re-run: don't duplicate; see step 5.

### 2. Draft vertical slices

<vertical-slice-rules>

- Each slice cuts a narrow but COMPLETE path through every layer: vertical, NOT a horizontal slice of one layer.
- A completed slice is demoable or verifiable on its own.
- Each slice is sized to fit one person's (or agent's) focused piece of work.
- Do any prefactoring or preparation first.

</vertical-slice-rules>

Give each ticket its **blocking edges**: the other tickets that must finish first. Use glossary vocabulary in titles and descriptions.

A wide mechanical change that touches everything is the exception: sequence it as expand, migrate in batches, contract.

### 3. Quiz the person

Present the breakdown as a numbered list. For each ticket show **Title**, **Blocked by**, **What it delivers**. Ask whether the granularity feels right, whether the blocking edges are correct, and whether any tickets should merge or split. Iterate until approved.

### 4. Publish to Jira

1. Create the **spec ticket** (the spec issue type from config; default Epic) titled as the spec, with the spec page link in its description. Skip if one already exists.
2. Create one issue per slice (slice issue type; default Story), blockers first, with the spec ticket as parent. Use the template below. Apply the triage label the person chose; default to the config's `ready-for-agent` label for tickets fit for an agent, `ready-for-human` otherwise.
3. Set blocking edges with `createIssueLink` using the project's "Blocks" link type (check `getIssueLinkTypes`).
4. Do NOT close or modify any other issue.

<issue-template>

## Spec

Link to the spec page on Confluence.

## What to build

The end-to-end behaviour this ticket makes work, from the user's perspective.

## Acceptance criteria

- [ ] Criterion 1
- [ ] Criterion 2

## Blocked by

References to blocking tickets, or "None (can start immediately)". Omit when set as links.

</issue-template>

### 5. Refresh the spec page

Rewrite the spec's **Jira tickets** section as a static list of links (ticket key, title, link), grouped under the spec ticket. Also set the page's `Jira:` line to the spec ticket link. Save through the store. No Jira macros. Run this step on every re-run so the list stays current.

Avoid file paths and code in tickets; they go stale.
