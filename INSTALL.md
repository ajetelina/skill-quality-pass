# Installing skill-quality-pass

Pick whichever matches how you use Claude. All three end the same way: the skill triggers automatically whenever you ask Claude to create, edit, or review a skill.

## Option 1 — Claude desktop app / claude.ai (easiest)

1. Download [`skill-quality-pass.skill`](skill-quality-pass.skill) from this repo.
2. Drag it into a Claude conversation (or attach it).
3. Click **Save skill** on the file card.

Done — it's now part of your Claude profile.

## Option 2 — Claude Code (CLI), available in every project

Copy the skill folder into your personal skills directory:

```bash
git clone https://github.com/ajetelina/skill-quality-pass.git
mkdir -p ~/.claude/skills
cp -r skill-quality-pass/skill-quality-pass ~/.claude/skills/
```

Verify: start any Claude Code session and say *"build me a skill that formats git commit messages"* — the response should open with a wedge check against your existing skills.

## Option 3 — Single project only

Same as Option 2, but copy into the project instead:

```bash
cp -r skill-quality-pass/skill-quality-pass <your-project>/.claude/skills/
```

Only sessions in that project will load it.

## Uninstall

Delete the folder (`rm -rf ~/.claude/skills/skill-quality-pass`) or remove the skill from your Claude profile settings. Nothing else is touched — the skill has no scripts, hooks, or dependencies; it's a single Markdown file.
