---
name: to-questionnaire
description: Turn a decision you can't fully answer into a questionnaire page on Confluence for someone else to fill in.
disable-model-invocation: true
upstream-base: mattpocock/skills@e4d08bbd9e963d9c2ffabefe892a6b2e7f3d1ed1 skills/productivity/to-questionnaire
---

Turn something the person can't answer alone into a **questionnaire**: a Confluence page the recipient fills in directly on the page, async or together in a meeting. The recipient holds knowledge the person lacks; the questionnaire pulls it out.

Load [confluence-store](../confluence-store/SKILL.md) first.

**Grill the send, not the subject.** Interview the person only about the _send_, which they can always answer. The questions then target the **gap** between what the recipient knows and what the person needs.

1. **Who is it going to?** Ask, in one exchange, the recipient's role, expertise and relationship to the person. This fixes tone and how much context to carry. Done when you know who the recipient is and what they know that the person doesn't.

2. **What do you need back?** Ask, in one exchange, the specific decisions or facts needed. Done when you have a concrete list of what the person must walk away able to decide.

3. **Write the questionnaire.** Draft questions aimed at the gap, following the structure below. Create a child page under the **Questionnaires** page, titled `<topic> questionnaire`, and report its link. Tell the person to share the page link with the recipient (the recipient needs Confluence access and edit rights to answer on the page). Done when the page exists and every item named in step 2 is covered.

## Page structure

Order questions most-important-first, since async may only get one pass; group under `##` headings by theme once there are more than a handful. Each question is one idea, with an empty quoted line beneath it for the answer.

<questionnaire-template>

# <Questionnaire title>

**Purpose:** why this exists and the decision riding on it.

**From:** <the person>, **To:** <the recipient>, **How your answers will be used:** <where they go>

## Context

One paragraph orienting a recipient who wasn't in the person's head.

## How to answer

Type your answer under each question, in the quoted line. Deadline and rough effort. Partial answers and "I don't know" are useful: flag what you're unsure of rather than skipping it.

## <Theme heading>

### <Question, one idea, never compound>

_Why this matters: only where the question could be misread or invite a throwaway answer._

>

## Anything else?

Anything we didn't ask that we should know?

</questionnaire-template>
