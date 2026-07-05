# Skill Quality Pass — Cheat Sheet

## The one-liner

You don't invoke this skill — it invokes itself. Any time you ask Claude to **create, edit, or review a skill**, the quality pass fires automatically and runs every skill through the same gauntlet.

---

## What to say

| You want | Just say |
|----------|----------|
| A new skill | "Build me a skill that ___" |
| Fix a misbehaving skill | "Run the quality pass on ___" |
| Review a draft | "Review this SKILL.md" |
| Turn a repeated prompt into a skill | "I keep asking for ___, make it a skill" |

## Where skills live

- `~/.claude/skills/<skill-name>/SKILL.md` — one folder per skill, available in every session (Claude Code).
- Claude app: profile skills, managed via **Save skill** / settings.
- That's the whole system. No registry, no index to maintain.

---

## What the pass does (so you can spot-check it)

**Gate 1 — Wedge (before building).** Checks your existing skills and fills in:
> *Unlike [nearest neighbor], this skill [does X], which matters because [why].*

If the blanks can't be filled → don't build it. **A killed duplicate is a success.**

**While writing — the four principles:**
1. **Leading word** — one pretrained concept anchors the skill (*review*, *minutes*, *triage*). Can't name it in one word? Not a skill yet.
2. **Completion criteria** — every step ends with a checkable "done" condition.
3. **Invocation mode** — user-invoked (zero context cost, you must remember it) vs. model-invoked (auto-discovers, permanent context tax). Chosen deliberately, per skill.
4. **Pruning** — every line must change behavior; good skills run ~30–120 lines.

**Gate 2 — Trigger test (before shipping).** 8–10 realistic prompts — half should fire, half near-misses that shouldn't — judged against the description. All must land correctly.

**Verdict:** SHIP / REVISE / DON'T BUILD.

---

## Warning signs a skill needs the pass again

- It fires on prompts it shouldn't (or doesn't fire when it should) → re-run the trigger test.
- Output shape varies run to run → completion criteria are too vague.
- The skill keeps growing → pruning pass; push reference material into separate files.

---

*Distilled from SkillsForge (novelty wedge + trigger testing) and Matt Pocock's skill-design principles (leading words, completion criteria, load model, pruning).*
