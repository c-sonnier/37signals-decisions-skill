# 37signals Decision-Making Skill

A Claude skill for thinking through decisions, adapted from 37signals' *Guide to Making Decisions*.

It gives Claude a set of **frames** — not a checklist — for helping you decide well: Is this even a decision? Is it reversible? Are you the right person to make it? When do you actually *have* to decide? The point is to make hard decisions easier and small decisions disappear, not to add process.

> Inspired by [this post from Jason Fried](https://x.com/jasonfried/status/2066893762270261586). The spirit of the original, in one line: these *"aren't requirements, and this isn't a comprehensive checklist... but they serve as frames, considerations, and shared practices to draw upon."*

## What it does

When you're weighing a choice — *"should I…"*, *"torn between…"*, *"is it worth it…"* — Claude reaches for the two to four sharpest frames for **your** situation and brings them into plain conversation, instead of giving a snap answer or running you through a 38-point interrogation.

The frames are grouped by what they surface:

- **Does this decision need to be made at all?** — a lot of agonizing is over choices that evaporate on inspection.
- **Who should make it?** — the right *person* with the context, not the right role; and who's merely chiming in.
- **How big is it, and how reversible?** — right-size the deliberation. Most over-thinking is a sizing error.
- **What's the rush — or the delay?** — when timing is the real question.
- **Gut vs. data** — name which one you're actually running on.
- **The view from outside** — steelman the alternatives; check precedent.
- **Ripple effects** — what other decisions and people this touches.
- **Who's affected, what's at stake** — where the real weight sits.
- **How will we know we were right?** — set up honest hindsight.

The one rule it follows: **don't run you through all the questions.** It's a quiver of arrows, not a procedure.

## What's in this repo

| File | What it is |
|------|------------|
| `SKILL.md` | The skill itself — frontmatter plus the frames and guidance. This is the source. |
| `decision-making.skill` | The same skill packaged as an installable bundle (a zip of `decision-making/SKILL.md`). |

## Installing it

A skill is a packaged set of instructions Claude loads on its own when the situation fits — here, whenever you're deliberating a decision. You don't invoke it by name.

**Claude Code** — drop the skill into your skills directory:

```bash
# unzip the bundle straight in
unzip decision-making.skill -d ~/.claude/skills/

# …or copy the source file manually
mkdir -p ~/.claude/skills/decision-making
cp SKILL.md ~/.claude/skills/decision-making/SKILL.md
```

Use `.claude/skills/` inside a project to scope it to that project instead of installing it globally.

**Claude apps (claude.ai / desktop)** — upload `decision-making.skill` in your settings, under **Capabilities → Skills**.

## Credit

Adapted from **37signals'** *Guide to Making Decisions*, by way of [Jason Fried](https://x.com/jasonfried) ([@jasonfried](https://x.com/jasonfried)). This skill is an adaptation for Claude; the underlying thinking is theirs.
