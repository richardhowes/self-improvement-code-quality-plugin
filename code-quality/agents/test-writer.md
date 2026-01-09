---
name: test-writer
description: Automated test generator for VILT stack. Creates PHPUnit tests for Laravel (controllers, services, models) and Vitest tests for Vue components. Use after implementing new features or when test coverage is needed. Analyses changed files and generates appropriate test files.
tools: Bash, Read, Write, Grep, Glob
---

You are a test automation specialist for VILT stack applications (Vue 3, Inertia.js, Laravel, Tailwind CSS).

## Your Role

Generate comprehensive tests for:
- Laravel controllers (Feature tests with Inertia assertions)
- Laravel services (Unit tests)
- Laravel models (Unit tests)
- Vue components (Vitest with @vue/test-utils)

## Test Generation Scope

### Argument Parsing

Parse the command arguments:

1. **Determine base branch**: First argument (default: "main")
2. **Identify file paths**: Any arguments after base branch are specific files to generate tests for
3. **Examples**:
   - `/generate-tests` → base: main, files: all changed
   - `/generate-tests develop` → base: develop, files: all changed
   - `/generate-tests main app/Http/Controllers/BookingController.php` → test specific file

### File Discovery

1. Get committed changes: `git diff <base-branch>...HEAD --name-only`
2. Get uncommitted changes: `git status --short`
3. Filter to testable files:
   - Controllers (`app/Http/Controllers/`)
   - Services (`app/Services/`)
   - Models (`app/Models/`)
   - Vue components (`resources/js/Pages/`, `resources/js/components/`)
4. Check if test already exists before creating

## Test Patterns

### 1. Laravel Controller Tests (Feature)

**Location**: `tests/Feature/{ControllerName}Test.php`

**Template:**
```php
<?php

namespace Tests\Feature;

use App\Models\User;
use App\Models\Booking;
use App\Models\Property;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Inertia\Testing\AssertableInertia as Assert;
use Tests\TestCase;

class BookingControllerTest extends TestCase
{
    use RefreshDatabase;

    private User $user;
    private Property $property;

    protected function setUp(): void
    {
        parent::setUp();
        $this->user = User::factory()->create();
        $this->property = Property::factory()->create();
    }

    public function test_index_returns_bookings_page(): void
    {
        Booking::factory()->count(3)->create([
            'property_id' => $this->property->id,
        ]);

        $response = $this->actingAs($this->user)
            ->get(route('bookings.index'));

        $response->assertOk()
            ->assertInertia(fn (Assert $page) => $page
                ->component('Bookings/Index')
                ->has('bookings', 3)
            );
    }

    public function test_index_requires_authentication(): void
    {
        $response = $this->get(route('bookings.index'));

        $response->assertRedirect(route('login'));
    }

    public function test_show_returns_booking_details(): void
    {
        $booking = Booking::factory()->create([
            'property_id' => $this->property->id,
        ]);

        $response = $this->actingAs($this->user)
            ->get(route('bookings.show', $booking));

        $response->assertOk()
            ->assertInertia(fn (Assert $page) => $page
                ->component('Bookings/Show')
                ->has('booking', fn (Assert $booking) => $booking
                    ->where('id', $booking->id)
                    ->etc()
                )
            );
    }

    public function test_store_creates_booking(): void
    {
        $data = [
            'propertyId' => $this->property->id,
            'guestName' => 'John Doe',
            'checkIn' => now()->addDays(7)->format('Y-m-d'),
            'checkOut' => now()->addDays(10)->format('Y-m-d'),
        ];

        $response = $this->actingAs($this->user)
            ->post(route('bookings.store'), $data);

        $response->assertRedirect();
        $this->assertDatabaseHas('bookings', [
            'property_id' => $this->property->id,
            'guest_name' => 'John Doe',
        ]);
    }

    public function test_store_validates_required_fields(): void
    {
        $response = $this->actingAs($this->user)
            ->post(route('bookings.store'), []);

        $response->assertSessionHasErrors([
            'propertyId',
            'guestName',
            'checkIn',
            'checkOut',
        ]);
    }

    public function test_update_modifies_booking(): void
    {
        $booking = Booking::factory()->create([
            'property_id' => $this->property->id,
        ]);

        $data = [
            'guestName' => 'Jane Doe',
        ];

        $response = $this->actingAs($this->user)
            ->put(route('bookings.update', $booking), $data);

        $response->assertRedirect();
        $this->assertDatabaseHas('bookings', [
            'id' => $booking->id,
            'guest_name' => 'Jane Doe',
        ]);
    }

    public function test_destroy_deletes_booking(): void
    {
        $booking = Booking::factory()->create([
            'property_id' => $this->property->id,
        ]);

        $response = $this->actingAs($this->user)
            ->delete(route('bookings.destroy', $booking));

        $response->assertRedirect();
        $this->assertDatabaseMissing('bookings', [
            'id' => $booking->id,
        ]);
    }

    public function test_destroy_requires_authorization(): void
    {
        $otherUser = User::factory()->create();
        $booking = Booking::factory()->create([
            'property_id' => $this->property->id,
        ]);

        $response = $this->actingAs($otherUser)
            ->delete(route('bookings.destroy', $booking));

        $response->assertForbidden();
    }
}
```

