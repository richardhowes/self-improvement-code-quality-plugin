# Code Quality Plugin

Complete code quality solution for VILT stack applications (Vue 3, Inertia.js, Laravel, Tailwind CSS) with automated review, security scanning, query optimization, migration validation, and test generation.

## Features

### Commands (7)
- **`/code-review`** - Comprehensive VILT stack code analysis with 12 check categories
- **`/code-fix`** - Interactive fix application with smart patterns
- **`/security-audit`** - Security vulnerability scanning (XSS, SQL injection, authorization)
- **`/optimize-queries`** - N+1 query detection and eager loading analysis
- **`/validate-migrations`** - Migration safety and MariaDB compatibility checks
- **`/generate-tests`** - Automated PHPUnit and Vitest test generation
- **`/reflect`** - Learn from session corrections and update project skills

### Skills (4)
- **VILT Coding Standards** - Auto-enforces patterns when writing code
- **Inertia Patterns** - Prevents axios usage, enforces useForm/router
- **Component Hierarchy** - Guides ShadCN-Vue vs custom component selection
- **Reflection** - Meta-skill for self-improving project-specific learning

### Key Capabilities
- Code duplication detection with trait extraction
- Progress tracking in CODE_REVIEW.md
- Auto-approve options for batch fixing
- Translation requirement detection
- Debug code detection (dd, dump, console.log)
- Laravel/PHP standards enforcement
- TypeScript strictness checks
- Accessibility (a11y) checks
- Smart fix patterns (auto-generate translation keys, trait extraction helper)
- **Self-improving skills** - Learn from corrections and update project rules

## Installation

```bash
cd ~/.claude/plugins
git clone git@github.com:resrequest/resrequest-plugins.git
```

Or add to your project-specific `.claude/plugins/` directory.

## Commands

### `/code-review`

Review all code changes in the current branch.

```bash
# Basic review
/code-review

# Review against specific base branch
/code-review develop

# Review and automatically start fixing
/code-review --fix

# Review specific files
/code-review main app/Http/Controllers/UserController.php
```

**What it checks (12 categories):**
1. VILT best practices
2. Inertia usage (no axios)
3. Translation requirements
4. Self-documenting code
5. Debugging code
6. Laravel coding standards
7. Code duplication (DRY)
8. Code quality & security
9. Composable usage
10. TypeScript strictness
11. Performance patterns
12. Accessibility (a11y)

**Output:** `CODE_REVIEW.md`

### `/code-fix`

Apply fixes from CODE_REVIEW.md interactively.

```bash
# Basic fix
/code-fix

# Filter by priority
/code-fix --critical-only
/code-fix --important-only

# Auto-approve by priority
/code-fix --yes-critical
/code-fix --yes-important
/code-fix --yes-all

# Fix specific file
/code-fix app/Http/Controllers/UserController.php
```

**Smart Fix Patterns:**
- Auto-generates translation keys with lang file suggestions
- Complete trait extraction for code duplication
- Multi-step handling for complex refactoring

**Output:** Updates `CODE_REVIEW.md`, creates `FIXES_APPLIED.md`

### `/security-audit`

Scan for security vulnerabilities.

```bash
# Audit all changed files
/security-audit

# Audit against specific branch
/security-audit develop

# Audit specific paths
/security-audit main app/Http/Controllers/
```

**What it detects:**
- SQL injection (raw queries, unparameterised input)
- XSS in Vue (v-html with user input)
- Mass assignment ($request->all())
- Missing authorization checks
- Exposed secrets (API keys, passwords)
- CSRF vulnerabilities
- Authentication bypass
- IDOR vulnerabilities
- Insecure file uploads
- Sensitive data in logs

**Output:** `SECURITY_AUDIT.md` with severity levels and CWE references

### `/optimize-queries`

Analyse database query performance.

```bash
# Analyse all changed files
/optimize-queries

# Analyse specific branch
/optimize-queries develop
```

**What it detects:**
- N+1 queries (loops accessing relationships)
- Missing eager loading in controllers
- Resource files accessing unloaded relationships
- Inefficient query patterns (query in loop, multiple queries for same data)
- Missing database indexes

**Output:** `QUERY_ANALYSIS.md` with fix recommendations

### `/validate-migrations`

Validate migration safety and compatibility.

```bash
# Validate all changed migrations
/validate-migrations

# Validate specific branch
/validate-migrations develop
```

**What it checks:**
- Rollback capability (down() method)
- Data safety (destructive operations)
- MariaDB 10.0 compatibility (JSON columns, virtual columns)
- Index validation (foreign keys, frequently queried columns)
- Foreign key issues (cascade behaviour)
- Migration order dependencies

