---
description: Generate feature documentation for current branch
allowed-tools: [Task]
---

Use the `feature-documenter` agent to generate comprehensive feature documentation for the current branch.

## Instructions for the feature-documenter agent

**Task**: Generate two documentation files for the current feature branch:

1. **Technical Documentation** (`[branch-name]_Technical-Documentation.md`)
   - For developers
   - Include implementation details, routes, controllers, models, migrations
   - Document authorisation rules, policies, permissions
   - Include database changes, configuration changes
   - List testing considerations and deployment notes
   - Document known limitations

2. **User Guide** (`[branch-name]_User-Guide.md`)
   - For support team
   - Plain language, non-technical explanations
   - How to use the feature (step-by-step)
   - Permissions and access restrictions
   - Limitations and constraints
   - Troubleshooting common issues
   - Error messages and their meanings

**Requirements:**
- Use UK English throughout (authorisation, behaviour, colour, etc.)
- Extract branch name and remove `feature/` prefix for filenames
- Analyse all changes in current branch (committed + uncommitted)
- Include permissions, limitations, and access restrictions
- Be thorough and accurate
- Focus on what support team needs to help users

The feature-documenter agent will analyse git changes, routes, migrations, controllers, policies, and Vue components to generate complete documentation.
