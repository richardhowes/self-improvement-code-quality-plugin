# Code Quality Plugin

Complete code quality solution for VILT stack applications (Vue 3, Inertia.js, Laravel, Tailwind CSS) with automated review and interactive fixing.

## Features

- **Automated Code Review**: Comprehensive VILT stack code analysis with `/code-review`
- **Interactive Code Fixing**: Apply fixes from review with `/code-fix`
- **Code Duplication Detection**: Identifies duplicate methods and suggests trait extraction
- **Progress Tracking**: Updates CODE_REVIEW.md as fixes are applied
- **Auto-Approve Options**: Batch fix issues by priority level
- **Translation Requirements**: Flags hardcoded strings needing translation
- **Debug Code Detection**: Catches dd(), dump(), console.log(), etc.
- **Laravel Standards**: Enforces Laravel and PHP best practices
- **Inertia Best Practices**: Ensures proper Inertia usage (no axios)

## Installation

Add this plugin to your Claude Code configuration:

```bash
cd ~/.claude/plugins
git clone git@github.com:resrequest/resrequest-plugins.git
```

Or add to your project-specific `.claude/plugins/` directory:

```bash
cd your-project/.claude/plugins
git clone git@github.com:resrequest/resrequest-plugins.git
```

The plugin will be automatically loaded when you start Claude Code.

## Commands

### `/code-review`

Review all code changes in the current branch.

**Basic usage:**
```bash
/code-review
```

**With options:**
```bash
# Review against specific base branch
/code-review develop

# Review and automatically start fixing
/code-review --fix

# Review against specific branch and auto-fix
/code-review --fix develop

# Review specific files only
/code-review main app/Http/Controllers/UserController.php

# Review specific file and auto-fix
/code-review --fix main app/Http/Controllers/UserController.php

# Review multiple files
/code-review main app/Models/User.php app/Services/UserService.php
```

**What it checks:**
- VILT best practices (Vue 3, Inertia.js, Laravel, Tailwind)
- Improper Inertia usage (axios imports, HTTP clients)
- Hardcoded strings needing translation
- Debugging code (dd, dump, console.log)
- Unnecessary comments
- Code duplication and DRY violations
- Laravel coding standards
- Security vulnerabilities
- Performance issues

**Output:** Creates `CODE_REVIEW.md` with detailed findings grouped by file and priority.

**Pro tip:** Use `--fix` flag to automatically launch `/code-fix` after the review completes, creating a seamless review-to-fix workflow.

### `/code-fix`

Apply fixes from CODE_REVIEW.md interactively.

**Basic usage:**
```bash
/code-fix
```

**Filter by priority:**
```bash
# Fix only critical issues
/code-fix --critical-only

# Fix only important issues
/code-fix --important-only

# Fix only suggestions
/code-fix --suggestions-only
```

**Auto-approve options:**
```bash
# Auto-approve all critical fixes (no prompts)
/code-fix --yes-critical

# Auto-approve all important fixes
/code-fix --yes-important

# Auto-approve all suggestion fixes
/code-fix --yes-suggestions

# Auto-approve ALL fixes (use with caution!)
/code-fix --yes-all
```

**Combined usage:**
```bash
# Fix only critical issues and auto-approve them
/code-fix --critical-only --yes-critical

# Fix critical and important, auto-approve both
/code-fix --yes-critical --yes-important

# Fix specific file only
/code-fix app/Http/Controllers/UserController.php
```

**Interactive options:**
During fixing, you can choose:
- **Yes** - Apply this fix
- **Yes to all [PRIORITY]** - Apply this and all remaining fixes of same priority
- **No** - Skip this fix
- **Skip all [PRIORITY]** - Skip all remaining fixes of same priority
- **Stop** - Stop fixing and generate summary

**Output:** Updates CODE_REVIEW.md with progress and creates `FIXES_APPLIED.md` summary.

## Typical Workflow

### 1. Seamless Review and Fix (Recommended)

```bash
# Make your code changes
git add .
git commit -m "Add user profile feature"

# Review and automatically start fixing (one command!)
/code-review --fix

# Review CODE_REVIEW.md in your editor
# Fix issues interactively through the prompts

# Verify fixes were applied correctly in your editor
# Run tests
php artisan test

# Re-run review to verify
/code-review

# Commit fixes
git add .
git commit -m "Apply code review fixes"
```

### 2. Traditional Two-Step Workflow

```bash
# Make your code changes
git add .
git commit -m "Add user profile feature"

# Review your changes
/code-review

# Review CODE_REVIEW.md in your editor
# See what issues were found

# Fix issues interactively
/code-fix

# Or auto-fix critical issues
/code-fix --yes-critical

# Verify fixes were applied correctly in your editor
# Run tests
php artisan test

# Re-run review to verify
/code-review

# Commit fixes
git add .
git commit -m "Apply code review fixes"
```

### 3. Quick Fix Workflow

```bash
# Review and immediately fix all critical issues (fully automated)
/code-review --fix
# Then choose "Yes to all [CRITICAL]" when prompted
# Or run: /code-fix --critical-only --yes-critical

# Review
php artisan test
git add . && git commit -m "Fix critical issues"
```

