---
description: Check migrations for safety and compatibility
argument-hint: [base-branch] [file-paths...]
allowed-tools: [Task]
---

Use the `migration-validator` agent to validate database migrations.

## Instructions for the migration-validator agent

**Arguments**: $ARGUMENTS

**Parsing Arguments:**
1. Determine base branch: First argument (default: main)
2. Remaining arguments are specific migration files to validate

**Base branch**: First argument or "main" if not specified

**File paths to validate**: Any additional arguments after base branch

**Task**: Validate all migration files changed in the current branch. Check for safety issues, rollback capability, and MariaDB 10.0 compatibility.

The migration-validator agent will:
- Find all changed migration files in the branch
- Verify each migration has a working down() method
- Check for data safety issues (destructive operations)
- Flag MariaDB 10.0 incompatible features (JSON, virtual columns)
- Validate index and foreign key definitions
- Check for correct migration order
- Identify performance implications for large tables

**Output:**
- Generates `MIGRATION_REVIEW.md` with detailed findings
- Provides overall safety assessment (SAFE / NEEDS REVIEW / DO NOT RUN)
- Each issue includes current code and required fix
- Includes rollback test commands
