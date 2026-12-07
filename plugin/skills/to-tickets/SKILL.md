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

Also ask which **Jira Team** the tickets should be assigned to. Always ask, every run: don't guess it or reuse an earlier answer.

### 4. Publish to Jira

1. Create the **epic that maps to the spec** (the spec issue type from config; default Epic), titled as the spec, with the spec page link in its description. Skip if one already exists.
2. Create one issue per slice (slice issue type; default Story), blockers first, each assigned to the epic as its parent. Use the template below. Apply the config's `needs-triage` label to every story. It means the story is ready for an engineer to grill with technical detail. Don't apply the `ready-for-agent` or `ready-for-human` labels.
3. Set the Jira Team the person gave on the epic and on every story.
4. Leave the status alone. New tickets start as **Not Ready**, the project default, so don't set it. Never transition a ticket; the team moves it on after refinement.
5. Set blocking edges with `createIssueLink` using the project's "Blocks" link type (check `getIssueLinkTypes`).
6. Do NOT close or modify any other issue.

Write ticket bodies in **markdown**, not Jira wiki markup, and send them with the content format set to markdown. Use headings so each ticket reads easily.

<issue-template>

## Spec

Link to the spec page on Confluence.

## What to build

The end-to-end behaviour this ticket makes work, from the user's perspective.

## Acceptance criteria

- [ ] Criterion 1
- [ ] Criterion 2

## Testing notes

How to verify the ticket: scenarios, data and edge cases worth checking. Include where possible; omit only when there is nothing useful to say.

## Out of scope

What this ticket deliberately does not cover, including anything left to another ticket or parked in the spec. Write "Nothing identified" when there is none.

## Blocked by

References to blocking tickets, or "None (can start immediately)". Omit when set as links.

---

_This story was created with Claude._

</issue-template>

### 5. Refresh the spec page

Rewrite the spec's **Jira tickets** section as a static list of links (ticket key, title, link), grouped under the spec ticket. Also set the page's `Jira:` line to the spec ticket link. Save through the store. No Jira macros. Run this step on every re-run so the list stays current.

Avoid file paths and code in tickets; they go stale.
