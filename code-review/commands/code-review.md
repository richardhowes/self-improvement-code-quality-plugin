---
description: Review VILT stack code changes in current branch
argument-hint: [base-branch] [file-paths...]
allowed-tools: [Bash, Read, Grep, Glob, Edit]
---

Perform a comprehensive VILT stack code review on files changed in the current branch.

## Scope
Review ONLY files that have been modified in the current branch:
1. Determine the base branch (main/master or $1 if provided as first argument)
2. Get all files changed in this branch: `git diff <base-branch>...HEAD --name-only`
3. Get any uncommitted changes: `git status --short` and `git diff HEAD --name-only`
4. If additional file paths provided in $ARGUMENTS, review only those specific files
5. Otherwise, review all files from steps 2-3 (both committed and uncommitted changes in the branch)
6. Do NOT review unchanged files outside the current branch's scope

This ensures you review ALL changes in the current branch (committed + uncommitted), not the entire codebase.

## Review Checklist

### 1. VILT Best Practices
- Vue 3 Composition API usage and component structure
- Proper Inertia.js patterns (forms, links, navigation)
- Laravel conventions following @~/.claude/laravel-php-guidelines.md
- Tailwind CSS utility-first approach

### 2. Inertia Usage
- Verify Inertia is used for all data fetching and navigation
- Flag any axios imports or HTTP client usage (should use Inertia instead)
- Check for proper Inertia form handling with useForm
- Ensure no direct HTTP requests that bypass Inertia

### 3. Translation Requirements
- Identify hardcoded user-facing strings in Vue components
- Identify hardcoded user-facing strings in Laravel (controllers, validation messages, blade views)
- Flag strings that should use Laravel's `__()` helper or Vue's translation methods
- Ignore: variable names, technical strings, config values, console/debug logs

### 4. Self-Documenting Code
**CRITICAL**: Flag unnecessary comments that could be replaced with expressive code:
- Comments explaining what code does (should be obvious from code itself)
- Commented-out code blocks (should be removed, git history preserves it)
- Obvious comments like `// Loop through users` or `// Get user`
- Comments that duplicate method/function names

**Keep**:
- PHPDoc type hints for complex arrays/generics
- Why explanations for non-obvious business logic
- TODO/FIXME with context
- License headers

### 5. Debugging Code Detection
**CRITICAL**: Flag and recommend removal of debugging code:

**PHP/Laravel:**
- `dd()`, `dump()`, `ray()`, `var_dump()`, `print_r()`
- `error_log()`, `var_export()`
- `\Log::debug()` statements (unless part of proper logging strategy)

**JavaScript/Vue:**
- `console.log()`, `console.debug()`, `console.table()`, `console.dir()`
- `debugger;` statements
- `alert()`, `confirm()` for debugging

**Exceptions:** Allow logging in proper error handling contexts (e.g., `\Log::error()` in catch blocks)

### 6. Laravel Code Standards
Apply standards from @~/.claude/laravel-php-guidelines.md:
- Typed properties over docblocks
- Constructor property promotion when all properties can be promoted
- Happy path last, early returns for errors
- Avoid else statements when possible
- Array notation for validation rules
- Proper docblock formatting with imported classnames
- Short nullable syntax `?Type` not `Type|null`

### 7. Code Quality
- Component organization and single responsibility
- Proper TypeScript/prop types in Vue components
- Laravel validation and error handling
- Security concerns (XSS, SQL injection, auth, mass assignment)
- PSR-12 compliance

## Output Format

For each issue found, provide:
- **File path and line number** (e.g., `app/Http/Controllers/UserController.php:45`)
- **Priority:** `[CRITICAL]`, `[IMPORTANT]`, or `[SUGGESTION]`
- **Issue type:** VILT, Inertia, Translation, Comment, Debug Code, Laravel Standard, Security, etc.
- **Clear explanation** of the problem
- **Suggested fix** with code example when applicable

Group findings by file for easier navigation.

## Summary
End with:
- Total files reviewed
- Count of issues by priority
- High-priority actions needed before merge
