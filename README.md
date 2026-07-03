# Fry Me

A Claude Code skill that interviews you about a plan or design — **one question at a time** — until every branch of the decision tree is resolved.

It's a take on the "grill me" idea from [Matt Pocock's video](https://www.youtube.com/watch?v=EJyuu6zlQCg), *"5 Claude Code skills I use every single day."* The concept is the same: turn the model into a relentless interviewer that pokes holes in your plan before you write any code. The difference is delivery — instead of firing a batch of questions at once, Fry-me asks a single, pointed question, waits for your answer, and lets that answer shape the next one. No scrolling, no bookkeeping, no answering related questions out of order.

I wrote up the reasoning here: [The "grill me" skill, one question at a time](https://hani.web.app/blog/fry-me-skill/).

## Install

Drop the skill into your skills folder so the file lands at:

```
.claude/skills/fry-me/SKILL.md
```

For example:

```bash
git clone https://github.com/hanihh/fry-me.git ~/.claude/skills/fry-me
```

Or copy `SKILL.md` into `.claude/skills/fry-me/` by hand.

## Use

Start a Claude Code session and say:

```
fry me
```

Then either describe the plan you want to be grilled on, point it at your current branch, or name a specific design decision you're weighing. It takes one topic at a time, stays on it until that area is solid, then moves to the next — and finishes with a wrap-up of decisions made, open items, and key risks.

## Credit

The original "grill me" concept is from [Matt Pocock](https://www.youtube.com/watch?v=EJyuu6zlQCg). This is a one-question-at-a-time variant.
