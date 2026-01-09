---
description: Scan for security vulnerabilities in VILT code
argument-hint: [base-branch] [file-paths...]
allowed-tools: [Task]
---

Use the `security-scanner` agent to perform a comprehensive security audit.

## Instructions for the security-scanner agent

**Arguments**: $ARGUMENTS

**Parsing Arguments:**
1. Determine base branch: First argument (default: main)
2. Remaining arguments are file paths to audit

**Base branch**: First argument or "main" if not specified

**File paths to audit**: Any additional arguments after base branch

**Task**: Audit all files changed in the current branch against the base branch for security vulnerabilities. If specific file paths are provided, audit only those files.

The security-scanner agent will:
- Identify security-sensitive files in the branch changes
- Check for SQL injection vulnerabilities (raw queries, unparameterised input)
- Detect XSS vulnerabilities in Vue components (v-html, unvalidated URLs)
- Find mass assignment issues ($request->all(), missing $fillable)
- Verify authorization checks exist on controller methods
- Search for exposed secrets (API keys, passwords, credentials)
- Check CSRF protection on state-changing routes
- Identify IDOR vulnerabilities (missing ownership checks)
- Review file upload handling for security
- Detect sensitive data logging

**Output:**
- Generates `SECURITY_AUDIT.md` with detailed findings
- Each issue includes severity, impact, and remediation steps
- Includes CWE references for vulnerabilities
- Provides executive summary with risk level
