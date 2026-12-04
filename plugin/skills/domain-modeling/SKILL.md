---
name: domain-modeling
description: Build and sharpen a project's domain model on its Confluence brain. Use when discussing product terminology, editing the glossary, or recording or editing a decision (ADR).
upstream-base: mattpocock/skills@e4d08bbd9e963d9c2ffabefe892a6b2e7f3d1ed1 skills/engineering/domain-modeling
---

# Domain Modeling

Actively build and sharpen the project's domain model as you discuss it: challenge terms, invent edge-case scenarios, and write the glossary and decisions down the moment they crystallise. Merely *reading* the glossary for vocabulary is not this skill; this skill is for when you're changing the model.

Before writing anything, load [confluence-store](../confluence-store/SKILL.md). The glossary and decisions live on Confluence, not in files.

## Where things live

- **Glossary page**: one page, a table of terms. Format: [GLOSSARY-FORMAT.md](./GLOSSARY-FORMAT.md).
- **Decisions page**: one child page per decision (ADR). Format: [ADR-FORMAT.md](./ADR-FORMAT.md).

Read the glossary at the start of the session so you can challenge against it.

## During the session

### Challenge against the glossary

When the person uses a term that conflicts with the glossary, call it out immediately. "The glossary defines 'cancellation' as X, but you seem to mean Y. Which is it?"

### Sharpen fuzzy language

When terms are vague or overloaded, propose a precise canonical term. "You're saying 'account': do you mean the Customer or the User?"

### Discuss concrete scenarios

Stress-test relationships with specific scenarios that probe edge cases and force precision about boundaries.

### Update the glossary inline

When a term is resolved, update the Glossary page right then (read, merge, save, per the store). Don't batch. Keep it free of implementation detail: it is a glossary, not a spec or scratch pad.

### Offer decisions sparingly

Only offer a decision page when all three are true:

1. **Hard to reverse**: changing your mind later is costly.
2. **Surprising without context**: a future reader would wonder why.
3. **The result of a real trade-off**: there were genuine alternatives.

If any is missing, skip it. When it's a go, create a child page under Decisions, numbered one higher than the highest existing number.

### Technical decisions

Domain and product knowledge lives here. Purely technical ADRs belong in the code repository, not on Confluence; if one comes up, say so and don't write it.
