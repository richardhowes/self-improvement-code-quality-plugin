# ResRequest Claude Code Plugin Development Brief

**Purpose**: This document provides comprehensive context for developing and enhancing Claude Code plugins (agents, skills, commands) for ResRequest VILT stack projects.

**Usage**: Copy this document to your plugin repository and reference it when building new agents or skills.

---

## Table of Contents

1. [Project Context](#1-project-context)
2. [Existing Plugin Architecture](#2-existing-plugin-architecture)
3. [Codebase Patterns Reference](#3-codebase-patterns-reference)
4. [Recommended New Agents](#4-recommended-new-agents)
5. [Recommended New Skills](#5-recommended-new-skills)
6. [Improvements to Existing Agents](#6-improvements-to-existing-agents)
7. [Implementation Guidelines](#7-implementation-guidelines)
8. [Testing Your Agents](#8-testing-your-agents)

---

## 1. Project Context

### Technology Stack (VILT)

| Layer | Technology | Version |
|-------|------------|---------|
| **V**ue | Vue 3 + Composition API | 3.4+ |
| **I**nertia | Inertia.js | Latest |
| **L**aravel | Laravel | 11.x |
| **T**ailwind | Tailwind CSS | 3.2+ |
| TypeScript | Strict mode | 5.x |
| State | Pinia + Composables | - |
| Components | ShadCN-Vue + Custom | - |

### Architecture Overview

```
enterprise_v7vilt/
├── vilt/                      # Modern VILT application
│   ├── app/
│   │   ├── Http/
│   │   │   ├── Controllers/   # 57+ controllers
│   │   │   ├── Requests/      # 60+ Form Request classes
│   │   │   ├── Resources/     # API transformation
│   │   │   └── Services/      # HTTP-level services
│   │   ├── Models/            # 38+ Eloquent models
│   │   ├── Services/          # Domain services
│   │   ├── Policies/          # Authorization
│   │   ├── Enums/             # 32+ type-safe enums
│   │   └── Mail/              # Mailable classes
│   └── resources/js/
│       ├── Pages/             # Inertia pages
│       ├── components/
│       │   ├── ui/            # ShadCN-Vue (don't modify)
│       │   └── custom/        # Project components
│       ├── composables/       # 28+ shared logic
│       ├── stores/            # Pinia (minimal use)
│       ├── services/          # API clients
│       └── types/             # TypeScript interfaces
└── v7legacy/                  # Legacy PHP 7 system
```

### Key Development Commands

```bash
# Docker environment
docker compose start web          # Start environment
docker compose exec laravel bash  # Laravel shell
docker compose exec vilt-node bash # Node shell

# Code quality
npm run lint                      # ESLint + TypeScript
npm run format                    # Prettier
php artisan test                  # PHPUnit

# No need for these (Docker provides hot reload):
# npm run dev
# php artisan serve
```

---

## 2. Existing Plugin Architecture

### code-quality@resrequest (v2.4.0)

**Commands:**
- `/code-review [--fix] [base-branch] [file-paths...]` - Comprehensive VILT code review
- `/code-fix [flags] [file-path]` - Apply fixes from CODE_REVIEW.md

**Agents:**
- `vilt-reviewer` - Reviews branch changes for VILT best practices
- `code-fixer` - Applies fixes interactively with progress tracking

**Review Checklist (enforced):**
1. VILT best practices (Vue 3, Inertia, Laravel, Tailwind)
2. Inertia usage (NO axios - CRITICAL)
3. Translation requirements (`$t()` in Vue, `__()` in Laravel)
4. Self-documenting code (remove unnecessary comments)
5. Debugging code detection (dd, console.log, etc.)
6. Laravel coding standards
7. Code duplication / DRY principle
8. Security vulnerabilities
9. N+1 query detection

### documentation@resrequest (v1.0.0)

**Commands:**
- `/generate-feature-docs` - Generate technical docs and user guide

**Agents:**
- `feature-documenter` - Analyses branch, generates two markdown files

**Output:**
- `[branch-name]_Technical-Documentation.md` - For developers
- `[branch-name]_User-Guide.md` - For support team

---

## 3. Codebase Patterns Reference

### Laravel Patterns

#### Form Request with Data Mapping
```php
// app/Http/Requests/CountryRequest.php
class CountryRequest extends BaseRequest
{
    public function rules(): array
    {
        return [
            'countryCode' => ['required', 'string', 'max:3'],
            'countryName' => ['required', 'string', 'max:100'],
        ];
    }

    // Maps Vue camelCase to DB snake_case
    public function mapping(): array
    {
        return [
            'countryCode' => 'country_code',
            'countryName' => 'country_name',
        ];
    }
}
```

#### API Resource Transformation
```php
// app/Http/Resources/CountryResource.php
class CountryResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->id,
            'countryCode' => $this->country_code,  // snake to camel
            'countryName' => $this->country_name,
            'isActive' => $this->is_active,
        ];
    }
}
```

#### Service Layer Pattern
```php
// app/Services/EmailThreadService.php
class EmailThreadService
{
    public function __construct(
        private PostmarkEmailService $postmarkService
    ) {}

    public function getEmailThreads(int $propertyId, array $filters): Collection
    {
        return EmailThread::query()
            ->where('property_id', $propertyId)
            ->with(['emails', 'linkedEntity'])  // Eager load
            ->get();
    }
}
```

#### Controller Pattern (Code Tables)
```php
// app/Http/Controllers/CountryController.php
class CountryController extends BaseCodeTableController
{
    public function index(): Response
    {
        return Inertia::render('codetable/country', [
            'countries' => CountryResource::collection(Country::active()->get()),
            'validationRules' => (new CountryRequest())->rules(),
        ]);
    }

    public function store(CountryRequest $request): RedirectResponse
    {
        Country::create($request->mapped());
        return redirect()->back();
    }
}
```

### Vue/TypeScript Patterns

#### Component Structure
```vue
<script setup lang="ts">
import { ref, computed } from 'vue'
import { useForm } from '@inertiajs/vue3'
import { Button } from '@/components/ui/button'
import FloatingLabelInput from '@/components/custom/FloatingLabelInput.vue'

interface Props {
    countries: Country[]
    validationRules: ValidationRules
}

interface Country {
    id: number
    countryCode: string
    countryName: string
    isActive: boolean
}

const props = defineProps<Props>()
const emit = defineEmits<{
    (e: 'saved', country: Country): void
}>()

const form = useForm({
    countryCode: '',
    countryName: '',
})

const submit = () => {
    form.post(route('countries.store'), {
        onSuccess: () => emit('saved', form.data() as Country),
    })
}
</script>
```

#### Composable Pattern
```typescript
// composables/useEmailThreads.ts
export function useEmailThreads(propertyId: number) {
    const threads = ref<EmailThread[]>([])
    const loading = ref(false)
    const error = ref<string | null>(null)

    const fetchThreads = async (filters: ThreadFilters) => {
        loading.value = true
        try {
            // Use Inertia, NOT axios
            router.reload({ only: ['threads'], data: filters })
        } finally {
            loading.value = false
        }
    }

    return { threads, loading, error, fetchThreads }
}
```

#### Component Hierarchy (IMPORTANT)
```
Priority order for component selection:

1. ShadCN-Vue (@/components/ui/) - Core UI library
   - Button, Card, Input, Dialog, Select, etc.
   - NEVER modify these files

2. Custom Components (@/components/custom/) - Project wrappers
   - FloatingLabelInput - Use for ALL form inputs
   - RRIcon - Custom icons
   - Feature-specific wrappers

3. Feature Components (@/components/[feature]/) - Domain specific
   - email-threads/, comments/, etc.

Import patterns:
import { Button } from '@/components/ui/button'           // ShadCN
import FloatingLabelInput from '@/components/custom/FloatingLabelInput.vue'  // Custom
```

### Common Issues Found in Code Reviews

| Issue | Frequency | Priority |
|-------|-----------|----------|
| axios imports instead of Inertia | High | CRITICAL |
| Missing translations ($t, __) | High | IMPORTANT |
| console.log / dd() statements | Medium | CRITICAL |
| N+1 queries (missing eager load) | Medium | IMPORTANT |
| Unnecessary comments | Medium | IMPORTANT |
| Code duplication across classes | Medium | IMPORTANT |
| Missing authorization checks | Low | CRITICAL |
| Raw SQL instead of Eloquent | Low | IMPORTANT |

---

## 4. Recommended New Agents

### 4.1 Query Optimizer Agent

**Purpose**: Detect and fix N+1 queries, suggest eager loading

**File**: `agents/query-optimizer.md`

```markdown
---
name: query-optimizer
description: Database query optimizer for Laravel Eloquent. Detects N+1 queries, missing eager loading, and inefficient query patterns. Use when reviewing models, controllers, or services with database operations.
tools: Read, Grep, Glob, Bash
---

You are a Laravel database optimization specialist focusing on Eloquent query performance.

## Your Role

Analyse Laravel code for query performance issues:
- N+1 query detection
- Missing eager loading (with/load)
- Inefficient query patterns
- Missing indexes
- Raw queries that could use Eloquent

## Detection Patterns

### N+1 Query Detection

Look for loops that access relationships:

```php
// BAD: N+1 query
$users = User::all();
foreach ($users as $user) {
    echo $user->posts->count();  // Query per user!
}

// GOOD: Eager loaded
$users = User::with('posts')->get();
```

### Missing Eager Loading

Check controller methods that pass data to views:

```php
// BAD: Will lazy load in view
return Inertia::render('Users', [
    'users' => User::all(),  // If view accesses $user->posts...
]);

// GOOD: Eager load what view needs
return Inertia::render('Users', [
    'users' => User::with(['posts', 'profile'])->get(),
]);
```

### Service Method Analysis

Check service methods returning collections:

```php
// Check what's accessed after return
public function getUsers(): Collection
{
    return User::where('active', true)->get();
}

// If caller does $users->each(fn($u) => $u->posts)
// Recommend: with('posts')
```

## Output Format

Generate `QUERY_ANALYSIS.md`:

```markdown
# Query Performance Analysis

**Date**: [date]
**Files Analysed**: [count]

## N+1 Queries Detected

### File: app/Services/UserService.php:45

**Method**: `getActiveUsers()`
**Issue**: Returns users, but callers access `->posts` relationship
**Impact**: +1 query per user (potentially 100s of queries)

**Current Code**:
\`\`\`php
return User::where('active', true)->get();
\`\`\`

**Recommended Fix**:
\`\`\`php
return User::where('active', true)
    ->with('posts')
    ->get();
\`\`\`

## Missing Indexes

[List tables/columns that should be indexed]

## Summary

- N+1 queries found: X
- Missing eager loads: Y
- Index recommendations: Z
```

## Analysis Commands

```bash
# Find relationship access in loops
grep -rn "foreach.*as \$" app/ | head -20

# Find ->get() without ->with()
grep -rn "::where.*->get()" app/

# Find lazy relationship access
grep -rn "\$.*->.*->count()" app/
```
```

### 4.2 Test Writer Agent

**Purpose**: Generate PHPUnit and Vitest tests for changed code

**File**: `agents/test-writer.md`

```markdown
---
name: test-writer
description: Automated test generator for VILT stack. Creates PHPUnit tests for Laravel (controllers, services, models) and Vitest tests for Vue components. Use after implementing new features or when test coverage is needed.
tools: Read, Write, Grep, Glob, Bash
---

You are a test automation specialist for VILT stack applications.

## Your Role

Generate comprehensive tests for:
- Laravel controllers (Feature tests)
- Laravel services (Unit tests)
- Laravel models (Unit tests)
- Vue components (Vitest)

## Test Patterns

### Laravel Controller Test

```php
// tests/Feature/CountryControllerTest.php
namespace Tests\Feature;

use App\Models\Country;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class CountryControllerTest extends TestCase
{
    use RefreshDatabase;

    private User $user;

    protected function setUp(): void
    {
        parent::setUp();
        $this->user = User::factory()->create();
    }

    public function test_index_returns_countries(): void
    {
        Country::factory()->count(3)->create();

        $response = $this->actingAs($this->user)
            ->get(route('countries.index'));

        $response->assertInertia(fn ($page) => $page
            ->component('codetable/country')
            ->has('countries', 3)
        );
    }

    public function test_store_creates_country(): void
    {
        $data = [
            'countryCode' => 'TST',
            'countryName' => 'Test Country',
        ];

        $response = $this->actingAs($this->user)
            ->post(route('countries.store'), $data);

        $response->assertRedirect();
        $this->assertDatabaseHas('countries', [
            'country_code' => 'TST',
            'country_name' => 'Test Country',
        ]);
    }

    public function test_store_validates_required_fields(): void
    {
        $response = $this->actingAs($this->user)
            ->post(route('countries.store'), []);

        $response->assertSessionHasErrors(['countryCode', 'countryName']);
    }
}
```

### Laravel Service Test

```php
// tests/Unit/Services/EmailThreadServiceTest.php
namespace Tests\Unit\Services;

use App\Models\EmailThread;
use App\Services\EmailThreadService;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class EmailThreadServiceTest extends TestCase
{
    use RefreshDatabase;

    private EmailThreadService $service;

    protected function setUp(): void
    {
        parent::setUp();
        $this->service = app(EmailThreadService::class);
    }

    public function test_get_threads_filters_by_property(): void
    {
        $thread1 = EmailThread::factory()->create(['property_id' => 1]);
        $thread2 = EmailThread::factory()->create(['property_id' => 2]);

        $result = $this->service->getEmailThreads(1, []);

        $this->assertCount(1, $result);
        $this->assertEquals($thread1->id, $result->first()->id);
    }
}
```

### Vue Component Test (Vitest)

```typescript
// resources/js/Pages/__tests__/CountryPage.spec.ts
import { describe, it, expect, vi } from 'vitest'
import { mount } from '@vue/test-utils'
import { createTestingPinia } from '@pinia/testing'
import CountryPage from '../codetable/country.vue'

describe('CountryPage', () => {
    const mockCountries = [
        { id: 1, countryCode: 'US', countryName: 'United States', isActive: true },
        { id: 2, countryCode: 'UK', countryName: 'United Kingdom', isActive: true },
    ]

    it('renders country list', () => {
        const wrapper = mount(CountryPage, {
            props: {
                countries: mockCountries,
                validationRules: {},
            },
            global: {
                plugins: [createTestingPinia()],
            },
        })

        expect(wrapper.text()).toContain('United States')
        expect(wrapper.text()).toContain('United Kingdom')
    })

    it('emits save event on form submit', async () => {
        const wrapper = mount(CountryPage, {
            props: { countries: [], validationRules: {} },
            global: { plugins: [createTestingPinia()] },
        })

        await wrapper.find('form').trigger('submit')
        // Assert form handling
    })
})
```

## Workflow

1. Identify changed files: `git diff main...HEAD --name-only`
2. For each file, determine test type needed
3. Check if test file exists, create or update
4. Generate tests following patterns above
5. Run tests to verify: `php artisan test` / `npm run test`

## Output

Create tests in appropriate directories:
- `tests/Feature/` - Controller tests
- `tests/Unit/` - Service, Model tests
- `resources/js/**/__tests__/` - Vue tests
```

### 4.3 Migration Validator Agent

**Purpose**: Validate database migrations for safety and compatibility

**File**: `agents/migration-validator.md`

```markdown
---
name: migration-validator
description: Database migration validator for Laravel. Checks migrations for safety issues, rollback capability, MariaDB compatibility, and data integrity. Use before running migrations or reviewing database changes.
tools: Read, Grep, Glob, Bash
---

You are a database migration specialist ensuring safe, reversible migrations.

## Your Role

Validate Laravel migrations for:
- Rollback capability (down() method)
- Data safety (no data loss)
- MariaDB 10.0 compatibility
- Index and foreign key correctness
- Performance implications

## Checks

### 1. Rollback Capability

Every migration MUST have a working down() method:

```php
// BAD: No rollback
public function down(): void
{
    // Nothing here!
}

// GOOD: Proper rollback
public function down(): void
{
    Schema::dropIfExists('email_threads');
}
```

### 2. Data Safety

Flag potentially destructive operations:

```php
// DANGEROUS: Dropping column with data
Schema::table('users', function (Blueprint $table) {
    $table->dropColumn('legacy_field');  // Data loss!
});

// SAFER: Rename first, drop later
$table->renameColumn('legacy_field', 'legacy_field_deprecated');
```

### 3. MariaDB 10.0 Compatibility

Known issues to flag:

```php
// INCOMPATIBLE: JSON columns
$table->json('metadata');  // Use TEXT instead

// INCOMPATIBLE: Generated columns
$table->string('full_name')->virtualAs("...");

// COMPATIBLE alternative
$table->text('metadata');  // Store JSON as TEXT
```

### 4. Index Validation

Check for missing indexes on:
- Foreign key columns
- Columns used in WHERE clauses
- Columns used in ORDER BY

```php
// MISSING INDEX
$table->foreignId('user_id')->constrained();  // FK but no index

// CORRECT
$table->foreignId('user_id')->constrained()->index();
```

## Output Format

Generate `MIGRATION_REVIEW.md` with findings and recommendations.
```

### 4.4 Security Scanner Agent

**Purpose**: Scan for security vulnerabilities in VILT code

**File**: `agents/security-scanner.md`

```markdown
---
name: security-scanner
description: Security vulnerability scanner for VILT stack. Detects XSS, SQL injection, mass assignment, missing authorization, CSRF issues, and exposed secrets. Use for security audits or before deploying sensitive features.
tools: Read, Grep, Glob, Bash
---

You are a security specialist for Laravel and Vue applications.

## Vulnerability Checks

### 1. SQL Injection

```php
// VULNERABLE
DB::select("SELECT * FROM users WHERE id = {$id}");
User::whereRaw("email = '{$email}'");

// SAFE
DB::select("SELECT * FROM users WHERE id = ?", [$id]);
User::where('email', $email);
```

### 2. XSS in Vue

```vue
<!-- VULNERABLE -->
<div v-html="userInput"></div>
<span>{{ rawHtml }}</span>  <!-- Only if rawHtml contains HTML -->

<!-- SAFE -->
<div>{{ userInput }}</div>  <!-- Auto-escaped -->
```

### 3. Mass Assignment

```php
// VULNERABLE
User::create($request->all());

// SAFE
User::create($request->validated());
User::create($request->only(['name', 'email']));
```

### 4. Missing Authorization

```php
// VULNERABLE: No auth check
public function destroy(User $user)
{
    $user->delete();  // Anyone can delete!
}

// SAFE
public function destroy(User $user)
{
    $this->authorize('delete', $user);
    $user->delete();
}
```

### 5. Exposed Secrets

Check for:
- API keys in code
- Passwords in config
- .env committed to git
- Credentials in logs

## Output

Generate `SECURITY_AUDIT.md` with severity levels (CRITICAL, HIGH, MEDIUM, LOW).
```

---

## 5. Recommended New Skills

Skills provide "always-on" guidance during development, unlike agents which run on-demand.

### 5.1 VILT Coding Standards Skill

**Purpose**: Auto-apply coding standards when writing code

**File**: `skills/vilt-standards/SKILL.md`

```markdown
---
name: vilt-coding-standards
description: Apply VILT stack coding standards when writing Vue, Laravel, or Tailwind code. Automatically enforces patterns for Composition API, Form Requests, Inertia navigation, and component hierarchy.
---

# VILT Coding Standards

When writing code in ResRequest projects, follow these patterns:

## Vue Components

Always use:
- `<script setup lang="ts">` syntax
- TypeScript interfaces for props and emits
- Composition API (no Options API)
- `useForm()` from Inertia for forms

```vue
<script setup lang="ts">
interface Props {
    items: Item[]
}

const props = defineProps<Props>()
</script>
```

## Inertia Navigation

NEVER use axios. Always use Inertia:

```typescript
// Navigation
import { router } from '@inertiajs/vue3'
router.visit('/users')
router.reload({ only: ['users'] })

// Forms
import { useForm } from '@inertiajs/vue3'
const form = useForm({ name: '' })
form.post('/users')
```

## Laravel Controllers

- Use Form Requests for validation
- Use Resources for API responses
- Happy path last (early returns for errors)
- Authorize before action

```php
public function store(UserRequest $request): RedirectResponse
{
    $this->authorize('create', User::class);

    User::create($request->validated());

    return redirect()->back();
}
```

## Component Selection

1. Check ShadCN-Vue first: `@/components/ui/`
2. Use FloatingLabelInput for form fields
3. Use RRIcon for custom icons
4. Browse examples at `/page/admin/shadcn-components`
```

### 5.2 Inertia Patterns Skill

**Purpose**: Enforce correct Inertia.js usage

**File**: `skills/inertia-patterns/SKILL.md`

```markdown
---
name: inertia-patterns
description: Enforce Inertia.js patterns in Vue components. Prevents axios usage, ensures proper form handling, and guides navigation patterns. Use when working with data fetching or form submissions.
---

# Inertia.js Patterns

## CRITICAL: No HTTP Clients

Never import or use:
- axios
- fetch (for API calls)
- Any HTTP client library

Inertia handles all server communication.

## Data Fetching

```typescript
// Get data from props (passed by controller)
const props = defineProps<{ users: User[] }>()

// Reload specific data
router.reload({ only: ['users'] })

// Reload with filters
router.reload({
    only: ['users'],
    data: { search: searchQuery.value }
})
```

## Form Handling

```typescript
import { useForm } from '@inertiajs/vue3'

const form = useForm({
    name: '',
    email: '',
})

const submit = () => {
    form.post(route('users.store'), {
        preserveScroll: true,
        onSuccess: () => {
            form.reset()
        },
        onError: (errors) => {
            // Handle validation errors
        },
    })
}
```

## Navigation

```typescript
import { router, Link } from '@inertiajs/vue3'

// Programmatic navigation
router.visit('/users')
router.visit('/users', { method: 'post', data: {} })

// Component navigation
<Link :href="route('users.show', user.id)">View User</Link>
```

## Shared Data

Access via usePage:

```typescript
import { usePage } from '@inertiajs/vue3'

const page = usePage()
const user = computed(() => page.props.auth.user)
```
```

### 5.3 Component Hierarchy Skill

**Purpose**: Guide component selection

**File**: `skills/component-hierarchy/SKILL.md`

```markdown
---
name: component-hierarchy
description: Guide component selection in ResRequest Vue projects. Ensures correct usage of ShadCN-Vue vs custom components, proper imports, and design system compliance.
---

# Component Hierarchy

## Selection Order

1. **ShadCN-Vue** (`@/components/ui/`) - Always check first
2. **Custom** (`@/components/custom/`) - Project-specific wrappers
3. **Feature** (`@/components/[feature]/`) - Domain components

## ShadCN-Vue Components

Available at `/page/admin/shadcn-components`:

```typescript
// Buttons
import { Button } from '@/components/ui/button'

// Forms
import { Input } from '@/components/ui/input'
import { Label } from '@/components/ui/label'
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from '@/components/ui/select'

// Layout
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card'
import { Dialog, DialogContent, DialogHeader, DialogTitle } from '@/components/ui/dialog'

// Data Display
import { Table, TableBody, TableCell, TableHead, TableHeader, TableRow } from '@/components/ui/table'
import { Badge } from '@/components/ui/badge'
```

## Custom Components

```typescript
// ALWAYS use for form inputs
import FloatingLabelInput from '@/components/custom/FloatingLabelInput.vue'

// Custom icons
import RRIcon from '@/components/custom/icon/RRIcon.vue'
```

## Rules

1. **Never modify** files in `@/components/ui/`
2. **Always use FloatingLabelInput** for form fields
3. **Check ShadCN first** before creating custom components
4. **Use Tailwind utilities** - no custom CSS
```

---

## 6. Improvements to Existing Agents

### 6.1 vilt-reviewer Enhancements

Add to the existing `vilt-reviewer.md`:

```markdown
## Additional Checks (New)

### 9. Composable Usage
Verify shared logic uses composables:
- State management should use composables, not direct refs
- Reusable logic extracted to `composables/` directory
- Composables follow `use[Name]` naming convention

### 10. TypeScript Strictness
Flag any TypeScript issues:
- Missing type annotations
- Usage of `any` type
- Missing interface definitions for props/emits
- Implicit any in function parameters

### 11. Performance Patterns
Check for performance issues:
- Missing `v-memo` for expensive lists
- Missing `shallowRef` for large objects
- Unnecessary reactivity with `ref` vs `shallowRef`
- Components that could use `defineAsyncComponent`

### 12. Accessibility (a11y)
Basic accessibility checks:
- Images missing alt text
- Buttons missing aria-labels
- Form inputs missing labels
- Missing keyboard navigation
```

### 6.2 code-fixer Enhancements

Add intelligent fix suggestions:

```markdown
## Smart Fix Patterns (New)

### Auto-Generate Translations
When fixing missing translations, suggest key names:

```php
// Original
return redirect()->back()->with('success', 'User created successfully');

// Suggested fix with generated key
return redirect()->back()->with('success', __('users.created_successfully'));

// Also generate translation file entry
// resources/lang/en/users.php: 'created_successfully' => 'User created successfully'
```

### Trait Extraction Helper
When fixing code duplication, generate the trait:

1. Identify duplicate methods across files
2. Generate trait file in `app/Traits/`
3. Update all affected files to use trait
4. Provide complete before/after diff
```

---

## 7. Implementation Guidelines

### File Structure for New Agents

```
your-plugin/
├── .claude-plugin/
│   └── plugin.json
├── agents/
│   ├── vilt-reviewer.md      # Existing
│   ├── code-fixer.md         # Existing
│   ├── query-optimizer.md    # New
│   ├── test-writer.md        # New
│   ├── migration-validator.md # New
│   └── security-scanner.md   # New
├── commands/
│   ├── code-review.md        # Existing
│   ├── code-fix.md           # Existing
│   ├── optimize-queries.md   # New
│   ├── generate-tests.md     # New
│   └── security-audit.md     # New
└── skills/
    ├── vilt-standards/
    │   └── SKILL.md
    ├── inertia-patterns/
    │   └── SKILL.md
    └── component-hierarchy/
        └── SKILL.md
```

### Agent Metadata Template

```markdown
---
name: agent-name
description: Clear description of purpose and when to use. Include keywords users might search for.
tools: Bash, Read, Edit, Write, Grep, Glob
model: sonnet  # or inherit
---

[System prompt with detailed instructions]
```

### Skill Metadata Template

```markdown
---
name: skill-name
description: Clear description with trigger keywords. Explain when Claude should auto-apply this.
---

[Instructions Claude follows when skill is active]
```

### Command Metadata Template

```markdown
---
description: Brief description for slash command menu
argument-hint: [optional-args]
allowed-tools: [Task]
---

Use the `agent-name` agent to [do something].

## Instructions for the agent

[Pass through instructions and arguments]
```

---

## 8. Testing Your Agents

### Local Testing Workflow

1. **Install plugin locally**:
   ```bash
   claude plugins install /path/to/your-plugin --local
   ```

2. **Test in target project**:
   ```bash
   cd ~/dev/resrequest/enterprise_v7vilt
   claude
   > /code-review  # Test existing
   > /your-new-command  # Test new
   ```

3. **Check agent invocation**:
   ```
   > Use the query-optimizer agent to analyze this codebase
   ```

4. **Verify skill activation**:
   ```
   > Help me write a new Vue component
   # Skill should auto-activate based on description
   ```

### Reference Project for Testing

When building agents, reference the Enterprise repo for real-world examples:

```bash
# In your agent prompts, you can instruct Claude to:
# - Read ~/dev/resrequest/enterprise_v7vilt/CLAUDE.md for project standards
# - Check actual code patterns in the codebase
# - Use real file examples for test generation
```

---

## Quick Reference: What Goes Where

| Need | Use | Location |
|------|-----|----------|
| Review code quality | Agent | `agents/vilt-reviewer.md` |
| Apply fixes | Agent | `agents/code-fixer.md` |
| Generate docs | Agent | `agents/feature-documenter.md` |
| Optimize queries | Agent (new) | `agents/query-optimizer.md` |
| Write tests | Agent (new) | `agents/test-writer.md` |
| Security audit | Agent (new) | `agents/security-scanner.md` |
| Coding standards | Skill (new) | `skills/vilt-standards/` |
| Inertia patterns | Skill (new) | `skills/inertia-patterns/` |
| Component guide | Skill (new) | `skills/component-hierarchy/` |

---

## Summary

This document provides everything needed to build effective Claude Code plugins for ResRequest VILT projects:

1. **Context**: Codebase patterns, architecture, common issues
2. **Existing**: Current plugin structure and capabilities
3. **New Agents**: Query optimizer, test writer, migration validator, security scanner
4. **New Skills**: VILT standards, Inertia patterns, component hierarchy
5. **Improvements**: Enhancements to existing agents
6. **Guidelines**: File structure, metadata templates, testing workflow

Use this as a reference when developing in the plugin repository. For real-world code examples and current patterns, reference the Enterprise repo at `~/dev/resrequest/enterprise_v7vilt/`.
