# Project Brain

A Claude plugin that takes requirements from **discovery → specs → tickets** with a Confluence page tree as the shared source of truth and Jira for tickets. Adapted from [mattpocock/skills](https://github.com/mattpocock/skills) (MIT) for people who don't use git.

## Install (Claude Desktop)

Add this folder's marketplace, then install `project-brain`. Connect **Atlassian Rovo** in your Claude connectors and sign in; edits are then attributed to you.

## Use

1. Make a Confluence page to be the project root. Run `/project-brain:setup-project-brain` and paste its URL.
2. Paste the root URL at the start of any later session.
3. Discovery: `/project-brain:grill-with-docs`, `/project-brain:to-questionnaire`
4. Specs: `/project-brain:to-spec`
5. Tickets: `/project-brain:to-tickets`

## Skills

| Skill | Origin |
|---|---|
| `setup-project-brain`, `confluence-store` | New |
| `grill-with-docs`, `grilling` | Upstream, unchanged |
| `domain-modeling`, `to-questionnaire`, `to-spec`, `to-tickets` | Forked: write to Confluence/Jira |

## Maintenance (Q25)

One named engineer owns this plugin and merges upstream changes into the four forks monthly. Each forked `SKILL.md` records the upstream commit it was based on in its `upstream-base:` line. Update that line after each merge.

## Status

`0.1.0`. Tested against a sandbox root page (2026-12-04): setup, page creation and update work. Pages are written as HTML, so specs can use status lozenges, panels, a table of contents and expands. Findings:

- Markdown bodies are accepted and converted cleanly, tables included, but lose status lozenges, panels and macros, so the store now writes HTML.
- HTML bodies with status lozenges, panels, task lists, smart links and expands were accepted on create and update. A table of contents macro and the rendered look still need checking in Confluence.
- The Rovo MCP has no add-label tool, so lookup uses the page IDs on Brain config, then titles.
- Reads return no version number and updates take none, so the store compares page content before saving. Create and update responses do return the new version.
- CQL search lags for a short while after pages are created.

Not yet tested: Jira issue creation and links, `to-spec`, `to-tickets`, two people editing at once.
