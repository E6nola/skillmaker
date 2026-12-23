# Question Bank (Branching Interview Tree)

Use these branches as a guide during **Phase 3** of `SKILL.md`.
Ask **one question at a time**, offer **2–4 concrete options** with a `(Recommended)` default, and adapt wording to the user's language and exact buzzwords. Skip any branch already answered by the user or verified by local inspection.

---

## Branch 1 — Real Problem & Outcome
- What specific pain, repeated task, or outcome triggered this idea?
- If this skill runs perfectly, what concrete output exists at the end (file, command, message, report, code diff, decision)?
- What should this skill **explicitly NOT do** (non-goals)?

## Branch 2 — Reuse, Fuse, or Build New
*(Only ask after scanning the user's local skills directory.)*
- Which existing skill(s) overlap with this request?
- Should we **reuse** an existing skill, **fuse** this into an existing master skill, or **create a new standalone skill**?

## Branch 3 — Scope & Target Environment
- Is this a **personal local skill**, a **project-local skill**, or a **shareable public skill**?
- Which AI agent(s) / OS need to run it (single agent vs multi-agent, Windows/macOS/Linux)?
- What language(s) will users prompt in, and what language should outputs use?

## Branch 4 — Triggering & Activation
- What exact casual words, phrases, or slash commands should wake this skill up automatically?
- Are there similar tasks where this skill must **stay silent** (avoid false triggers)?

## Branch 5 — Inputs & Research Strategy
- What messy/structured inputs can the user drop in (URLs, files, logs, freeform text, buzzwords)?
- Should the skill inspect local context first, search the web/GitHub for references, or stay strictly offline?
- Which external sources are trusted vs untrusted?

## Branch 6 — Tools, Dependencies & Safety
- Can this run purely as prompt instructions, or does it need helper scripts/CLI tools/APIs?
- Are any actions **irreversible or external** (git push, posting online, deleting files, sending messages, installing packages)?
- Should those actions require an **explicit approval gate** first?

## Branch 7 — Output Format & Guardrails
- What exact structure/tone should the final deliverable follow?
- Any hard rules (zero placeholders, max length, no external installs, privacy/PII redaction, specific style guide)?

## Branch 8 — Failure Paths & Edge Cases
- What should happen when a required tool, file, credential, or API fails or is missing?
- What should happen when the user's input is still ambiguous halfway through?

## Branch 9 — Verification
- Give 1–2 realistic sample prompts: what should the skill do on each?
- How do we verify the skill is complete and safe before using it regularly?
