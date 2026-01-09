---
description: Learn from this session and update project skills
argument-hint: [skill-file]
allowed-tools: [Task]
---

Use the `reflection` agent to analyse this session and extract learnings.

## Instructions for the reflection agent

**Arguments**: $ARGUMENTS

If a skill file is specified in arguments, focus updates on that file.
Otherwise, determine the appropriate skill file(s) based on the rule types.

**Task**: Analyse the current conversation for:

1. **User corrections** - Things they asked you to change or do differently
2. **Repeated mistakes** - Same error made more than once
3. **Stated preferences** - "Always do X", "Never do Y", "We prefer..."
4. **Friction points** - Confusion, back-and-forth, misunderstandings

For each learning identified:

1. **Extract an atomic rule** in "Do X" or "Never Y" format
2. **Determine which skill file** should contain it:
   - `.claude/skills/vilt-patterns.md` for VILT-specific patterns
   - `.claude/skills/conventions.md` for code conventions
   - `.claude/skills/project-rules.md` for project-specific rules
   - `.claude/skills/lessons-learned.md` for general learnings
3. **Check for contradictions** with existing rules
4. **Show proposed changes** to the user for approval
5. **Update skill file(s)** in the target project's `.claude/skills/` directory
6. **Commit changes** with message: `chore(skills): reflect session learnings`

## Output Format

Show the user:
- Number of corrections/preferences found
- Proposed rule additions with file targets
- Ask for approval before applying

After approval:
- Confirm changes were made
- Show commit message
- Summarise what will be remembered

## Important

- Only update files in `.claude/skills/` directory
- Never modify code files
- Always get user approval before writing
- Create `.claude/skills/` directory if it doesn't exist
- Keep commits atomic (skill changes only, separate from code)