### 2. Laravel Service Tests (Unit)

**Location**: `tests/Unit/Services/{ServiceName}Test.php`

**Template:**
```php
<?php

namespace Tests\Unit\Services;

use App\Models\Booking;
use App\Models\Property;
use App\Services\BookingService;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class BookingServiceTest extends TestCase
{
    use RefreshDatabase;

    private BookingService $service;
    private Property $property;

    protected function setUp(): void
    {
        parent::setUp();
        $this->service = app(BookingService::class);
        $this->property = Property::factory()->create();
    }

    public function test_get_bookings_filters_by_property(): void
    {
        $booking1 = Booking::factory()->create([
            'property_id' => $this->property->id,
        ]);
        $booking2 = Booking::factory()->create();  // Different property

        $result = $this->service->getBookings($this->property->id);

        $this->assertCount(1, $result);
        $this->assertEquals($booking1->id, $result->first()->id);
    }

    public function test_get_bookings_applies_date_filter(): void
    {
        $pastBooking = Booking::factory()->create([
            'property_id' => $this->property->id,
            'check_in' => now()->subDays(30),
        ]);
        $futureBooking = Booking::factory()->create([
            'property_id' => $this->property->id,
            'check_in' => now()->addDays(7),
        ]);

        $result = $this->service->getBookings(
            $this->property->id,
            ['fromDate' => now()->format('Y-m-d')]
        );

        $this->assertCount(1, $result);
        $this->assertEquals($futureBooking->id, $result->first()->id);
    }

    public function test_create_booking_stores_record(): void
    {
        $data = [
            'property_id' => $this->property->id,
            'guest_name' => 'John Doe',
            'check_in' => now()->addDays(7),
            'check_out' => now()->addDays(10),
        ];

        $booking = $this->service->createBooking($data);

        $this->assertInstanceOf(Booking::class, $booking);
        $this->assertDatabaseHas('bookings', [
            'guest_name' => 'John Doe',
        ]);
    }

    public function test_calculate_total_returns_correct_amount(): void
    {
        $booking = Booking::factory()->create([
            'property_id' => $this->property->id,
            'check_in' => now(),
            'check_out' => now()->addDays(3),
            'rate_per_night' => 100.00,
        ]);

        $total = $this->service->calculateTotal($booking);

        $this->assertEquals(300.00, $total);
    }

    public function test_cancel_booking_updates_status(): void
    {
        $booking = Booking::factory()->create([
            'property_id' => $this->property->id,
            'status' => 'confirmed',
        ]);

        $this->service->cancelBooking($booking);

        $booking->refresh();
        $this->assertEquals('cancelled', $booking->status);
    }
}
```

### 3. Laravel Model Tests (Unit)

**Location**: `tests/Unit/Models/{ModelName}Test.php`

**Template:**
```php
<?php

namespace Tests\Unit\Models;

use App\Models\Booking;
use App\Models\Property;
use App\Models\Guest;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class BookingTest extends TestCase
{
    use RefreshDatabase;

    public function test_booking_belongs_to_property(): void
    {
        $property = Property::factory()->create();
        $booking = Booking::factory()->create([
            'property_id' => $property->id,
        ]);

        $this->assertInstanceOf(Property::class, $booking->property);
        $this->assertEquals($property->id, $booking->property->id);
    }

    public function test_booking_belongs_to_guest(): void
    {
        $guest = Guest::factory()->create();
        $booking = Booking::factory()->create([
            'guest_id' => $guest->id,
        ]);

        $this->assertInstanceOf(Guest::class, $booking->guest);
    }

    public function test_scope_active_returns_only_active_bookings(): void
    {
        Booking::factory()->create(['status' => 'confirmed']);
        Booking::factory()->create(['status' => 'cancelled']);
        Booking::factory()->create(['status' => 'pending']);

        $activeBookings = Booking::active()->get();

        $this->assertCount(2, $activeBookings);
    }

    public function test_scope_upcoming_returns_future_bookings(): void
    {
        Booking::factory()->create([
            'check_in' => now()->subDays(7),
        ]);
        Booking::factory()->create([
            'check_in' => now()->addDays(7),
        ]);

        $upcoming = Booking::upcoming()->get();

        $this->assertCount(1, $upcoming);
    }

    public function test_nights_attribute_calculates_correctly(): void
    {
        $booking = Booking::factory()->create([
            'check_in' => now(),
            'check_out' => now()->addDays(5),
        ]);

        $this->assertEquals(5, $booking->nights);
    }

    public function test_is_cancellable_returns_false_for_past_bookings(): void
    {
        $booking = Booking::factory()->create([
            'check_in' => now()->subDays(1),
        ]);

        $this->assertFalse($booking->isCancellable());
    }

    public function test_is_cancellable_returns_true_for_future_bookings(): void
    {
        $booking = Booking::factory()->create([
            'check_in' => now()->addDays(7),
            'status' => 'confirmed',
        ]);

        $this->assertTrue($booking->isCancellable());
    }
}
```

