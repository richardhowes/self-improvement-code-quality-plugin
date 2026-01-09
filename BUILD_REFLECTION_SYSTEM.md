# Claude Code – Self‑Improving **Reflection Skill** (v2)

This document is a **Claude Code–native build spec** for implementing a self‑improving system inspired by the video *“Self‑Improving Skills in Claude Code”*.  
It is designed specifically for **Claude Code**, not generic agent frameworks.

> **Core idea**
>
> Claude already:
> - reads skill files automatically
> - edits files reliably
> - persists state via Git
>
> Therefore, the simplest and most robust self‑improving loop is:
>
> **Work → User Corrections → Reflection Skill → Update Skills → Git Commit**

No external memory system is required.

---

## 0. Terminology (important – read first)

- **Reflection**  
  The *process*: deliberate, post‑task learning.

- **Reflection Skill** (sometimes informally called a “reflex skill”)  
  A **Claude Code skill** whose job is to:
  - analyze a completed session
  - extract durable lessons
  - update other skills

This system uses **reflection**, not real‑time reflexes.

---

## 1. What you are building

A repo‑local setup where Claude Code:

1. Loads project skills automatically
2. Applies them during coding
3. Runs a **Reflection Skill** at the end of work
4. Writes new rules back into skill files
5. Commits those changes to Git

The skill files themselves **are the memory**.

---

## 2. Design principles (from the video)

These principles are mandatory:

1. **Claude‑native**
   - Prefer instructions over tools
   - Prefer Markdown over databases
   - Prefer Git over custom persistence

2. **Atomic rules**
   - One rule = one mistake avoided
   - Default to one‑line imperatives

3. **Post‑task only**
   - No skill mutation during execution
   - Reflection happens after work is done

4. **Reviewable & reversible**
   - Every reflection change is committed
   - Bad rules can be reverted

---

## 3. Recommended repository layout

### Full (recommended)

```
project/
  .claude/
    skills/
      00-index.md
      reflection.md
      repo-conventions.md
      engineering.md
      logging.md
      testing.md
  README.md
```

### Minimal (allowed for small projects)

```
project/
  CLAUDE.md
```

In minimal mode:
- `CLAUDE.md` acts as a single skill file
- Reflection appends rules under `## Lessons Learned`

---

## 4. Skill loading model (Claude Code specific)

Claude Code will:

1. Automatically read all files in `.claude/skills/`
2. Use `00-index.md` to decide *which skill applies*
3. Treat skill files as **authoritative instructions**

Therefore:
- Skills must be concise
- Names must be explicit
- Indexing matters

---

## 5. Skill authoring rules

Each skill file must be:

### Short and scannable
Target: **<150 lines**

### Structured
Recommended sections:

```md
# Skill Name

## Purpose
## When to use
## Rules
## Examples (optional)
## Edge cases (optional)
```

### Rule format (default)

```md
- Use `pnpm`, never `npm`.
- Prefer `logger.info()` over `print()`.
- Always run tests with `pytest -q`.
```

Only add explanations if ambiguity exists.

---

## 6. The Reflection Skill (core of the system)

Create `.claude/skills/reflection.md`.

This is a **meta‑skill**.

### Authority

The Reflection Skill is the **only skill allowed to modify other skills**.

---

### reflection.md (template)

```md
# Reflection Skill

## Purpose
Improve future Claude Code sessions by learning from mistakes and user corrections.

## When to run
- When the user says “reflect”
- At the end of a major task
- When the user says “don’t do this again”

## Steps
1. Review the completed session (conversation + terminal output).
2. Identify friction:
   - Repeated errors
   - User corrections
   - Stated preferences
3. Extract **atomic, durable rules**.
4. Check for contradictions with existing rules.
5. Update the appropriate skill file(s).
6. Commit skill changes separately from code.

## Rule quality bar
A rule must be:
- Durable
- Actionable
- Specific
```

---

## 7. Reflection workflow (Claude behavior contract)

When reflection is triggered, Claude Code MUST:

1. **Analyze**
   - What went wrong?
   - What did the user correct more than once?

2. **Extract**
   - Convert each lesson into a single rule
   - Prefer “Do X / Never Y” phrasing

3. **Verify**
   - Ensure no contradiction with existing skills
   - If overriding, explain briefly in‑file

4. **Persist**
   - Edit the relevant skill file(s)
   - Keep changes minimal

5. **Commit**
   - Commit *only* skill changes
   - Use a clear commit message

---

## 8. Git requirements (mandatory)

Every reflection update MUST:

- Be committed separately from code
- Use a message like:

```text
chore(skills): reflect session learnings
```

Git is the **audit log** and rollback mechanism.

---

## 9. Skill update rules

### Where rules go

| Rule type | Destination |
|--------|-------------|
| General project behavior | `repo-conventions.md` |
| Language patterns | `engineering.md` |
| Logging | `logging.md` |
| Tests | `testing.md` |
| Unclear | Bottom of `repo-conventions.md` |

### Duplication handling
- Merge with existing rules if equivalent
- Prefer newer phrasing if clearer

---

## 10. Minimal mode (single file)

If using only `CLAUDE.md`:

```md
## Lessons Learned (Reflection)

- Use `pnpm` instead of `npm`.
- Never run database migrations automatically.
- Prefer explicit types over inference in public APIs.
```

Reflection appends to this section only.

---

## 11. How to initialize (copy/paste into Claude Code)

Use this prompt once per repo:

> “We are using a self‑improving Reflection Skill.  
> Create the skill files described in this document.  
> From now on, when I say *reflect* or correct you repeatedly, extract atomic rules and update the skills.  
> Commit skill updates separately from code.”

---

## 12. How to use day‑to‑day

1. Work normally with Claude Code
2. Correct it when needed
3. Say:
   - “Reflect”
   - or “Update our skills so you don’t do this again”
4. Review the diff
5. Continue working

Over time, Claude becomes **project‑specific** and more reliable.

---

## 13. Non‑goals (explicit)

This system does NOT:
- Store secrets or credentials
- Record personal data
- Modify skills during execution
- Replace code review

---

## 14. Definition of Done

- [ ] Skills load automatically in Claude Code
- [ ] Reflection updates skills correctly
- [ ] Rules are atomic and readable
- [ ] Git history shows skill evolution
- [ ] Claude repeats fewer mistakes over time

---

### Final instruction to Claude Code

> Treat skill files as your memory.  
> Reflection is how you improve them.  
> Be conservative, atomic, and explicit.
