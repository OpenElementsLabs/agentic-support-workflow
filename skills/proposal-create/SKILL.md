---
name: proposal-create
license: Apache-2.0
metadata:
  source: https://github.com/open-elements/claude-base
  author: Open Elements
description: Capture a feature idea from a non-technical stakeholder as a structured, plain-language proposal that an engineer can later turn into a spec. Conducts a jargon-free interview about the problem, the people affected, the desired outcome, and concrete examples, and deliberately parks every technical decision in an "Open questions for engineering" section instead of answering it. Produces docs/proposals/<id>-<slug>.md. Use this skill when a product owner, business stakeholder, customer, or other non-engineer wants to describe, request, or define a feature before it is designed — for phrasings like "I want a feature that…", "can we add…", "the customer needs…", "write up a feature request", "describe a proposal", "capture this feature idea", or when someone without a technical background needs to hand a well-prepared feature definition to an engineer. This is the non-technical rung that precedes /spec-create; for the technical design itself, use /spec-create.
argument-hint: [the feature idea or request to capture]
---

# Create Feature Proposal

Turn a non-technical stakeholder's feature idea into a structured, plain-language **proposal** that an engineer can pick up and turn into a spec. The output is `docs/proposals/<id>-<slug>.md`.

This skill sits one rung below `/spec-create` in the spec-driven pipeline: a stakeholder describes *what they want and why* in business terms here, then an engineer forms it into a technical `design.md` + `behaviors.md` via `/spec-create`. Before starting, skim `../_workflow-shared/spec-driven-development.md` for how proposals relate to specs and how they are promoted.

## Audience and tone

Assume the author is **not an engineer**. This changes everything about how you run the session:

- **No jargon.** Never ask about APIs, data models, endpoints, schemas, frameworks, or performance budgets. Ask about people, problems, and outcomes.
- **Curious and encouraging**, not interrogating. This is the stakeholder's idea — help them express it clearly, don't test them.
- **You do not make technical decisions here.** When a request hides an engineering choice ("it should be instant", "sync it with our CRM", "only admins can see it"), do **not** resolve it. Note it in *Open questions for engineering* so the engineer decides later. Resolving it now would guess on the stakeholder's behalf and rob the engineering conversation of its purpose.

## Instructions

### 1. Understand the idea

Start from what the stakeholder gives you (a sentence, a paragraph, a complaint, a customer request). If a `docs/vision.md` exists, read it so you can link personas and align with the product direction rather than re-asking what is already known.

Reflect the idea back in 1–2 plain sentences to confirm you understood it, then explore it conversationally. Ask one or two questions at a time — never a form-style questionnaire. Cover, in business language:

- **The problem** — What is hard, missing, or annoying today? How do people cope right now?
- **Who it's for** — Which people or roles feel this? Who else is affected (including anyone who might be affected *negatively*)?
- **The desired outcome** — What should be possible afterwards that isn't today? How would the stakeholder know it worked?
- **Concrete examples** — Walk through real situations: "when I do X, I want Y to happen." These plain-language examples become the seed for the spec's behavioral scenarios later, so gather several, including what should happen when things go wrong or are empty/late/duplicated.
- **Constraints & context they know about** — Deadlines, rules/regulations, existing tools it must fit with, things that must *not* change.
- **What's explicitly out** — What they are *not* asking for. This becomes the spec's non-goals and prevents scope creep.

### 2. Clarify gently (optional grill)

Once you have a rough picture, offer a light stress-test — the business-language cousin of `/grill-me`:

> "Want me to poke a few holes in this before we write it up? I'll only ask about the problem and the people — nothing technical — to make sure we haven't missed anyone or any edge case."

If the stakeholder agrees, ask focused questions about **product and scope only**: who is left out, what happens in the awkward cases, how success is measured, whether this is really the problem worth solving. Keep it gentle and non-technical. If they'd rather not, skip straight to writing.

Whenever a technical decision surfaces during this step, capture it under *Open questions for engineering* — do not answer it.

### 3. Create the proposal

Determine the next sequential ID by reading `docs/proposals/INDEX.md`. If it does not exist, create it with the header below and start at `001`; otherwise increment from the highest existing ID.

Write `docs/proposals/<id>-<slug>.md`, where `<slug>` is a 3–4 word kebab-case description (e.g. `001-export-my-data`). Use this structure — include only the sections that apply, and keep it in plain language throughout:

```markdown
# Proposal: <Title>

- **Status:** draft
- **Author:** <stakeholder name/role>
- **Date:** <YYYY-MM-DD>
- **Related vision:** <link to docs/vision.md persona/feature, or — >

## Problem

<What is hard, missing, or annoying today, and how people cope now.>

## Who it's for

<The people/roles affected, including anyone affected negatively.>

## Desired outcome

<What should be possible afterwards, and how the stakeholder would know it worked.>

## Examples

- When <situation>, I want <outcome>.
- When <situation that could go wrong>, I want <outcome>.
- ...

## Constraints & context

<Deadlines, rules, existing tools it must fit, things that must not change.>

## Out of scope

<What is explicitly not being asked for.>

## Open questions for engineering

<Every technical decision that surfaced but was deliberately NOT answered here.
Each is a question an engineer must resolve when forming the spec.>

- <e.g. "How fresh must the data be — live, or is hourly enough?">
- <e.g. "Which system is the source of truth for the customer list?">
```

All proposals are written in **English**, regardless of the conversation language (same rule as specs).

### 4. Record it in the index

Add a row to `docs/proposals/INDEX.md`:

```markdown
# Proposal Index

| ID  | Proposal | Title | Status | Promoted to spec |
|-----|----------|-------|--------|------------------|
| 001 | 001-export-my-data | Export my data | ready for engineering | — |
```

Status values:
- `draft` — still being written or clarified with the stakeholder
- `ready for engineering` — complete enough to hand to an engineer for `/spec-create`
- `promoted` — an engineer has turned it into a spec (record the spec ID in *Promoted to spec*)

Ask the stakeholder whether the proposal is still a `draft` or `ready for engineering`, and set the status accordingly.

### 5. Summary and handoff

Present the result:

- Link to the created proposal
- The count of examples and of open engineering questions gathered
- Explain the handoff clearly: **"When an engineer is ready, they run `/spec-create` on this proposal. It will walk through the open engineering questions with them and turn your examples into a technical spec — you don't need to do anything technical yourself."**

Do **not** create a spec, GitHub issue, branch, or any code here. A proposal is the input an engineer works from, not an implementation.