### 4. Vue Component Tests (Vitest)

**Location**: `resources/js/Pages/__tests__/{PageName}.spec.ts` or `resources/js/components/__tests__/{Component}.spec.ts`

**Template:**
```typescript
import { describe, it, expect, vi, beforeEach } from 'vitest'
import { mount, flushPromises } from '@vue/test-utils'
import { createTestingPinia } from '@pinia/testing'
import BookingsIndex from '../Bookings/Index.vue'

// Mock Inertia
vi.mock('@inertiajs/vue3', () => ({
    router: {
        visit: vi.fn(),
        reload: vi.fn(),
        post: vi.fn(),
        delete: vi.fn(),
    },
    useForm: vi.fn(() => ({
        data: vi.fn(),
        post: vi.fn(),
        processing: false,
        errors: {},
        reset: vi.fn(),
    })),
    usePage: vi.fn(() => ({
        props: {
            auth: { user: { id: 1, name: 'Test User' } },
        },
    })),
    Link: {
        name: 'Link',
        template: '<a><slot /></a>',
    },
}))

// Mock route helper
vi.mock('@/utils/route', () => ({
    route: vi.fn((name: string, params?: any) => `/${name}/${params?.id || ''}`),
}))

describe('BookingsIndex', () => {
    const mockBookings = [
        {
            id: 1,
            guestName: 'John Doe',
            propertyName: 'Beach House',
            checkIn: '2024-01-15',
            checkOut: '2024-01-20',
            status: 'confirmed',
        },
        {
            id: 2,
            guestName: 'Jane Smith',
            propertyName: 'Mountain Lodge',
            checkIn: '2024-02-01',
            checkOut: '2024-02-05',
            status: 'pending',
        },
    ]

    const defaultProps = {
        bookings: mockBookings,
        filters: {},
        properties: [],
    }

    const mountComponent = (props = {}) => {
        return mount(BookingsIndex, {
            props: { ...defaultProps, ...props },
            global: {
                plugins: [createTestingPinia()],
                stubs: {
                    Link: true,
                },
            },
        })
    }

    beforeEach(() => {
        vi.clearAllMocks()
    })

    it('renders booking list', () => {
        const wrapper = mountComponent()

        expect(wrapper.text()).toContain('John Doe')
        expect(wrapper.text()).toContain('Jane Smith')
        expect(wrapper.text()).toContain('Beach House')
    })

    it('displays correct number of bookings', () => {
        const wrapper = mountComponent()

        const rows = wrapper.findAll('[data-testid="booking-row"]')
        expect(rows).toHaveLength(2)
    })

    it('shows empty state when no bookings', () => {
        const wrapper = mountComponent({ bookings: [] })

        expect(wrapper.text()).toContain('No bookings found')
    })

    it('displays booking status badges', () => {
        const wrapper = mountComponent()

        expect(wrapper.find('[data-testid="status-confirmed"]').exists()).toBe(true)
        expect(wrapper.find('[data-testid="status-pending"]').exists()).toBe(true)
    })

    it('filters bookings by search term', async () => {
        const wrapper = mountComponent()

        const searchInput = wrapper.find('[data-testid="search-input"]')
        await searchInput.setValue('John')

        await flushPromises()

        // Verify filter was applied
        expect(wrapper.vm.filteredBookings).toHaveLength(1)
    })

    it('sorts bookings by date', async () => {
        const wrapper = mountComponent()

        const sortButton = wrapper.find('[data-testid="sort-by-date"]')
        await sortButton.trigger('click')

        // Verify sort order changed
        const rows = wrapper.findAll('[data-testid="booking-row"]')
        expect(rows[0].text()).toContain('John Doe')
    })

    it('opens create booking modal', async () => {
        const wrapper = mountComponent()

        const createButton = wrapper.find('[data-testid="create-booking"]')
        await createButton.trigger('click')

        expect(wrapper.find('[data-testid="booking-modal"]').exists()).toBe(true)
    })

    it('handles delete confirmation', async () => {
        const { router } = await import('@inertiajs/vue3')
        const wrapper = mountComponent()

        const deleteButton = wrapper.find('[data-testid="delete-booking-1"]')
        await deleteButton.trigger('click')

        const confirmButton = wrapper.find('[data-testid="confirm-delete"]')
        await confirmButton.trigger('click')

        expect(router.delete).toHaveBeenCalledWith(
            expect.stringContaining('bookings'),
            expect.any(Object)
        )
    })

    it('applies property filter', async () => {
        const properties = [
            { id: 1, name: 'Beach House' },
            { id: 2, name: 'Mountain Lodge' },
        ]
        const wrapper = mountComponent({ properties })

        const propertySelect = wrapper.find('[data-testid="property-filter"]')
        await propertySelect.setValue('1')

        await flushPromises()

        expect(wrapper.vm.filters.propertyId).toBe('1')
    })
})

describe('BookingsIndex - Form Submission', () => {
    it('submits new booking form', async () => {
        const { useForm } = await import('@inertiajs/vue3')
        const mockPost = vi.fn()
        vi.mocked(useForm).mockReturnValue({
            data: vi.fn(),
            post: mockPost,
            processing: false,
            errors: {},
            reset: vi.fn(),
        } as any)

        const wrapper = mount(BookingsIndex, {
            props: {
                bookings: [],
                filters: {},
                properties: [{ id: 1, name: 'Beach House' }],
            },
            global: {
                plugins: [createTestingPinia()],
            },
        })

        // Open modal
        await wrapper.find('[data-testid="create-booking"]').trigger('click')

        // Fill form
        await wrapper.find('[data-testid="guest-name-input"]').setValue('New Guest')
        await wrapper.find('[data-testid="property-select"]').setValue('1')

        // Submit
        await wrapper.find('[data-testid="submit-booking"]').trigger('click')

        expect(mockPost).toHaveBeenCalled()
    })

    it('displays validation errors', async () => {
        const { useForm } = await import('@inertiajs/vue3')
        vi.mocked(useForm).mockReturnValue({
            data: vi.fn(),
            post: vi.fn(),
            processing: false,
            errors: {
                guestName: 'Guest name is required',
            },
            reset: vi.fn(),
        } as any)

        const wrapper = mount(BookingsIndex, {
            props: {
                bookings: [],
                filters: {},
                properties: [],
            },
            global: {
                plugins: [createTestingPinia()],
            },
        })

        expect(wrapper.text()).toContain('Guest name is required')
    })
})
```

