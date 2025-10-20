Perform a comprehensive VILT stack code review on the current changes or specified files.

Review the code for:

1. **VILT Best Practices**
   - Vue 3 Composition API usage and component structure
   - Proper Inertia.js patterns (forms, links, navigation)
   - Laravel conventions (routes, controllers, models, validation)
   - Tailwind CSS utility-first approach

2. **Inertia Usage**
   - Verify Inertia is used for all data fetching and navigation
   - Flag any axios imports or HTTP client usage (should use Inertia instead)
   - Check for proper Inertia form handling with useForm

3. **Translation Requirements**
   - Identify hardcoded user-facing strings in Vue components
   - Identify hardcoded user-facing strings in Laravel (controllers, validation messages)
   - Flag strings that should use Laravel's `__()` helper or Vue's translation methods
   - Ignore: variable names, technical strings, config values, console logs

4. **Code Quality**
   - Component organization and single responsibility
   - Proper TypeScript/prop types in Vue components
   - Laravel validation and error handling
   - Security concerns (XSS, SQL injection, auth)

Provide actionable feedback with:
- Specific file paths and line numbers
- Clear explanation of the issue
- Suggested fix or code example
- Priority level (critical, important, suggestion)

Focus on recent changes first, but analyze the entire context when needed.
