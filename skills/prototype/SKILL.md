---
name: prototype
license: Apache-2.0
metadata:
  source: https://github.com/open-elements/claude-base
  author: Open Elements
description: Build throwaway code that answers one specific design question that talking cannot settle — either "does this logic / state model feel right?" (produces a single self-contained, shareable HTML file with a labelled state panel, free-play buttons and guided walkthrough tabs) or "what should this look like?" (produces several structurally different UI variants on one route, switchable via a floating bar and a ?variant= URL param). Use when a behavior or design question is genuinely unresolved and discussion keeps circling: a state machine whose edge cases nobody can hold in their head, ambiguous transitions, a screen nobody can picture, competing layout ideas that need to be seen side by side. Triggers on "prototype this", "build a throwaway", "spike this", "mock this up", "let me click through it", "I need to see it before I decide", "show me three versions", "I can't decide until I play with it". The prototype is committed to a prototype/<name> branch out of main and never merged; only the answer lands in main. Do NOT use this skill when the design is already settled and the work is simply to be built — go to /spec-implement or /spec-flow per ticket — and do not use it to prototype a whole application or to build a sales demo.
argument-hint: [the design question to settle, or the thing to prototype]
---

# Prototype

Write throwaway code that answers **one question**: does this state model feel right, or what should this screen look like. The question comes first and decides the shape of everything that follows — a prototype that answers the wrong question is pure waste, however good it looks.

**Throwaway is a constraint on how the code is written, not a promise to destroy it.** No tests, no error handling beyond what makes it run, no abstractions, no persistence — none of that helps you learn the one thing you are trying to learn. What survives is the answer, folded into the real code, and the prototype itself, parked on a branch out of `main` as the evidence the answer came from.

## When to reach for this

Reach for it the moment you hit a question you cannot settle by talking. Grilling sessions balloon on exactly these questions: the agent rephrases, the user guesses, and the scope grows to fill the uncertainty. Stop grilling, build the throwaway version, look at it, then answer in one line.

**Do not run this skill when:**

- **The design is settled and the work is just to be built.** `prototype` is a generic, appealing word that reads like "the obvious next step" once tickets exist. If you already know what to build, the next step is `/spec-implement` or `/spec-flow`, per ticket.
- **The question is "what is the whole application?"** A prototype here is scoped to one question, and that is not one. A full-app prototype has no natural stopping point, so it becomes the production app by momentum — the cleanup pass never happens and code written under prototype rules ends up in front of users. If a sales demo is needed, build it deliberately as a demo and say plainly that none of it is production.
- **The question is grillable.** If it can be resolved by asking sharper questions, run `/grill-me` instead — it is cheaper and faster.

If the request falls into one of these, say so in one sentence, name the skill that actually fits, and stop.

## Instructions

### 1. Pin the question

Before any code, write the question as **one sentence with a verdict shape** — something a run of the prototype can answer yes/no/this-one to.

- Good: "Can a booking reach `cancelled` from `pending_payment` without releasing the seat hold?"
- Good: "Which layout lets a dispatcher see the truck, the delay and the next stop without scrolling?"
- Bad: "Prototype the booking flow." (no verdict, no end)

Confirm the sentence with the user. It is written at the top of the demo, not just held in your head. If the question turns out to be three questions, split it and prototype the blocking one.

### 2. Pick the branch

The question picks the branch, and the branches produce very different artifacts:

| The question | Build |
|---|---|
| Does this logic / state model feel right? | **One self-contained HTML file** (step 3a) |
| What should this look like? | **Structurally different UI variants on one route** (step 3b) |

If both are open, do the logic branch first — a layout judged against a state model that turns out to be wrong is wasted twice.

### 3a. Logic branch — one shareable HTML file

A **single self-contained page**: no build, no server, no dependencies, opened by double-clicking. Anyone can drive it — the designer, the PM, the domain expert whose opinion the prototype actually needs — and it survives being emailed.

The file has four parts:

1. **The question**, printed at the top of the page.
2. **A pure logic module** — a reducer, a state machine, or a set of functions, kept completely clean of the DOM. This is the part that lifts straight into the real code once validated, so write it the way the real code would want it.
3. **A labelled state panel** that re-renders the *full* state after every action. No hidden state, no "trust me". Label everything in **domain language** (`seat hold: released`, not `flag2: false`).
4. **Free-play buttons** for poking at the model in any order, plus **tabbed guided walkthroughs** — one scenario per tab, with the ordered buttons to press listed underneath it.

Skeleton (adapt names to the domain; keep it this plain):

```html
<!doctype html>
<meta charset="utf-8" />
<title>Prototype: <question in 3 words></title>
<style>/* just enough CSS to read it: monospace state panel, tabs, buttons */</style>
<h1>Question: <the one-sentence question from step 1></h1>

<script>
  // ---- pure logic: no DOM in here, lifts into the real code ----
  const initialState = { /* domain fields, domain names */ };
  const actions = {
    requestBooking: (s, payload) => ({ ...s, /* ... */ }),
    payment_failed:  (s) => ({ ...s, /* ... */ }),
  };
</script>

<section id="state"><!-- full state, re-rendered after every action --></section>
<section id="freeplay"><!-- one button per action, always visible --></section>
<section id="walkthroughs">
  <!-- tab per scenario; under each tab the ordered buttons to press -->
</section>

<script>
  // ---- glue: dispatch, render state panel, wire tabs. Deliberately dumb. ----
</script>
```

