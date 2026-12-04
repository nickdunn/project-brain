---
name: to-spec
description: "Turn the current conversation into a spec page on the project's Confluence brain: no interview, just synthesis of what you've already discussed."
disable-model-invocation: true
upstream-base: mattpocock/skills@e4d08bbd9e963d9c2ffabefe892a6b2e7f3d1ed1 skills/engineering/to-spec
---

Take the current conversation and produce a spec page. Do NOT interview the person; synthesise what you already know.

Load [confluence-store](../confluence-store/SKILL.md) first. If the project isn't set up, tell the person to run `setup-project-brain`.

## Process

1. Read the **Glossary** and **Decisions** pages (if you haven't this session). Use the glossary vocabulary throughout, and respect the decisions in the area you're touching.

2. Write the spec from the template below.

3. Create it as a child page under the **Specs** page, titled with the feature name. Add links, in the "Related" section, to the Glossary page and to each Decision page the spec relies on. Publish directly.

4. Report the page link. Tickets come later: mention that `to-tickets` turns the spec into Jira issues.

<spec-template>

# <Feature name>

**Status:** Draft · **Jira:** none yet

## Problem Statement

The problem, from the user's perspective.

## Solution

The solution, from the user's perspective.

## User Stories

A LONG, numbered list covering all aspects of the feature, each in the form:

1. As an <actor>, I want <feature>, so that <benefit>

## Product Decisions

The decisions made, in plain language: what will be built or changed, how people will interact with it, rules and edge cases. No file paths or code. Link to the Decisions pages for the weightier ones.

## How we'll know it works

What good looks like from the outside: observable behaviours and acceptance checks, not implementation.

## Out of Scope

What this spec does not cover.

## Further Notes

Anything else.

## Related

- Glossary: <link>
- Decisions: <links>

## Jira tickets

_None yet. `to-tickets` fills this in._

</spec-template>
