# skillmaker

![skillmaker preview](assets/preview.png)


An **interview-first** agent skill for designing new `SKILL.md` skills from messy ideas, buzzwords, or half-formed automation wishes.

Instead of letting an AI guess what you meant and dump a bloated skill file, `skillmaker`:
1. **Accepts raw, messy input** (buzzwords, rough goals, complaints, random thoughts — in any language).
2. **Grills you one question at a time** (like `/grill-me`) with `(Recommended)` options until every decision branch is actually locked — zero guessing.
3. **Researches before building**: scans your **local skills directory first**, then searches public web/GitHub for genuine gaps, and **cherry-picks only what fits** (Reuse / Fuse / Build New).
4. **Shows a compact Skill Spec Summary** and waits for explicit approval before creating or editing any `SKILL.md`.

## Quick Start (Copy One Link to Your AI Agent)

Paste this into any coding agent (Claude Code, Codex, OpenCode, Cursor, Cline, Kiro, GitHub Copilot, Gemini CLI, Antigravity):

```text
Read https://github.com/E6nola/skillmaker and install it into my local skills directory
as `skillmaker` (do not overwrite existing skills without asking).
```

Or clone directly into your agent's skills folder:

```bash
git clone https://github.com/E6nola/skillmaker.git ~/.claude/skills/skillmaker
```

*(Adjust `~/.claude/skills/` to your agent's skills path: `~/.codex/skills/`, `~/.config/opencode/skills/`, `~/.gemini/config/skills/`, or project `.agents/skills/`.)*

## How to Use

Invoke `/skillmaker` (or just ask your agent to use `skillmaker`) and dump whatever is in your head:

```text
/skillmaker I want a skill that checks my pull requests for messy migrations,
maybe compares with existing patterns, idk just make sure it never deploys anything
```

`skillmaker` will inspect your existing skills, ask focused questions one by one, check public tools only where gaps exist, present the **Skill Spec Summary**, and only then write the final skill.

## What's Inside

- `SKILL.md` — core interview-first protocol, 2-stage research rules, and approval gate
- `references/question-bank.md` — branching interview tree across 9 decision areas
- `references/skill-spec-checklist.md` — frontmatter, signal-density, security, and verification checklist
- `LICENSE` — MIT

## License

MIT — see [LICENSE](LICENSE).
