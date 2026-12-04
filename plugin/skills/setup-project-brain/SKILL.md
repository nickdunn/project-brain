---
name: setup-project-brain
description: Set up a Project Brain under an existing Confluence page. Creates the config, glossary, decisions, specs and questionnaires pages and records the Jira project and ticket hierarchy. Anyone can run it.
---

# Set up a Project Brain

Turn one existing Confluence page into a project brain. Follow [confluence-store](../confluence-store/SKILL.md) for every read and write.

## Process

1. **Get the root page URL.** Ask for it if not given. Read the page with `getConfluencePage`. Confirm with the person: "I'll create five pages under *<title>* in the *<space>* space. OK?"

2. **Check for an existing brain.** List the root's children. If any of the five titles below already exist, don't recreate them: report what's there and fill only gaps. Never rename or move existing pages.

3. **Ask for the Jira settings** (one exchange, with defaults):
   - Jira project key (list options with `getVisibleJiraProjects`).
   - Ticket hierarchy. Default: **Spec = Epic, slices = Story**. Verify those issue types exist in the project (`getJiraProjectIssueTypesMetadata`); if not, ask what to use.
   - Triage label names. Default: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`.

4. **Create the five child pages** under the root, in HTML (the bodies below are shown as markdown for readability; see the store's content format):

   | Title | Role | Starting body |
   |---|---|---|
   | Brain config | `brain-config` | The config table below |
   | Glossary | `brain-glossary` | A one-line purpose, then an empty table: `\| Term \| Definition \| Avoid \|` |
   | Decisions | `brain-adr` | A one-line purpose and "One child page per decision." |
   | Specs | `brain-spec` | A one-line purpose and "One child page per spec." |
   | Questionnaires | `brain-questionnaire` | A one-line purpose and "One child page per questionnaire." |

   Config page body:

   ```
   # Brain config
   | Setting | Value |
   |---|---|
   | Jira project key | <KEY> |
   | Spec issue type | Epic |
   | Slice issue type | Story |
   | Triage labels | needs-triage, needs-info, ready-for-agent, ready-for-human, wontfix |
   | Glossary page ID | <id> |
   | Decisions page ID | <id> |
   | Specs page ID | <id> |
   | Questionnaires page ID | <id> |
   ```

   Create Config last so it can list the other pages' IDs. The IDs let the store find pages without labels.

5. **Labels.** The Atlassian MCP can't add labels. Tell the person: "Optional: add the labels `brain-config`, `brain-glossary`, `brain-adr`, `brain-spec`, `brain-questionnaire` (and `project-brain-root` on the root) to those pages by hand. The brain works without them."

6. **Report** the five page links, and remind the person that repos can opt in by adding `Project brain: <root URL>` to `docs/agents/domain.md`.