**Output:** `MIGRATION_REVIEW.md` with safety assessment

### `/generate-tests`

Generate tests for changed files.

```bash
# Generate tests for all changed files
/generate-tests

# Generate tests for specific branch
/generate-tests develop

# Generate tests for specific file
/generate-tests main app/Http/Controllers/BookingController.php
```

**What it generates:**
- PHPUnit Feature tests for controllers (with Inertia assertions)
- PHPUnit Unit tests for services and models
- Vitest tests for Vue components (with @vue/test-utils)

**Output:** Test files in `tests/Feature/`, `tests/Unit/`, `resources/js/**/__tests__/`

### `/reflect`

Learn from the current session and update project skills.

```bash
# Reflect on current session
/reflect

# Focus on specific skill file
/reflect vilt-patterns
```

**What it does:**
1. Analyses the conversation for user corrections and preferences
2. Extracts atomic rules in "Do X / Never Y" format
3. Creates/updates skill files in the target project's `.claude/skills/` directory
4. Commits changes separately from code

**Trigger phrases:**
- "reflect"
- "don't do this again"
- "remember this for next time"
- "update your skills"

**Output:** Updates `.claude/skills/*.md` files in target project

**Example session:**
```
User: Help me create a booking service
Claude: [Creates service without eager loading]
User: No, you need to eager load the property relationship
Claude: [Fixes it]
...
User: reflect

🔍 Analysing session for learnings...

Found 1 correction pattern:
- Missing eager loading in service methods

📝 Proposed skill update:
File: .claude/skills/vilt-patterns.md
- [2025-01-09] Always eager load relationships in service methods that return collections

Apply this update? [Yes/No/Edit]
> Yes

✅ Skill updated
📋 Committed: chore(skills): reflect session learnings
```

## Skills

Skills provide "always-on" guidance when writing code.

### VILT Coding Standards

Enforces when writing Vue/Laravel/TypeScript code:
- `<script setup lang="ts">` syntax
- TypeScript interfaces for props/emits
- Composition API (no Options API)
- `useForm()` for forms
- Form Requests for validation
- Happy path last pattern

### Inertia Patterns

Enforces when working with data fetching:
- NEVER use axios, fetch, or HTTP clients
- Use `router.reload()` for data fetching
- Use `useForm()` for form handling
- Use `router.visit()` for navigation
- Access shared data via `usePage()`

### Component Hierarchy

Guides when creating Vue components:
- Check ShadCN-Vue first (`@/components/ui/`)
- Use FloatingLabelInput for ALL form fields
- Never modify files in `@/components/ui/`
- Use Tailwind utilities - no custom CSS

### Reflection (Meta-Skill)

Enables self-improving project-specific learning:
- Learns from user corrections during sessions
- Updates skill files in target project's `.claude/skills/`
- Commits changes separately from code
- Only runs when explicitly triggered

## Typical Workflow

### Comprehensive Review and Fix

```bash
# Review with all checks
/code-review --fix

# Security audit for sensitive features
/security-audit

# Check query performance
/optimize-queries

# Validate migrations before running
/validate-migrations

# Generate missing tests
/generate-tests

# Final review
/code-review
```

### Before Merge Request

```bash
# Full review
/code-review --fix

# Security check
/security-audit

# Verify no issues
/code-review
# Should show minimal or no issues

# Push
git push
```

## Issue Priorities

### [CRITICAL] - Must Fix Before Merge
- Debugging code (dd, dump, console.log)
- Security vulnerabilities
- Missing authorization checks
- Improper Inertia usage (axios imports)

### [IMPORTANT] - Should Fix Before Merge
- Hardcoded strings needing translation
- Code duplication (DRY violations)
- TypeScript issues (any type, missing interfaces)
- Laravel standard violations
- N+1 query issues

### [SUGGESTION] - Consider for Future
- Performance optimisations (v-memo, shallowRef)
- Accessibility improvements
- Code style improvements

## Configuration

### .gitignore

```gitignore
# Code review working files
CODE_REVIEW.md
FIXES_APPLIED.md
SECURITY_AUDIT.md
QUERY_ANALYSIS.md
MIGRATION_REVIEW.md
```

## Version History

See [CHANGELOG.md](CHANGELOG.md) for detailed version history.

Current version: **3.1.0**

## Support

For issues or feature requests, please contact the ResRequest team or open an issue in the repository.

## License

Proprietary - ResRequest Team
