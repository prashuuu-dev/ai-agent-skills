# Install Guide

1876 skills, plain Markdown. Pick your tool:

## 1. Get the skills

```bash
git clone https://github.com/prashuuu-dev/ai-agent-skills.git
cd ai-agent-skills
```

Or download the ZIP from the repo page (Code → Download ZIP).

## 2. Install per tool

### Claude / Claude Code
```bash
cp -r discord-community/* ~/.claude/skills/
```
Or paste one `SKILL.md` into the chat / project instructions.

### Cursor
Copy the skill content into `.muse/rules/`, or reference the file with `@` in chat.

### Antigravity
Copy skill folders into your workspace skills folder, or attach `SKILL.md` to the task.

### Muse
```bash
cp -r security-bug-hunting/* ~/workspace/custom-skills/
```

### Any other AI agent
Paste the `SKILL.md` as instructions. It is plain Markdown — no setup, no dependencies.

## 3. Use one skill

1. Open [SKILLS.md](../SKILLS.md), find the skill.
2. Give the `SKILL.md` to your agent with your task.
3. Ask for a point-by-point report: done / tested / unverified.

## Tips

- Install only the categories you use — smaller is faster.
- One skill per task works best; combine 2–3 for big work.
- Update anytime: `git pull`
