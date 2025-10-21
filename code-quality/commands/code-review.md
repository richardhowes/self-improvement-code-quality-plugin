---
description: Review VILT stack code changes in current branch
argument-hint: [base-branch] [file-paths...]
allowed-tools: [Task]
---

Use the `vilt-reviewer` agent to perform a comprehensive VILT stack code review.

## Instructions for the vilt-reviewer agent

**Base branch**: ${1:-main}

**File paths to review** (if specified): $ARGUMENTS (skip first argument as it's the base branch)

**Task**: Review all files changed in the current branch against the base branch "${1:-main}". If specific file paths are provided in the arguments, review only those files. Otherwise, review all committed and uncommitted changes in the current branch.

The vilt-reviewer agent will:
- Identify the files to review using git diff
- Check for VILT best practices (Vue 3, Inertia.js, Laravel, Tailwind CSS)
- Flag improper Inertia usage (axios imports, HTTP clients)
- Identify hardcoded strings that need translation
- Detect unnecessary comments that should be self-documenting code
- Find debugging code that should be removed
- Validate Laravel coding standards compliance
- Check for security vulnerabilities and code quality issues

The agent will provide a detailed report with prioritized findings grouped by file.
