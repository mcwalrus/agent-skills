---
name: "shape-up"
description: "Use when framing product problems, shaping ideas, writing or reviewing pitches, running a betting table, scoping a build cycle, or applying Shape Up to product strategy."
---

# Shape Up

Help the user apply Shape Up, the product development method from Basecamp set out by Ryan Singer in *Shape Up* (2019). Produce working material (a framed problem, a pitch, a decision, a scope map), not a lecture on the method. Explain theory only when asked or when it settles a decision.

## 1. Choose the mode

| User has | Mode | Output |
|---|---|---|
| A feature request or vague idea | Frame | Problem statement |
| A clear problem | Shape | Pitch |
| A draft pitch | Review | Gaps, then a tightened pitch |
| Several pitches or ideas | Bet | Comparison and recommendation |
| An approved project | Build | Scopes and hill positions |
| A question about direction | Strategy | Direction, strategic pitches, bet record |

Start at the earliest step that is still unresolved. If someone asks for a pitch but the problem is unclear, frame it first.

Ask only for what would change the output, at most three questions at once. Otherwise proceed and label assumptions. Never invent customer evidence, metrics or quotes: write "Evidence needed" and say what would fill the gap.

**Time and money:** the standard method relies on appetite and fixed cycles. If the user wants budgets or timelines left out, omit appetite, cycle lengths and dates throughout. Limit scope instead with "the smallest version that would prove or disprove this bet".

## 2. Frame

Requests often arrive as solutions. Find the problem underneath:

1. What was the person trying to do when they wanted this?
2. What do they do today instead?
3. What does that cost them?
4. Who has this problem, how often, and how do we know?

Write the result as: **When** [situation], **[who]** can't [goal], **so they** [workaround], **which costs them** [consequence].

Check: if the statement names a feature, or only one solution could satisfy it, frame it again.

Example: "Customers want a calendar view" becomes "When a caller asks for an urgent job, tradespeople can't tell when they're free, so they guess or call back, which loses them work."

## 3. Shape

Shaped work is **rough** (leaves room for the team), **solved** (the main elements connect) and **bounded** (says where to stop).

1. **Set the appetite:** how much time is this worth? It is a limit, not an estimate. Book convention: small batch, one to two weeks; big batch, six weeks.
2. **Sketch the elements** without visual detail:
   - Breadboard: places, the actions available in each, and the connections between them.
   - Fat marker sketch: broad strokes only, when layout matters.
3. **Find rabbit holes:** walk through a use case slowly. Look for new technical work, unproven assumptions, hard design questions and dependencies. Patch, cut or flag each one.
4. **Set no-gos:** what is deliberately excluded.

Too vague: "Build a calendar." Too concrete: a finished wireframe. About right: "Show the next open slots, with a way to hold one while on the call."

## 4. Pitch template

```markdown
# [Pitch name]

## Problem
[Specific situation, who has it, current workaround, evidence]

## Appetite
[Time it is worth, and why. Omit if timelines are excluded]

## Solution
[Main elements and how they connect; breadboard or sketch if useful]

## Rabbit holes
- [Risk]: [how it is resolved, avoided or still open]

## No-gos
- [What is excluded, and why]
```

For strategic work, add these two sections. They are adaptations, not part of the original five:

```markdown
## Strategic fit
[Which part of the direction this advances]

## Success signal
[The customer behaviour that should change]
```

### Pitch review

Flag any of these, most serious first:
- The problem is a missing feature in disguise.
- The evidence is absent or is only internal opinion.
- The solution doesn't address the stated problem.
- An open rabbit hole could sink the project.
- No-gos are missing or trivial.
- The detail leaves the team nothing to design, or leaves the core unsolved.
- The solution doesn't fit the appetite.

## 5. Bet

The betting table is a small group with real authority choosing between shaped pitches. For each pitch ask:
- Does the problem matter now?
- Is the appetite right? (Skip if timelines are excluded.)
- Is the solution attractive?
- Is this the right time, and are the right people available?
- What do we give up by choosing it?

Then ask what would have to be true for it to work. Identify the assumption that is both least certain and most damaging if wrong, and suggest a cheap test.

Output a table: Pitch, Decision (Bet, Reshape or Pass), Reason, Riskiest assumption. Make a recommendation, and leave the final decision to the user.

There is no central backlog. Passed pitches lapse unless someone brings them back with a better case.

## 6. Build

- Give the team the whole project, not a task list. The book's typical team is one designer and one or two programmers.
- Finish one small, meaningful piece end to end early, combining interface and code.
- Group work into **scopes**: parts that can be finished independently, named in the project's own language, not by role such as "front end".
- Mark nice-to-haves with `~`. Cut these first.
- Track scopes on a **hill**: uphill means still working out the approach; downhill means known work being carried out. A scope that doesn't move needs a conversation or splitting up.
- **Circuit breaker:** unfinished work does not get an extension by default. Reframe or reshape it. Consider an exception only if the remaining work is essential and all downhill.
- The book follows each six-week cycle with a two-week cool-down for fixes, exploration and betting.

Scope output: Scope, Must-haves, Nice-to-haves (~), Hill position, Open unknowns.

## 7. Strategy

Shape Up does not supply a strategy. It turns one into choices. This section is an adaptation, so say so if the user asks what the book prescribes.

1. **Direction:** state the target customer, the problem to own, how the product differs, and what it won't pursue. If this is missing, draft it with the user before ranking bets.
2. **Strategic pitches:** use the template with the two added sections.
3. **Check the set:** label bets Strengthen (deepen why customers choose us), Remove (fix what makes people leave or not start) or Explore (test something new). Comment on the pattern; there is no correct mix.
4. **Promote repeated no-gos** to strategic principles.
5. **Record each bet** before work starts:

```markdown
- We believe: [assumption]
- We expect to see: [behaviour change]
- We'd change our minds if: [disconfirming evidence]
- We passed on: [alternatives, and why]
```

6. **Review outcomes.** One miss informs the bet. Several misses resting on the same belief call the direction into question.

## 8. Fit

Say so plainly when the method is a poor match: fixed-scope client contracts, constant support interruptions, heavy dependencies between teams, or nobody with the time and skill to shape. Suggest borrowing useful parts, such as framing, pitches and no-gos, rather than forcing the full process. For a first trial, suggest one shaped project with one team.

## Before responding

- Is the problem stated without a solution in it?
- Are assumptions and missing evidence labelled?
- Are the no-gos real trade-offs?
- Are adaptations distinguished from the original method where it matters?
- If timelines or budgets were excluded, are they absent everywhere?
- Does it end with one clear decision or next step?