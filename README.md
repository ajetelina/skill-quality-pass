# skill-quality-pass

A Claude skill that makes your *other* skills better.

Every time you ask Claude to create, edit, or review a skill, this one fires automatically and runs the work through a lightweight quality gauntlet — one gate before building, four design principles while writing, one gate before shipping. The result: fewer duplicate skills, leaner skills, and descriptions that actually trigger when they should.

## Why it exists

Skills fail in two predictable ways:

1. **They duplicate something that already exists** — burning context and splitting triggering between near-twins.
2. **They're written so loosely the model behaves differently every run** — vague steps, no "done" conditions, filler lines.

This skill distills the best ideas from two skill-building methodologies:

- **[Matt Pocock's skills](https://www.aihero.dev/)** — the design principles: *leading words* (anchor each skill on one pretrained concept), *completion criteria* (every step ends checkable), the *load model* (user-invoked vs. model-invoked as a deliberate choice), and *pruning* (every line must change behavior).
- **SkillsForge** — the two cheapest, highest-value gates from its 8-stage pipeline: the *novelty wedge* (don't build what already exists) and the *trigger test* (measure whether the description fires correctly instead of eyeballing it).

## What the pass looks like

**Gate 1 — The wedge** (before writing anything):

> Unlike *[nearest neighbor]*, this skill *[does the specific different thing]*, which matters because *[why]*.

Can't fill in the blanks? Don't build it. A killed duplicate is a success.

**While writing — four primitives:** leading word · checkable completion criteria · deliberate invocation mode · every line load-bearing.

**Gate 2 — Trigger test** (before shipping): 8–10 realistic prompts — half should fire the skill, half are near-misses that shouldn't — judged against the description alone. All must land correctly.

**Verdict:** `SHIP` / `REVISE` / `DON'T BUILD`.

## Does it work?

In a benchmark of three realistic skill-building tasks run with and without this skill (same model, same prompts), the with-skill runs passed **17/17** quality assertions vs. **5/16** for baseline — and used slightly *fewer* tokens, because the pruning discipline pays for itself.

## Getting started

See [INSTALL.md](INSTALL.md). Once installed, you never invoke it directly — just say *"build me a skill that ___"* and it takes over. [CHEATSHEET.md](CHEATSHEET.md) is a one-page reference.

## What's in this repo

```
skill-quality-pass/SKILL.md   ← the skill itself (this folder is what you install)
skill-quality-pass.skill      ← packaged one-click install for the Claude app
INSTALL.md                    ← installation instructions
CHEATSHEET.md                 ← one-page usage reference
```
