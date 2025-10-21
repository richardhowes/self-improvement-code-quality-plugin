# Plugin Roadmap

Recommendations for future Claude Code plugins in the ResRequest marketplace.

## Current State

**code-quality plugin (v2.0.0)**
- `/code-review` - Comprehensive VILT stack review with CODE_REVIEW.md output
- `/code-fix` - Interactive fix application
- Strong focus on: VILT best practices, translations, Inertia usage, debugging code removal, Laravel standards

---

## Recommended New Plugins

### 1. Translation Management Plugin (HIGH PRIORITY)

Since code-review already identifies hardcoded strings, automate the complete translation workflow.

#### Commands

**`/extract-translations`** - Automatically extract hardcoded strings and add to language files
- Parse CODE_REVIEW.md for translation issues
- Generate new translation keys (e.g., `users.delete_confirmation`)
- Update Vue files to use `$t('translation.key')`
- Update Laravel files to use `__('translation.key')`
- Update `lang/en/*.php` files with new keys
- Show summary of extracted strings

**`/sync-translations`** - Sync translation keys across locales
- Compare `lang/en/` with `lang/es/`, `lang/fr/`, etc.
- Report missing keys per locale
- Optionally add placeholders for missing translations
- Generate translation coverage report

**`/find-unused-translations`** - Detect orphaned translation keys
- Scan all language files
- Search for usage in Vue and Laravel files
- Report unused keys that can be removed
- Clean up translation files

#### Why This Matters
- Completes the translation workflow that code-review starts
- Automates tedious manual work
- High ROI since ResRequest likely needs i18n
- Reduces human error in translation key management

#### Implementation Notes
- Agent: `translation-manager`
- Output: `TRANSLATIONS_REPORT.md`
- Integrates with existing `/code-review` output

---

### 2. Testing Plugin (HIGH PRIORITY)

ResRequest projects need comprehensive testing coverage with minimal developer effort.

#### Commands

**`/generate-tests`** - Generate PHPUnit tests for controllers/services
- Analyze controller methods and their dependencies
- Generate feature tests with proper setup/assertions
- Include authorization tests (policies/gates)
- Generate request validation tests
- Create database factory usage
- Follow Laravel testing best practices

**`/generate-component-tests`** - Generate Vue component tests
- Use Vitest/Vue Test Utils
- Test component props, events, slots
- Test Inertia form submissions
- Test computed properties and reactivity
- Generate mock data for tests

**`/test-coverage`** - Analyze test coverage gaps
- Identify untested controller methods
- Identify untested Vue components
- Suggest critical paths to test
- Generate test stubs for missing coverage
- Prioritize by risk (auth, payments, data mutation)

#### Why This Matters
- Testing is critical but time-consuming
- Automation saves hours of boilerplate writing
- Increases overall code quality and confidence
- Reduces bugs in production

#### Implementation Notes
- Agent: `test-generator`
- Output: `TEST_COVERAGE_REPORT.md`
- Generate actual test files in appropriate directories
- Should understand ResRequest testing conventions

---

### 3. Documentation Plugin (HIGH PRIORITY)

Keep documentation current and comprehensive with minimal manual effort. **PM currently does this manually - immediate automation opportunity.**

#### Commands

