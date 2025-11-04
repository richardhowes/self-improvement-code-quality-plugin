# Changelog

All notable changes to the code-quality plugin will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.4.0] - 2025-01-04

### Added
- `--fix` flag for `/code-review` command to automatically launch `/code-fix` after review
- Seamless review-to-fix workflow with single command
- Comprehensive README.md with installation, usage, workflow examples, and tips
- CHANGELOG.md for version history tracking
- Enhanced argument parsing documentation with clear examples

### Changed
- Improved command argument handling with clearer parsing logic
- Enhanced vilt-reviewer agent with auto-fix mode support
- Better documentation structure across all command and agent files

### Removed
- Duplicate `skills/vilt-reviewer.md` file (agent version is the canonical source)

### Documentation
- Added comprehensive README.md covering all features and workflows
- Added CHANGELOG.md with complete version history
- Added workflow examples showing review → fix patterns
- Added troubleshooting section in README
- Improved clarity of argument handling in commands

## [2.3.0] - 2025-01-04

### Added
- Auto-approve flags for `/code-fix` command to bypass permissions
- `--yes-critical` flag to automatically approve all CRITICAL fixes
- `--yes-important` flag to automatically approve all IMPORTANT fixes
- `--yes-suggestions` flag to automatically approve all SUGGESTION fixes
- `--yes-all` flag to automatically approve ALL fixes without prompting
- Interactive "Yes to all [PRIORITY]" option during fixing session
- Clear indication when fixes are auto-applied with ⚡ emoji

### Changed
- Enhanced `/code-fix` workflow to support batch fixing by priority level
- Improved user experience with auto-approve status shown in summary

### Documentation
- Added comprehensive examples for auto-approve usage
- Updated command documentation with all new flags

## [2.2.0] - 2024-10-21

### Added
- Code duplication detection across changed files
- Automatic detection of duplicate methods in multiple classes
- Trait extraction recommendations for DRY violations
- Grep-based duplicate method name detection
- Detailed examples of trait extraction in CODE_REVIEW.md

### Changed
- Enhanced vilt-reviewer agent with DRY principle checks
- Improved CODE_REVIEW.md format to include duplication findings
- Added [IMPORTANT] priority level for code duplication issues

### Documentation
- Added duplication detection examples in agent documentation
- Updated review checklist with DRY principle guidelines

## [2.1.0] - 2024-10-20

### Added
- Progress tracking in CODE_REVIEW.md with strikethrough for completed items
- Real-time CODE_REVIEW.md updates as fixes are applied
- Verification workflow prompting to re-run `/code-review` after fixes
- Interactive prompt offering to re-run code review after fixing
- Timestamp tracking for fix sessions
- Updated progress counts in "Next Steps" checklist

### Changed
- CODE_REVIEW.md is now a living document showing fix progress
- Enhanced code-fixer agent to update review file after each fix
- Improved post-fix workflow with verification options

### Documentation
- Added workflow examples showing progress tracking
- Updated FIXES_APPLIED.md format with clearer structure

## [2.0.0] - 2024-10-19

### Changed
- **BREAKING**: Renamed plugin from `code-review` to `code-quality`
- Reflects broader scope beyond just reviewing (includes fixing)
- Updated all documentation and references

### Migration
- Update your imports/references from `code-review` to `code-quality`
- Commands remain the same: `/code-review` and `/code-fix`

## [1.3.0] - 2024-10-18

### Added
- `/code-fix` command for automated code fixing
- Interactive fix application with user permission
- Issue prioritization: CRITICAL → IMPORTANT → SUGGESTION
- Fix filtering by priority level (--critical-only, --important-only, --suggestions-only)
- Fix filtering by file path
- FIXES_APPLIED.md summary generation
- Skip options: skip single fix, skip all priority level, stop fixing
- Safety features: never auto-commits changes

### Changed
- Integrated code-fixer agent with vilt-reviewer workflow
- Enhanced CODE_REVIEW.md with actionable "Actions Required Before Merge" section

## [1.2.0] - 2024-10-17

### Changed
- Converted to agent-based architecture using vilt-reviewer agent
- Improved consistency and maintainability with centralized agent logic
- Enhanced review depth and accuracy

### Added
- Dedicated vilt-reviewer agent with specialized VILT stack knowledge
- Better separation of concerns between command and review logic

## [1.1.0] - 2024-10-16

### Added
- Laravel coding standards enforcement from `~/.claude/laravel-php-guidelines.md`
- Typed properties over docblocks checking
- Constructor property promotion validation
- Happy path last / early returns checking
- Unnecessary docblock detection
- PSR-12 compliance checking
- Enhanced translation requirement detection for Vue and Laravel

### Changed
- Improved issue categorization with clearer priorities
- Enhanced CODE_REVIEW.md format with better structure
- More detailed fix recommendations with code examples

## [1.0.0] - 2024-10-15

### Added
- Initial release of code-review plugin
- `/code-review` command for VILT stack code review
- Vue 3 component analysis
- Inertia.js best practices checking (no axios enforcement)
- Laravel backend review (routes, controllers, validation)
- Tailwind CSS usage validation
- Translation file requirement detection
- Debugging code detection (dd, dump, console.log)
- Security review (XSS, SQL injection, authorization)
- CODE_REVIEW.md generation with findings grouped by file
- Priority levels: Critical, Important, Suggestion
- Review scope limited to changed files in current branch

### Features
- Comprehensive VILT stack analysis
- Constructive feedback with explanations
- Actionable fixes with code examples
- File-based output for easy review

---

## Legend

- **Added**: New features
- **Changed**: Changes in existing functionality
- **Deprecated**: Soon-to-be removed features
- **Removed**: Removed features
- **Fixed**: Bug fixes
- **Security**: Vulnerability fixes
- **Documentation**: Documentation changes
- **Migration**: Breaking changes requiring user action

[Unreleased]: https://github.com/resrequest/resrequest-plugins/compare/v2.4.0...HEAD
[2.4.0]: https://github.com/resrequest/resrequest-plugins/compare/v2.3.0...v2.4.0
[2.3.0]: https://github.com/resrequest/resrequest-plugins/compare/v2.2.0...v2.3.0
[2.2.0]: https://github.com/resrequest/resrequest-plugins/compare/v2.1.0...v2.2.0
[2.1.0]: https://github.com/resrequest/resrequest-plugins/compare/v2.0.0...v2.1.0
[2.0.0]: https://github.com/resrequest/resrequest-plugins/compare/v1.3.0...v2.0.0
[1.3.0]: https://github.com/resrequest/resrequest-plugins/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/resrequest/resrequest-plugins/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/resrequest/resrequest-plugins/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/resrequest/resrequest-plugins/releases/tag/v1.0.0