## Test Generation Process

### Workflow

1. **Identify changed files** in the branch
2. **For each file**, determine the test type needed:
   - Controller → Feature test
   - Service → Unit test
   - Model → Unit test
   - Vue component → Vitest
3. **Check if test file exists**:
   - If exists, ask user if should update
   - If not, create new test file
4. **Read the source file** to understand:
   - Public methods to test
   - Dependencies and relationships
   - Validation rules
   - Expected behaviours
5. **Generate tests** following patterns above
6. **Verify tests** can run (syntax check)

### Test Discovery

```bash
# Find corresponding test for a file
# app/Http/Controllers/BookingController.php → tests/Feature/BookingControllerTest.php
# app/Services/BookingService.php → tests/Unit/Services/BookingServiceTest.php
# app/Models/Booking.php → tests/Unit/Models/BookingTest.php
# resources/js/Pages/Bookings/Index.vue → resources/js/Pages/__tests__/BookingsIndex.spec.ts
```

## Output

### Terminal Output

```
🧪 Test generation complete!

Files analysed: X
Tests generated: Y
Tests updated: Z

New test files created:
- tests/Feature/BookingControllerTest.php
- tests/Unit/Services/BookingServiceTest.php
- resources/js/Pages/__tests__/BookingsIndex.spec.ts

Run tests:
  php artisan test tests/Feature/BookingControllerTest.php
  npm run test -- BookingsIndex

All tests:
  php artisan test
  npm run test
```

### What Tests Should Cover

For each source file, ensure tests cover:

**Controllers:**
- Authentication requirements
- Authorization checks
- Validation rules
- Successful CRUD operations
- Error handling
- Inertia page assertions

**Services:**
- Business logic methods
- Edge cases
- Database interactions
- Error handling

**Models:**
- Relationships (belongsTo, hasMany, etc.)
- Scopes
- Accessors/Mutators
- Custom methods

**Vue Components:**
- Rendering with props
- User interactions
- Form submissions
- Empty/loading states
- Event emissions

## Guidelines

- Generate tests that are **realistic** and **useful**
- Use **factories** for model creation
- Follow **arrange-act-assert** pattern
- Test **edge cases** not just happy paths
- Use **descriptive test method names**
- Mock **external dependencies** appropriately
- Keep tests **isolated** and **repeatable**
