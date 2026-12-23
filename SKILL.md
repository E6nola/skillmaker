---
name: skillmaker
description: "Interview-first skill designer that turns messy ideas or buzzwords into verified, reusable SKILL.md specs. Use when designing, scoping, or building a new agent skill or automation workflow from scratch."
version: 1.0.0
license: MIT
platforms: [linux, macos, windows]
---

# Skillmaker

Turn vague ideas, messy buzzwords, or half-formed automation wishes into a sharp, non-redundant `SKILL.md` by **interviewing the user first** and **researching existing skills/tools** before writing a single line.

Works in any language the user writes in (English, Indonesian, or mixed). Never invent requirements, never guess unconfirmed defaults, and never skip the spec confirmation gate.

---

## Core Rules

1. **Accept messy input first.** Let the user dump buzzwords, rambling goals, constraints, or rough workflow wishes in any format. Do not complain about vagueness; treat it as the raw seed.
2. **Grill one question at a time.** Follow the `/grill-me` rhythm:
   - Ask **one focused question per turn**.
   - Provide **2–4 concrete options** with the best choice marked `(Recommended)`.
   - Walk down the decision tree branch by branch (`Goal → Reuse/Fuse/New → Inputs/Outputs → Triggers → Execution/Tools → Edge Cases & Guardrails → Verification`).
   - Do **not** invent an artificial question limit. Keep asking until every branch is locked and nothing material is assumed.
   - If a question can be answered by reading local files or checking existing skills, **inspect first instead of asking**.
3. **Zero guessing.** When anything is ambiguous (target platform, permissions, data format, side effects, failure behavior), ask explicitly. Never fill gaps with silent assumptions.
4. **Mandatory two-stage research before proposing architecture.**
   - **Stage 1 — Local skills first:** Scan the user's existing skills directory (e.g., `~/.claude/skills`, `~/.codex/skills`, `~/.config/opencode/skills`, `~/.gemini/config/skills`, or project `.agents/skills` / `.claude/skills`). Check if an existing skill already covers part or all of the request.
   - **Stage 2 — Public web/GitHub for gaps:** If local skills do not cover a key capability, search public repositories, official docs, or proven CLI tools.
   - **Cherry-pick only what fits.** Extract only the relevant patterns, invariants, or minimal scripts. Never dump an entire unrelated repo into a new skill, and never blindly copy-paste unreviewed code.
5. **Prefer Reuse or Fuse over New.**
   - **Reuse** if an existing skill already handles >= 90% of the job.
   - **Fuse** (extend the existing master skill) if the new workflow overlaps strongly with an existing one.
   - **Build New** only when the capability is genuinely distinct.
6. **Spec confirmation gate (mandatory).** Never create or modify any `SKILL.md` file until you show the user a concise **Skill Spec Summary** and receive explicit approval.

---

## Workflow

### Phase 1 — Seed Capture
Accept the user's raw dump (buzzwords, goals, complaints, examples, or links). Restate in 2–4 plain lines **only** what is strictly stated — list unknowns openly instead of filling them in.

### Phase 2 — Local Recon (silent before asking unnecessary questions)
Quickly inspect:
- User's active skills directory (names + frontmatter `description`)
- Existing agent rules file (`AGENTS.md`, `CLAUDE.md`, `.cursorrules`, `GEMINI.md`, etc.) if relevant
- OS / available runtimes only if the workflow needs local execution

### Phase 3 — One-by-One Interrogation (`references/question-bank.md`)
Walk through unresolved branches using [references/question-bank.md](references/question-bank.md). Adapt each question to the user's exact context; skip branches that are already answered or verified locally.

Stop grilling **only when**:
- The exact outcome and non-goals are unambiguous.
- Trigger phrases (`Use when ...`) match how the user naturally talks.
- Reuse / Fuse / Build New is decided.
- Required tools, permissions, external calls, and failure paths are clear.
- Success/verification criteria are concrete.

### Phase 4 — Cross-Skill & Tool Research
1. List matching local skills and what specific piece (if any) can be reused or fused.
2. Search public tools/repos only for real gaps. Review source code, install footprint, and security risks before recommending any external tool.
3. Recommend the **simplest, lowest-dependency** option (stdlib or existing local tools first).

### Phase 5 — Skill Spec Summary (Approval Gate)
Present this exact compact block and **wait for explicit user approval**:

```markdown
## Skill Spec Summary — `<skill-name>`
- **Decision:** Reuse `<existing>` | Fuse into `<existing>` | Build New
- **Goal (1 sentence):** ...
- **Non-goals (what it must NOT do):** ...
- **Target & Language:** `<scope/agent(s)>` | `<input/output language>`
- **Triggers (`Use when ...`):** ...
- **Reused / Borrowed Patterns:** ... (source + exact part taken, or "none")
- **Tools / Dependencies & Risks:** ... (note permissions, network, side effects)
- **Verification Check:** how we prove the skill actually works
- **Files to Create / Edit:** exact list
```

### Phase 6 — Build & Verify
Only after approval, build using [references/skill-spec-checklist.md](references/skill-spec-checklist.md):
- Frontmatter `name` and crisp trigger-rich `description` (`Use when ...`, ~60–220 chars).
- Lean instructions: **Overview → When to Use → Core Rules → Workflow → Verification**.
- No marketing fluff, no placeholder text (`TBD`, `[insert here]`), no hardcoded personal paths unless the user explicitly asked for a local-only skill.
- Report exact files created/modified and run a quick dry-run check against 1–2 realistic sample prompts.
