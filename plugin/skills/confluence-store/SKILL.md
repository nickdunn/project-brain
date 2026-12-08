---
name: confluence-store
description: Adapter for all Project Brain reads and writes to Confluence and Jira. Load this before touching any brain page. Other project-brain skills call it; people rarely invoke it directly.
---

# Confluence Store

Every project-brain skill reads and writes Confluence through the rules below. Never call the Confluence tools directly from another skill.

Tools come from the Atlassian MCP (Rovo). If its tools aren't available, tell the person to connect "Atlassian Rovo" in their Claude connectors and stop.

## 1. Get the root

A project is **one root Confluence page**. Take its URL from the person. If none was given this session, ask: "Paste the URL of your project's root page." Don't search for it and don't keep a registry.

From the URL, derive:
- `cloudId`: the site host (e.g. `yourcompany.atlassian.net`); if a tool rejects it, call `getAccessibleAtlassianResources`.
- `rootPageId`: the number after `/pages/`.

Call `getConfluencePage` on the root. Note its space ID (`spaceId`). Keep these for the rest of the session.

## 2. Find pages

The tree is fixed (see `setup-project-brain`):

```
Root
├── Brain config     (brain-config)
├── Glossary         (brain-glossary)
├── Decisions        (brain-adr)           one child page per ADR
├── Specs            (brain-spec)          one child page per spec
└── Questionnaires   (brain-questionnaire) one child page per questionnaire
```

Resolve a **role** (`config`, `glossary`, `decisions`, `specs`, `questionnaires`) to a page ID in this order:

0. **Brain config IDs.** Find the child titled `Brain config` and read the page IDs it lists. Use them directly; this is the most reliable route.
1. **Label.** `searchConfluenceUsingCql` with `ancestor = <rootPageId> AND label = "brain-<role>"`.
2. **Title.** If labels aren't set (the MCP can't add them; see setup), list `getConfluencePageDescendants` for the root and match the exact titles above among its direct children.
3. Not found → the project isn't set up. Tell the person to run `setup-project-brain`.

Per-item pages (ADRs, specs, questionnaires) are the children of their container page. Never search outside the root for things to write; reading elsewhere in the space is fine (use `searchConfluenceUsingCql` with `space = <key>`).

Read `Brain config` first on every session. It holds the Jira project key, ticket hierarchy and triage label names.

## 3. Read

Use `getConfluencePage` with `contentFormat: "markdown"`. Keep the body you read as `base`. Reads do **not** return a version number, so `base` is how you detect changes.

## 4. Write (optimistic locking)

The MCP's update call takes no version argument, and reads show no version, so compare content:

1. Read the page; keep its body as `base`.
2. Build the new body from `base` plus your change.
3. **Immediately before saving**, read the page again. If its body differs from `base`, someone else edited it: merge their changes with yours (keep both; if the same text conflicts, ask the person), and treat the new body as `base`.
4. Save with `updateConfluencePage` (`contentFormat: "markdown"`, a short `versionMessage` such as "Glossary: added Customer"). The response carries the new version number.
5. If the version number returned is more than one above what the previous save or create returned, someone saved in between: re-read and repair if their changes were lost.

Markdown is converted to Confluence's format on save, so the body you read back can differ in whitespace from what you wrote. Compare against a fresh read, never against your own draft.

New pages: `createConfluencePage` with `parentId` set to the container (or root, for the five fixed pages), `spaceId` from step 1, `contentFormat: "markdown"`. Publish directly; version history is the undo.

### Queue writes in an interactive session, flush once

Each read, merge and save is slow. In an interactive session (a grilling, for example), don't write between rounds of questions. Read what you need once at the start, then keep the changes in context as a **queue**: the final text of each changed row or section, and the title and full body of each new page. Check new input against what you read plus the queue, so something settled earlier in the session counts as settled.

Flush the queue once, when the calling skill says the session is finished or the person says they're stopping or leaving:

1. Show the queue as one short list. Let the person correct or drop items.
2. For each page being edited, read it again, merge **all** its queued changes into one body, and save once, following steps 1 to 5 above. Keep other people's edits.
3. For new pages that are numbered (decisions), read the container's children at flush time, find the highest number, and number upwards from there.
4. Report what was written, with links. Write nothing if the queue is empty.

If the session may end abruptly, the queue is lost, so offer to flush as soon as the person signals they're done. A skill can opt out of queuing when a write must land immediately.

## 5. Boundary rules (always)

- **Write only under the root page.** Read anywhere in the space.
- **Never move, rename or delete** a page a person created by hand. Don't pass `parentId` or `title` to an update unless you created that page this session.
- **Never delete anything.** To retire a page, prepend `> **Superseded** by [<new title>](<url>)` to its body. Keep its title and place in the tree. Only do this to pages you created.
- Never write personal output (notes, summaries of the chat) to Confluence.

## 6. Jira

Use the Jira key, hierarchy and label names from `Brain config`. Create issues with `createJiraIssue`, link with `createIssueLink`, and label with the issue's `labels` field. Add a link to the spec page in each issue's description. Check the project's issue types with `getJiraProjectIssueTypesMetadata` before creating, and use only types the project has.

## Content format

Markdown only. No live Jira macros. Jira references on a spec page are a static list of links.

## Known limits of the Atlassian MCP

- No tool to add labels to a Confluence page, so label lookup works only on pages labelled by hand or by another route. Title lookup is the fallback.
- No version argument on page update, and reads return no version number, hence the content comparison in step 4.
- CQL search lags: pages created seconds ago may be missing from `ancestor` and `parent` results for a short while. Don't conclude a page is missing straight after creating it; use the page IDs you were given.
