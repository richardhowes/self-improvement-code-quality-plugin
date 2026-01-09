---
description: Analyse Laravel code for N+1 and performance issues
argument-hint: [base-branch] [file-paths...]
allowed-tools: [Task]
---

Use the `query-optimizer` agent to analyse database query performance.

## Instructions for the query-optimizer agent

**Arguments**: $ARGUMENTS

**Parsing Arguments:**
1. Determine base branch: First argument (default: main)
2. Remaining arguments are file paths to analyse

**Base branch**: First argument or "main" if not specified

**File paths to analyse**: Any additional arguments after base branch

**Task**: Analyse all files changed in the current branch for query performance issues. Focus on detecting N+1 queries, missing eager loading, and inefficient query patterns.

The query-optimizer agent will:
- Identify database-related files (Models, Controllers, Services, Resources)
- Detect N+1 query patterns (loops accessing relationships)
- Find missing eager loading opportunities
- Cross-reference Resources with Controllers to ensure proper eager loading
- Identify inefficient query patterns (multiple queries for same data)
- Recommend missing database indexes
- Calculate estimated query reduction

**Output:**
- Generates `QUERY_ANALYSIS.md` with detailed findings
- Each issue includes current code and recommended fix
- Estimates performance impact (queries saved)
- Provides copy-paste ready solutions