### 4. Before Merge Request

```bash
# Full review and interactive fixing (one command)
/code-review --fix

# Address all issues, then verify
/code-review
# Should show minimal or no issues

# Create merge request
git push
```

## Issue Priorities

The plugin categorizes issues into three priority levels:

### [CRITICAL] - Must Fix Before Merge
- Debugging code (dd, dump, console.log)
- Security vulnerabilities
- Missing authorization checks
- Improper Inertia usage (axios imports)
- Breaking errors

### [IMPORTANT] - Should Fix Before Merge
- Hardcoded strings needing translation
- Code duplication (DRY violations)
- Laravel standard violations
- Unnecessary comments
- Performance issues (N+1 queries)
- Missing validation

### [SUGGESTION] - Consider for Future
- Code style improvements
- Minor refactoring opportunities
- Documentation suggestions
- Component organization

## Configuration

### .gitignore

The plugin generates working files that typically should not be committed:

```gitignore
# Code review working files
CODE_REVIEW.md
FIXES_APPLIED.md
```

However, some teams prefer to commit CODE_REVIEW.md to PRs for discussion. Choose what works for your workflow.

### Laravel Guidelines

The plugin respects Laravel coding standards from `~/.claude/laravel-php-guidelines.md`. Key standards enforced:

- Typed properties over docblocks
- Constructor property promotion
- Happy path last (early returns)
- Avoid else statements
- Array notation for validation rules
- Short nullable syntax: `?Type`
- PSR-12 compliance

## Examples

### Example 1: Debug Code Detection

**CODE_REVIEW.md:**
```markdown
## File: `app/Services/UserService.php`

### Line 34: [CRITICAL] Debugging Code
**Issue Type**: Debug Code
**Problem**: Found dd() statement that should be removed
**Why it matters**: Debugging code should never be committed to the repository
**Fix**:
Remove line 34: dd($data);
```

**Fix with:**
```bash
/code-fix --yes-critical
```

### Example 2: Translation Requirements

**CODE_REVIEW.md:**
```markdown
## File: `resources/js/Pages/Dashboard.vue`

### Line 23: [IMPORTANT] Translation Required
**Issue Type**: Translation
**Problem**: Hardcoded string "Welcome to Dashboard"
**Why it matters**: Not translatable for multi-language support
**Fix**:
Replace with: {{ $t('dashboard.welcome') }}
```

**Fix with:**
```bash
/code-fix
# Choose "Yes" when prompted
```

### Example 3: Code Duplication

**CODE_REVIEW.md:**
```markdown
## Files: Multiple Mail Notification Classes

### [IMPORTANT] Code Duplication - Extract to Trait
**Issue Type**: Code Duplication / DRY Principle
**Files Affected**:
- app/Mail/CommentReactionNotification.php
- app/Mail/CommentReplyNotification.php
- app/Mail/CommentMentionNotification.php

**Problem**: All 3 mail classes have identical sanitizeCommentContent() method
**Why it matters**: Violates DRY principle. Bug fixes must be applied to all files
**Fix**: Create app/Traits/SanitizesCommentContent.php and use trait in all classes
```

## Tips for Best Results

### For Reviews

1. **Use --fix flag** - Streamline your workflow with `/code-review --fix`
2. **Commit your changes first** - Review works best with committed changes
3. **Review early and often** - Don't wait until you have hundreds of changes
4. **Review per feature** - Keep branches focused and reviewable
5. **Check the full report** - Open CODE_REVIEW.md in your editor for details

### For Fixes

1. **Start with critical** - Fix security and debugging issues first
2. **Review before applying** - Check the proposed fix makes sense
3. **Test after fixing** - Always run tests after applying fixes
4. **Use auto-approve wisely** - Great for obvious fixes like debug code removal
5. **Skip when unsure** - If a fix doesn't look right, skip it and fix manually

### For Teams

1. **Run before pushing** - Catch issues before code review
2. **Use in CI/CD** - Automate review generation in pipelines
3. **Share CODE_REVIEW.md** - Include in PRs for discussion
4. **Establish standards** - Agree on which issues warrant blocking merge

## Troubleshooting

### No CODE_REVIEW.md found
- Run `/code-review` first before running `/code-fix`
- Ensure you're in the project root directory

### No files to review
- Make sure you have committed or staged changes
- Check you're on a branch (not detached HEAD)
- Verify files are changed from base branch

### Fixes not applying correctly
- Check file hasn't changed since review
- Verify line numbers still match
- Review changes in your editor before continuing

### Too many issues
- Use filters: `--critical-only` or `--important-only`
- Fix incrementally: Fix critical, test, then important
- Use auto-approve for obvious fixes: `--yes-critical`

## Version History

See [CHANGELOG.md](CHANGELOG.md) for detailed version history.

Current version: **2.4.0**

## Support

For issues or feature requests, please contact the ResRequest team or open an issue in the repository.

## License

Proprietary - ResRequest Team
