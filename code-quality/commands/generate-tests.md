---
description: Generate PHPUnit/Vitest tests for changed files
argument-hint: [base-branch] [file-paths...]
allowed-tools: [Task]
---

Use the `test-writer` agent to generate tests for changed files.

## Instructions for the test-writer agent

**Arguments**: $ARGUMENTS

**Parsing Arguments:**
1. Determine base branch: First argument (default: main)
2. Remaining arguments are specific files to generate tests for

**Base branch**: First argument or "main" if not specified

**File paths**: Any additional arguments after base branch

**Task**: Generate appropriate tests for all testable files changed in the current branch. Create PHPUnit Feature tests for controllers, Unit tests for services/models, and Vitest tests for Vue components.

The test-writer agent will:
- Identify changed files that need tests (Controllers, Services, Models, Vue components)
- Check if test files already exist
- Read source files to understand methods and behaviours
- Generate comprehensive test files following project patterns
- Create tests that cover authentication, authorization, validation, and business logic
- Use factories for model creation
- Follow arrange-act-assert pattern

**Output:**
- Creates new test files in appropriate locations
- tests/Feature/ for controller tests
- tests/Unit/ for service and model tests
- resources/js/**/__tests__/ for Vue component tests
- Provides commands to run the generated tests