Also print a running **action log** (`requestBooking → paid → cancel`) so a tester can describe what they did without remembering it.

### 3b. Look branch — variants on one route

Build **several radically different variants of one screen**, switchable from a floating bottom bar and a `?variant=` URL parameter.

- **Variants must disagree about structure**, not colour. Three tweaked card grids is wallpaper, not a prototype. Disagree about layout, information hierarchy, and what is shown at all: sidebar vs. top bar, table vs. cards, one dense screen vs. a drill-down.
- **Render inside the real page wherever possible**, against real data and real density. A variant judged in a vacuum always looks fine; the same variant with 200 rows and a 60-character customer name often does not.
- Three is usually the right number. Two reads as a coin flip; five is a survey nobody finishes.
- The question is printed on every variant, and each variant is named for its *idea* (`B — timeline-first`), not lettered by accident.

### 4. Keep it throwaway while you build

Hard constraints for both branches:

- State in memory. No database, no file writes, no persistence.
- No tests, no error handling beyond what makes it run, no abstractions, no config, no auth.
- No generalising for a case you might want later.
- Zero setup to run: double-click the file, or one command that already exists in the project.
- Full state visible after every step.

**The moment you find yourself hardening one — adding a test, wiring the real database, generalising — you have stopped prototyping.** Say so and stop; that is the signal to land the answer and go to `/spec-create` or `/spec-implement`.

Build the prototype in its own directory (`prototypes/<name>/`) and, where the session supports it, in its own session or git worktree — a prototype generates a lot of context that the thread which asked the question does not want. Bring back only the answer.

### 5. Drive it and get the reaction

Run it, or hand it over and let someone else run it. Walk the guided scenarios yourself first so the tabs are known to work.

The reactions worth waiting for are **"wait, that shouldn't be possible"** and **"huh, I assumed X"**. Those are bugs in the idea, which is the entire point — capture them verbatim, they are the finding. For the look branch, the useful feedback is compositional: *"the header from B with the sidebar from C"*.

Answer in **one sitting**. If the prototype is still growing a day later, the question was too big — split it and rerun.

### 6. Land the answer, park the evidence

A finished prototype leaves two things, and they go to different places.

**The answer** — the verdict plus the question it settled, in one or two lines — is captured durably in `main`:

- If the question came out of a spec → into that spec's `design.md` (as the decision, plus a `Prototype evidence: prototype/<name>` pointer). If the spec is already `done`, it is frozen — the divergence belongs in its Drift Log via `/spec-review`, not in an edit.
- If the decision is architecturally significant → `/adr-create`, with the prototype branch cited as the evidence.
- If there is a GitHub issue → comment the verdict and the branch pointer on it (`gh issue comment`).
- If none of the above exists yet → `/todo-capture`, so the answer is not only in a chat log.

**The prototype** is the runnable evidence and is **not deleted** — but it does not belong in `main` either; there is nothing there to maintain and it rots fast. Commit it to a throwaway branch off `main`:

```bash
git checkout main && git checkout -b prototype/<name>
git add prototypes/<name> && git commit -m "prototype(<name>): <the question> — <the verdict>"
git push -u origin prototype/<name>
```

Rules for that branch: **never merged, no pull request, never rebased onto later work.** Its commit message carries the question and the verdict. Leave a context pointer to it on the implementation issue so whoever picks the work up next can re-run it.

Main stays clean; the exploration stays findable.

### 7. Summary

Report back with:

- The question, in the one sentence from step 1.
- The verdict, in one line.
- The surprises — every "that shouldn't be possible" the run produced.
- Where the answer landed (spec / ADR / issue / TODO) and the branch that holds the evidence.
- The next step: `/spec-create` if the validated model now needs a spec, `/spec-implement` if a spec already exists.

Where the prototype produced a decision-rich artifact — a validated reducer, a state table, a chosen layout — hand that snippet to `/spec-create` directly instead of describing it in prose. It is more precise than any paraphrase.

## It's working if

- You can say in one sentence what question the prototype exists to answer, and it is written at the top of the demo.
- Someone who does not read code can drive the logic demo: open the file, press the buttons in a walkthrough tab, and describe what they see in their own words.
- Someone says *"wait, that shouldn't be possible"* or *"huh, I assumed X"*.
- The UI variants disagree about layout and information hierarchy, not colour and copy, and the feedback is *"the header from B with the sidebar from C"*.
- It is answered in one sitting.
- When it is over, `main` contains the decision and none of the prototype, and the implementation issue points at the branch that still holds it.

## Where it fits

`prototype` is a reach-for-it-anytime standalone: drop into it to settle one design question, then drop back out.

- **Upstream:** `/grill-me` answers grillable questions; the ungrillable ones come here instead, and the one-line answer goes back into the interview.
- **Downstream:** a validated state model or UI direction is settled input for `/spec-create`, which can inline the prototype's artifact rather than describing it. Architecturally significant verdicts go to `/adr-create`.
- **Not a substitute for:** `/spec-implement` and `/spec-flow`. Once the question is answered, building is their job.

On cost: this can be the fastest possible way to burn tokens if you prototype questions you could have answered by talking, or let one prototype sprawl across a whole feature. The comparison that matters is not tokens against zero — it is tokens against building the wrong state model and finding out after it has production callers. Keep the question narrow and the run short.
