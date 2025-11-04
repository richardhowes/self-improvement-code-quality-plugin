---
description: Apply fixes from CODE_REVIEW.md interactively
argument-hint: [--critical-only|--important-only|--suggestions-only] [--yes-critical|--yes-important|--yes-suggestions|--yes-all] [file-path]
allowed-tools: [Task]
---

Use the `code-fixer` agent to automatically apply fixes from the CODE_REVIEW.md file.

## Instructions for the code-fixer agent

**Filters** (if specified): $ARGUMENTS

**Task**: Read the CODE_REVIEW.md file and apply fixes interactively with user permission.

Process:
1. Check if CODE_REVIEW.md exists in the current directory
2. Parse all issues from the file
3. Apply any filters from arguments:
   - Filter flags: --critical-only, --important-only, --suggestions-only, or specific file paths
   - Auto-approve flags: --yes-critical, --yes-important, --yes-suggestions, --yes-all
4. Fix issues one at a time in priority order: [CRITICAL] → [IMPORTANT] → [SUGGESTION]
5. For each issue:
   - Show the issue details and current code
   - Show the proposed fix
   - Ask user permission to apply the fix (UNLESS auto-approve flag is set for that priority)
   - Apply if approved, skip if not
6. Generate FIXES_APPLIED.md summary of all changes
7. NEVER auto-commit changes - user will review in their editor first

Auto-approve flags:
- `--yes-critical`: Automatically approve all CRITICAL fixes without prompting
- `--yes-important`: Automatically approve all IMPORTANT fixes without prompting
- `--yes-suggestions`: Automatically approve all SUGGESTION fixes without prompting
- `--yes-all`: Automatically approve ALL fixes without prompting (use with caution)

Example usage:
- `/code-fix --critical-only --yes-critical` - Fix only critical issues, auto-approve all
- `/code-fix --yes-critical` - Fix all issues, but only auto-approve critical ones
- `/code-fix --yes-all` - Fix all issues without any prompts (use carefully!)

The code-fixer agent will ensure all fixes are applied safely with user control.
