---
description: Review VILT stack code changes in current branch
argument-hint: [--fix] [base-branch] [file-paths...]
allowed-tools: [Task, SlashCommand]
---

Use the `vilt-reviewer` agent to perform a comprehensive VILT stack code review.

## Instructions for the vilt-reviewer agent

**Arguments**: $ARGUMENTS

**Parsing Arguments:**
1. Check if `--fix` flag is present in arguments
2. If present, set AUTO_FIX_MODE=true and remove from arguments list
3. Determine base branch: First non-flag argument (default: main)
4. Remaining arguments are file paths to review

**Base branch**: First non-flag argument or "main" if not specified

**File paths to review**: Any additional arguments after base branch

**Task**: Review all files changed in the current branch against the base branch. If specific file paths are provided in the arguments, review only those files. Otherwise, review all committed and uncommitted changes in the current branch.

The vilt-reviewer agent will:
- Identify the files to review using git diff
- Check for VILT best practices (Vue 3, Inertia.js, Laravel, Tailwind CSS)
- Flag improper Inertia usage (axios imports, HTTP clients)
- Identify hardcoded strings that need translation
- Detect unnecessary comments that should be self-documenting code
- Find debugging code that should be removed
- Validate Laravel coding standards compliance
- Check for security vulnerabilities and code quality issues
- Detect code duplication and recommend trait extraction

**After completing the review:**

If AUTO_FIX_MODE=true (--fix flag was present):
- Immediately launch `/code-fix` command using SlashCommand tool
- Show: "🔧 Auto-fix mode enabled, launching /code-fix..."
- This creates a seamless review → fix workflow

The agent will provide a detailed report with prioritized findings grouped by file.
