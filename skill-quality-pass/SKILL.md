---
name: skill-quality-pass
description: Quality gate for authoring Claude skills — a novelty check before building, four design principles while writing, and a trigger test before shipping. Use whenever the user wants to create a new skill, write or edit a SKILL.md, turn a workflow or repeated prompt into a skill, or review an existing skill's quality — even if they never say "quality pass" or "checklist". Also use alongside any other skill-creation process as its quality layer.
---

# Skill Quality Pass

A lightweight gauntlet every new or revised skill runs through. It exists because skills fail in two predictable ways: they duplicate something that already exists, or they're written so loosely the model behaves differently every run. The pass catches both cheaply — one gate before you build, four principles while you write, one gate before you ship.

Run the parts in order. Retrofitting quality after a skill is written costs more than building it in, because the wedge and the leading word shape everything downstream.

## Gate 1 — The wedge (before writing anything)

Duplicate and generic skills are the most common waste in a skill library: they burn context, split triggering between near-twins, and rot. So before writing a line:

1. **Survey the neighbors.** List the user's existing skills (`~/.claude/skills/`, the project's `.claude/skills/`, installed plugins) and consider well-known ecosystem skills in the same territory. Name the single nearest neighbor.
2. **Write the wedge sentence**, filling every blank:

   > Unlike *[nearest neighbor]*, this skill *[does the specific different thing]*, which matters because *[why]*.

3. **Stress it.** Is the difference real, or a reskin? Could one sentence added to a prompt do the same job? Will the difference still matter in six months?

Completion: either the wedge survives all three stress questions, or you recommend *not* building — merge into the neighbor, or use a plain prompt — and say why. A killed duplicate is a success, not a failure; say so plainly rather than building it anyway to be agreeable.

## While writing — the four primitives

**Leading word.** Anchor the skill on one pretrained concept the model already knows — *red-green*, *tracer bullet*, *triage*, *wedge* — and repeat it through the text. A leading word recruits the model's existing training instead of spending tokens on definitions, and when the same word appears in the user's prompts and the description, triggering gets more reliable too. If you can't name the skill's core concept in one word, the idea isn't isolated enough yet — sharpen it or merge it into a parent skill.

**Completion criteria.** End every step with a condition the model can check — done vs. not-done must be decidable, and the condition should demand the actual work ("every rule applied to every file", not "produce a list"). Vague endings are the main cause of the model finishing a step prematurely and rushing on.

**Invocation mode.** Choose deliberately, per skill:
- *User-invoked* (`disable-model-invocation: true`) — costs zero context, but the user must remember it exists. Right when human judgment starts the process.
- *Model-invoked* (default) — discoverable by the model, but its description occupies context in every session forever. Right only when autonomous discovery is worth that permanent tax.

Write the description for its reader: trigger phrases and boundaries for a model-invoked skill; one memorable line for a user-invoked one.

**Pruning.** Every line must change the model's behavior versus what it would do by default — test each line by asking "would the output differ without this?" and delete it if not. Each fact lives in exactly one place. Reference material (schemas, long examples, per-variant docs) goes in separate files behind a pointer sentence that says *when* to read them, not inline. Well-pruned skills tend to land between 30 and 120 lines; if you're far past that, split or push material behind pointers. Short skills that work beat long skills that impress.

## Gate 2 — Trigger test (before shipping)

A carefully worded description is a hypothesis; test it instead of trusting it.

1. Write 8–10 realistic prompts the user would actually type — concrete, with file names and casual phrasing, not clean abstractions. Half **should fire** the skill (varied phrasings, including ones that never name the skill). Half are **near-misses that should not fire** — prompts sharing keywords or territory with the skill but genuinely needing something else. Obviously-irrelevant negatives test nothing; skip them.
2. Judge each prompt against the description *alone*, as a fresh model would see it — not against your knowledge of the skill body. Record fire / no-fire per prompt.
3. Fix misses by editing the description — add a missing trigger phrase, or draw an explicit boundary ("do not use for X; use Y instead") — and re-judge. Repeat until every prompt lands correctly.

Completion: all should-fire prompts fire and all near-misses stay quiet, with the final prompt table shown to the user.

## Output — the pass report

When the pass finishes, summarize it in this shape (inline in conversation, or saved next to the skill if the user wants a record):

```
## Quality pass: <skill-name>
Wedge: Unlike <neighbor>, this skill <difference>, which matters because <why>.
Leading word: <word>
Invocation: <user-invoked | model-invoked> — <one-line rationale>
Completion criteria: <n> steps, all checkable
Pruned to: <n> lines
Trigger test: <n>/<n> should-fire ✓, <n>/<n> near-miss quiet ✓
Verdict: SHIP | REVISE (<what>) | DON'T BUILD (<why>)
```

## Anti-patterns

- **Skipping Gate 1 because the idea feels obviously new.** Near-twins feel new to their author; the survey takes two minutes.
- **ALWAYS/NEVER in place of reasons.** Explain why a rule matters and the model applies it in situations the rule-writer never imagined; bare caps-lock commands don't generalize.
- **Testing triggers against prompts the description was written from.** Use fresh phrasings, including sloppy ones.
- **Padding a simple skill to look substantial.** Length is cost, not craft.
