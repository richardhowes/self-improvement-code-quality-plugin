# ResRequest Plugins

Claude Code plugins for ResRequest development, providing code quality tools and automated reviews for VILT stack projects.

## What's Included

### Code Review Plugin

Automated code reviewer powered by a specialized **vilt-reviewer agent** for VILT stack best practices:
- **Vue 3**: Composition API, component structure, TypeScript
- **Inertia.js**: Proper usage patterns, form handling, avoiding axios
- **Laravel**: RESTful routes, validation, Eloquent, security, coding standards
- **Tailwind CSS**: Utility-first approach, responsive design
- **Translation Detection**: Flags hardcoded user-facing strings
- **Code Cleanliness**: Detects debugging code and unnecessary comments

## Installation

### 1. Add the ResRequest Marketplace

**Option A: From GitLab (Recommended for teams)**

```bash
/plugin marketplace add https://gitlab.com/resrequest/resrequest-plugins
```

**Option B: Local development**

If you've cloned the repository locally, add it from your local path:

```bash
# macOS/Linux
/plugin marketplace add ~/path/to/resrequest-plugins

# Windows
/plugin marketplace add C:\path\to\resrequest-plugins

# Or use absolute path from anywhere
/plugin marketplace add /absolute/path/to/resrequest-plugins
```

### 2. Install the Code Review Plugin

```bash
/plugin install code-review@resrequest
```

### 3. Verify Installation

```bash
/plugin list
```

You should see `code-review` in the installed plugins list.

## Usage

### Running a Code Review

Simply run the slash command:

```bash
/code-review
```

This will:
1. Analyze all changes in your current branch (committed + uncommitted)
2. Review code against VILT best practices and Laravel coding standards
3. Flag hardcoded strings that should be translated
4. Check for axios usage (should use Inertia instead)
5. Detect debugging code (dd(), console.log(), etc.)
6. Identify unnecessary comments that should be self-documenting code
7. Identify security concerns and code quality issues

You can optionally specify a base branch: `/code-review main` or specific files: `/code-review main app/Http/Controllers/UserController.php`

### What the Review Checks

**VILT Best Practices**
- Vue 3 Composition API patterns
- Inertia.js usage (no axios!)
- Laravel conventions and security
- Tailwind CSS utility-first approach

**Translation Requirements**
- Hardcoded button labels
- Form labels and placeholders
- Error and success messages
- Modal titles and content
- Any user-facing text

**Code Quality**
- Component structure and organization
- Proper validation and error handling
- Security vulnerabilities (XSS, SQL injection, auth)
- Performance issues (N+1 queries)
- Debugging code detection (dd(), dump(), console.log())
- Unnecessary comments (prefers self-documenting code)
- Laravel coding standards compliance

### Example Output

```
Critical Issues

1. app/Http/Controllers/UserController.php:45
   - Problem: No authorization check before deleting user
   - Why: Security vulnerability - any user can delete others
   - Fix: Add $this->authorize('delete', $user);
   - Priority: Critical

Important Improvements

1. resources/js/Pages/Dashboard.vue:23
   - Problem: Using axios to fetch data
   - Why: Should use Inertia for all data in VILT stack
   - Fix: Pass data as props from Laravel controller
   - Priority: Important

2. resources/js/Components/UserForm.vue:67
   - Problem: Hardcoded string "Save Changes"
   - Why: Not translatable for multi-language support
   - Fix: Replace with {{ $t('common.save_changes') }}
   - Priority: Important
```

## Customizing the Plugin

### Editing Review Criteria

The review behavior is defined in the specialized agent:

```
code-review/
├── agents/vilt-reviewer.md        # Agent with detailed review instructions
└── commands/code-review.md        # Command that delegates to agent
```

To customize:
1. Edit `code-review/agents/vilt-reviewer.md` to adjust review criteria and agent behavior
2. Edit `code-review/commands/code-review.md` to change how the command invokes the agent
3. Changes take effect immediately (no reinstall needed)
4. Commit and push changes to share with team

The agent-based architecture provides:
- Separate context window for reviews (doesn't clutter main conversation)
- More detailed system prompts with VILT expertise
- Reusable across multiple ResRequest projects

### Adding New Checks

Edit `agents/vilt-reviewer.md` and add your criteria to the relevant section. For example:

```markdown
### 8. Custom Business Rules
- Check for proper error logging
- Verify API rate limiting on public endpoints
- Ensure all database queries use indexes
- Validate ResRequest-specific naming conventions
```

## Development Workflow

### Testing Changes Locally

1. Make edits to plugin files
2. Reinstall the plugin:
   ```bash
   /plugin uninstall code-review
   /plugin install code-review@resrequest
   ```
3. Test with `/code-review`

### Publishing Updates

1. Update version in `code-review/.claude-plugin/plugin.json`
2. Update version in `.claude-plugin/marketplace.json`
3. Commit and push to GitLab
4. Team members will be notified of updates

## Marketplace Structure

```
resrequest-plugins/
├── .claude-plugin/
│   └── marketplace.json           # Marketplace definition
├── code-review/                   # First plugin
│   ├── .claude-plugin/
│   │   └── plugin.json           # Plugin metadata
│   ├── agents/
│   │   └── vilt-reviewer.md      # Specialized VILT review agent
│   └── commands/
│       └── code-review.md        # Slash command that delegates to agent
└── README.md                      # This file
```

## Adding More Plugins

To add a new plugin to this marketplace:

1. Create a new directory (e.g., `deployment-helper/`)
2. Add `.claude-plugin/plugin.json` with metadata
3. Add commands, skills, or hooks as needed
4. Register it in `.claude-plugin/marketplace.json`:

```json
{
  "plugins": [
    {
      "name": "code-review",
      "version": "1.0.0",
      "source": { "type": "path", "path": "./code-review" }
    },
    {
      "name": "deployment-helper",
      "version": "1.0.0",
      "source": { "type": "path", "path": "./deployment-helper" }
    }
  ]
}
```

## Tips

**For Best Results**
- Run `/code-review` before creating pull requests
- Address Critical issues first, then Important ones
- Use the review to learn VILT patterns
- Customize the plugin as you discover team-specific patterns

**Common Customizations**
- Add project-specific translation patterns
- Include custom validation rules
- Add business logic checks
- Integrate with your testing standards

## Support

For issues or suggestions:
1. Check `agents/vilt-reviewer.md` to understand the review logic
2. Edit the agent file to customize review criteria and behavior
3. Edit `commands/code-review.md` to change how the command invokes the agent
4. Share improvements with the team via GitLab

## Version History

**1.2.0** - Agent-based architecture
- Converted to specialized `vilt-reviewer` agent for enhanced expertise
- Separate context window prevents cluttering main conversation
- More detailed system prompts with comprehensive VILT patterns
- Agent reusable across multiple ResRequest projects
- Improved customization through agent configuration

**1.1.0** - Enhanced review capabilities
- Added debugging code detection (dd(), console.log(), etc.)
- Added unnecessary comment detection for self-documenting code
- Explicit branch-only scope (reviews committed + uncommitted changes)
- Laravel coding standards integration
- Support for base branch and file path arguments

**1.0.0** - Initial release
- VILT stack code review
- Translation string detection
- Inertia usage validation
- Security and quality checks