**`/generate-feature-docs`** - Generate feature documentation (PM's current manual process)
- Automatically extract current branch name (removes `feature/` prefix)
- Analyze all changes in the branch (commits + uncommitted)
- Generate two separate files:
  - `[branch-name]_Technical-Documentation.md` - For developers
  - `[branch-name]_User-Guide.md` - For support team
- Include:
  - What was changed/added (features, routes, database changes)
  - Permissions and authorization rules
  - Limitations and edge cases
  - Access restrictions
  - Screenshots/examples where applicable
- Use UK English throughout
- Run before creating merge request

**`/generate-api-docs`** - Generate API documentation
- Parse Laravel routes and controllers
- Extract request validation rules from FormRequests
- Document response structures
- Include example requests/responses
- Create OpenAPI/Swagger specification
- Generate Postman collection

**`/document-components`** - Vue component documentation
- Extract component props, emits, slots
- Generate usage examples
- Document component dependencies
- Create component catalog/style guide
- Generate Storybook stories

**`/update-readme`** - Intelligent README generation
- Document setup instructions
- List available routes
- Document environment variables
- Include testing instructions
- Add development workflow

#### Why This Matters
- **PM already doing `/generate-feature-docs` manually** - immediate time savings and ROI
- Ensures consistent documentation format across all features
- Support team gets better handoff documentation
- Reduces merge request review time (context already documented)
- API docs critical for frontend/backend integration
- Component catalog helps team collaboration
- Automation ensures docs stay current

#### Implementation Notes
- Agent: `feature-documenter`
- Output: `[branch-name]_Technical-Documentation.md`, `[branch-name]_User-Guide.md`
- Should analyze git diff, routes, migrations, policies
- Integrates with `/prepare-mr` workflow
- Should follow ResRequest documentation standards
- Could generate interactive documentation

---

### 4. Database & Performance Plugin (MEDIUM PRIORITY)

Catch expensive database and performance issues before they reach production.

#### Commands

**`/detect-n+1`** - Scan for N+1 query issues
- Analyze Eloquent queries in controllers and services
- Detect missing `with()` calls for relationships
- Suggest eager loading solutions
- Generate optimized code
- Show query count comparisons

**`/review-migrations`** - Migration best practices check
- Check for missing indexes on foreign keys
- Verify foreign key constraints are properly defined
- Suggest composite indexes for common queries
- Check for proper column types and nullable settings
- Validate migration rollback methods (down migrations)

**`/generate-factory`** - Create factories from models
- Read model properties and relationships
- Generate realistic factory definitions
- Include relationship factory states
- Add faker methods appropriate to field types
- Follow Laravel factory conventions

**`/optimize-queries`** - Suggest query optimizations
- Analyze slow queries in code
- Suggest indexes
- Recommend query refactoring
- Detect unnecessary SELECT * queries

#### Why This Matters
- Performance issues are expensive to fix later
- N+1 queries are common and hard to spot
- Early detection saves debugging time
- Database optimization has huge impact

#### Implementation Notes
- Agent: `performance-analyzer`
- Output: `PERFORMANCE_REPORT.md`
- Could integrate with Laravel Debugbar output
- Should check against common Laravel anti-patterns

---

### 5. Git & Workflow Plugin (LOWER PRIORITY)

Streamline team workflow and merge request processes.

#### Commands

**`/prepare-mr`** - Pre-merge request workflow
- Run `/code-review` automatically
- Run PHPUnit and Vue tests
- Check for debugging code (dd, console.log)
- Verify translations are complete
- Generate comprehensive MR description
- Create checklist of items addressed

**`/generate-changelog`** - Create changelog from commits
- Parse commit messages since last tag
- Group by feature/fix/breaking changes
- Format for CHANGELOG.md
- Follow semantic versioning
- Generate release notes

**`/branch-cleanup`** - Identify merged/stale branches
- List merged branches that can be deleted
- Identify stale branches (no activity in X days)
- Show last commit info
- Optionally delete local and remote branches

**`/review-commits`** - Commit message quality check
- Check commit message format
- Suggest improvements
- Verify conventional commits format
- Check for meaningful descriptions

#### Why This Matters
- Streamlines team workflow
- Ensures MRs are high quality
- Reduces reviewer burden
- Maintains clean git history

#### Implementation Notes
- Agent: `workflow-manager`
- Integrates with existing `/code-review`
- Should respect team's git conventions
- Nice-to-have but lower priority

---

## Top 3 Recommendations to Start

### 1. Documentation Plugin
**Priority: HIGHEST**
- **PM already doing this manually** - immediate time savings
- `/generate-feature-docs` command directly maps to existing manual workflow
- Clear, well-defined requirements from PM
- Ensures consistent documentation format across features
- Support team gets better handoff documentation
- Quick win that demonstrates plugin value

### 2. Translation Management Plugin
**Priority: HIGH**
- Natural extension of existing code-review functionality
- Automates extremely tedious manual work
- High impact for internationalized ResRequest projects
- Low complexity to implement (builds on existing translation detection)

### 3. Testing Plugin
**Priority: HIGH**
- Critical quality tool that developers need
- Complements code-review/code-fix workflow
- Developers often skip tests due to time constraints
- High value automation opportunity

---

## Implementation Strategy

### Phase 1: Quick Wins (Immediate Value)
1. **`/generate-feature-docs`** - PM's current manual process, clear requirements, immediate ROI
2. **`/extract-translations`** - Builds directly on existing translation detection in code-review
3. **`/detect-n+1`** - High value, relatively straightforward to implement

### Phase 2: Enhanced Capabilities
4. **`/generate-tests`** - Most requested by developers, clear patterns to follow
5. **`/sync-translations`** and `/find-unused-translations` - Complete the translation suite
6. **`/test-coverage`** and `/generate-component-tests` - Complete the testing suite

### Phase 3: Advanced Features
7. **`/review-migrations`** and `/generate-factory` - Complete the database suite
8. **`/generate-api-docs`** - High value for team collaboration
9. **`/document-components`** - Completes documentation needs

### Phase 4: Workflow Integration
10. **`/prepare-mr`** - Workflow automation (integrates code-review + feature-docs + tests)

### Phase 5: Nice-to-Haves
11. Remaining workflow commands as needed

---

## Plugin Architecture Pattern

Each new plugin should follow the established pattern from `code-quality`:

### Structure
```
plugin-name/
├── .claude-plugin/
│   └── plugin.json           # Plugin metadata
├── agents/
│   └── agent-name.md         # Specialized agent with detailed instructions
└── commands/
    └── command-name.md       # Command that delegates to agent
```

### Key Principles
- **Agent-based architecture** - Separate context window for complex tasks
- **Markdown reports** - Generate persistent files (like CODE_REVIEW.md)
- **Interactive when needed** - Ask permission for destructive changes
- **ResRequest/VILT specific** - Tailored to team's stack and conventions
- **Priority-based** - CRITICAL → IMPORTANT → SUGGESTION
- **Never auto-commit** - User reviews changes in editor first

### Agent Tools
Common tool combinations by plugin type:
- **Analysis agents**: Bash, Read, Grep, Glob, Write (for reports)
- **Fixer agents**: Bash, Read, Edit, Write, Grep, Glob
- **Generator agents**: Bash, Read, Write, Grep, Glob

---

## Success Metrics

### For Translation Plugin
- Number of translations extracted per run
- Reduction in translation-related code review issues
- Time saved vs manual translation extraction

### For Testing Plugin
- Test coverage increase percentage
- Number of tests generated
- Reduction in bugs found in production

### For Performance Plugin
- Number of N+1 queries detected
- Performance improvements measured
- Reduced database query counts

---

## Questions to Consider

Before implementing, discuss with team:

1. **Translation keys**: What naming convention? (e.g., `module.action.element`)
2. **Test framework**: PHPUnit + Pest? Vue Test Utils + Vitest?
3. **Performance thresholds**: What query count triggers N+1 warning?
4. **Documentation format**: OpenAPI 3.0? Markdown? Both?
5. **Workflow preferences**: Required checks before MR creation?

---

## Next Steps

1. Review this roadmap with the ResRequest team
2. Prioritize based on current pain points
3. Start with `/extract-translations` as proof of concept
4. Gather feedback and iterate
5. Build out remaining plugins based on success

---

*Last updated: 2025-10-21*
