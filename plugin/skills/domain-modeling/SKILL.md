---
name: domain-modeling
description: Build and sharpen a project's domain model in its project brain. Use when discussing product terminology, editing the glossary, or recording or editing a decision (ADR).
upstream-base: mattpocock/skills@e4d08bbd9e963d9c2ffabefe892a6b2e7f3d1ed1 skills/engineering/domain-modeling
---

# Domain Modeling

Actively build and sharpen the project's domain model as you discuss it: challenge terms, invent edge-case scenarios, and note the glossary changes and decisions the moment they crystallise. Writes to the store are slow, so queue them and flush once at the end (see [Write back at the end](#write-back-at-the-end)). Merely *reading* the glossary for vocabulary is not this skill; this skill is for when you're changing the model.

Before writing anything, load [confluence-store](../confluence-store/SKILL.md). The glossary and decisions live in the brain, not in files.

## Where things live

- **Glossary page**: one page, a table of terms. Format: [GLOSSARY-FORMAT.md](./GLOSSARY-FORMAT.md).
- **Decisions page**: one child page per decision (ADR). Format: [ADR-FORMAT.md](./ADR-FORMAT.md).

Read the glossary once at the start of the session so you can challenge against it. Keep that body as `base`.

## During the session

### Challenge against the glossary

When the person uses a term that conflicts with the glossary, call it out immediately. "The glossary defines 'cancellation' as X, but you seem to mean Y. Which is it?"

### Sharpen fuzzy language

When terms are vague or overloaded, propose a precise canonical term. "You're saying 'account': do you mean the Customer or the User?"

### Discuss concrete scenarios

Stress-test relationships with specific scenarios that probe edge cases and force precision about boundaries.

### Queue glossary changes

When a term is resolved, add it to the store's write queue as the final row text (new, amended or removed). Don't write yet. Say in one line what you've queued so the person can correct it, then go straight to the next question.

Challenge against the glossary you read **plus** the queue. Keep rows free of implementation detail: it is a glossary, not a spec or scratch pad.

### Offer decisions sparingly

Only offer a decision page when all three are true:

1. **Hard to reverse**: changing your mind later is costly.
2. **Surprising without context**: a future reader would wonder why.
3. **The result of a real trade-off**: there were genuine alternatives.

If any is missing, skip it. When it's a go, queue the decision as a new page (title and full ADR text), and don't create it yet.

### Technical decisions

Domain and product knowledge lives here. Purely technical ADRs belong in the code repository, not in the brain; if one comes up, say so and don't write it.

## Write back at the end

Flush the store's write queue once, when the grilling is finished: the person says they're done, or the open questions have run out. If the person says they're stopping or leaving, offer to flush before they go. Don't flush between rounds of questions.

The queued glossary rows go into the Glossary page in one edit, and each queued decision becomes a child page of Decisions, numbered one higher than the highest existing number. The store describes how.
