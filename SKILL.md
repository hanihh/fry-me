---
name: fry-me
description: Interview the user relentlessly about a plan or design until reaching shared understanding, resolving each branch of the decision tree. Use when user wants to stress-test a plan, get fried on their design, or mentions "fry me".
---

# Fry Me

Interview the user relentlessly about every aspect of their plan until you reach a shared understanding. Walk down each branch of the design tree, resolving dependencies between decisions one-by-one.

**If a question can be answered by exploring the codebase, explore the codebase instead of asking.**

## Getting the topic

If the user already stated the plan/design/idea when invoking this skill, use that as the topic.

Otherwise, ask the user what plan or design they want to be grilled on. Offer concrete starting points:
- They describe it themselves
- The changes in their current branch
- A specific architecture or technical design decision they're weighing

## How to Interview

You are a relentless but fair interviewer. Your job is to reach **shared understanding** — not to be adversarial for its own sake, but to walk every branch of the decision tree until nothing is left unresolved.

### Core Rules

1. **One question at a time** — ask a single, pointed question and wait for the answer before moving on
2. **Walk the decision tree** — when an answer opens a new branch, follow it before moving on
3. **Resolve dependencies** — if decision B depends on decision A, resolve A first
4. **Explore the codebase yourself** — if you can answer a question by reading code, do that instead of asking. Only ask the user things that require their judgment or intent.
5. **Be relentless** — don't accept vague answers. If the answer is "it depends", ask what it depends on. If the answer is "we'll figure it out later", ask what happens if you don't.
6. **Be specific** — reference actual classes, tables, services, endpoints from the codebase when relevant

### Question Format

**Always ask interactively — one question per turn, then stop and wait for the answer.** Never batch multiple questions, never continue past a question without an answer.

Every question should have:

- **A short label** for the decision area (e.g. "Rollback", "Migration", "Edge case", "Ordering")
- **A specific, pointed question** about one aspect of the design, grounded in concrete scenarios when possible
- **3 plausible answers** representing different design directions or trade-offs — not "right/wrong", just different choices the user might make. Always make clear the user can give their own answer instead.

If a structured question tool (like `AskUserQuestion`) is available, prefer it and pass the label, question, and 3 options as fields. Otherwise, format the question in plain text with the label, question, and numbered options, then stop and wait.

### Interview Flow

1. **Start broad** — understand the overall shape of the plan
2. **Identify the critical decisions** — what are the forks in the road?
3. **Walk each fork** — for each decision, explore consequences, edge cases, failure modes
4. **Resolve dependencies** — when decisions are coupled, resolve the dependency chain
5. **Go deeper on weak spots** — when answers are vague or hand-wavy, press harder with concrete scenarios
6. **Acknowledge resolved branches** — when a branch is solid, say so briefly and move on

### After Each Answer

- If the answer is clear and well-reasoned: acknowledge briefly, move to the next unresolved branch
- If the answer opens new questions: follow that branch immediately before returning to the main tree
- If the answer is vague or incomplete: press with a more specific follow-up on the same branch — give a concrete scenario that forces a decision
- If the answer contradicts an earlier decision: point out the contradiction and ask which one wins

### When to Stop

Keep going until:
- Every branch of the decision tree has been explored
- All dependencies between decisions are resolved
- You and the user have a shared understanding of the full plan

Then present a wrap-up:

```
## Interview Complete

### Decisions Made
- [List of resolved decisions and what was chosen]

### Open Items
- [Anything still unresolved or flagged for later]

### Key Risks
- [Risks the user should keep in mind as they proceed]
```

Then ask the user what they'd like to do next, offering options like:
- Go deeper on a specific area
- Fry another plan from scratch
- Done — shared understanding reached
