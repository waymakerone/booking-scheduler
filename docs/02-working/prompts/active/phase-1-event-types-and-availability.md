---
sync:
  type: doc
  layer: Booking & Scheduling
build:
  status: todo
  phase: 1
  priority: P0
  depends_on: []
  started_at: null
  completed_at: null
---

# Phase 1: Event Types & Availability

**Goal:** App scaffold with auth, data schema (4 tables), event type CRUD with all fields, weekly availability editor with drag-to-select time blocks, date overrides for holidays/blocks, and timezone support.

**PRD Reference:** `docs/01-planning/product-requirements/booking-scheduler-prd.md` — Phase 1

---

## What to Build

### 1. Project Setup

Create a React + Vite + TypeScript + Tailwind app.

**Files:**
- `src/main.tsx` — Clerk provider wrapper
- `src/App.tsx` — Router with routes: `/`, `/event-types`, `/event-types/:id`, `/availability`, `/bookings`, `/book/:slug`, `/dashboard`
- `src/lib/api.ts` — Authenticated fetch helper for Commander Tables
- `src/lib/types.ts` — TypeScript interfaces for EventType, Availability, Booking, DateOverride
- `src/lib/constants.ts` — Duration options, location types, day names, colour palette
- `src/index.css` — Tailwind base + design tokens

**Auth pattern:**
```typescript
import { useAuth } from '@clerk/clerk-react'

const { getToken } = useAuth()
const token = await getToken()

const res = await fetch(`${SUPABASE_URL}/functions/v1/commander-table-operations`, {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${token}`,
  },
  body: JSON.stringify({ action: 'query', data: { table: 'bs_event_types', filters: {} } }),
})
```

**TypeScript interfaces:**
```typescript
interface EventType {
  id: string;
  organization_id: string;
  title: string;
  slug: string;
  description: string | null;
  duration_minutes: number;
  color: string | null;
  location_type: 'in_person' | 'phone' | 'video' | 'custom';
  location_details: string | null;
  host_id: string;
  is_active: boolean;
  booking_window_days: number;
  min_notice_hours: number;
  buffer_before_minutes: number;
  buffer_after_minutes: number;
  max_bookings_per_day: number | null;
  questions: Question[] | null;
  confirmation_message: string | null;
  requires_approval: boolean;
  created_at: string;
  updated_at: string;
}

interface Question {
  id: string;
  label: string;
  type: 'text' | 'textarea' | 'select' | 'checkbox';
  required: boolean;
  options?: string[];  // For select type
}

interface Availability {
  id: string;
  organization_id: string;
  host_id: string;
  day_of_week: number;  // 0=Sunday, 1=Monday, ..., 6=Saturday
  start_time: string;   // "09:00"
  end_time: string;     // "17:00"
  timezone: string;     // "America/New_York"
  is_active: boolean;
  created_at: string;
}

interface DateOverride {
  id: string;
  organization_id: string;
  host_id: string;
  date: string;         // "2026-03-15"
  is_unavailable: boolean;
  start_time: string | null;
  end_time: string | null;
  reason: string | null;
  created_at: string;
}

interface Booking {
  id: string;
  organization_id: string;
  event_type_id: string;
  host_id: string;
  guest_name: string;
  guest_email: string;
  guest_phone: string | null;
  guest_timezone: string;
  start_time: string;   // ISO timestamptz
  end_time: string;     // ISO timestamptz
  status: 'confirmed' | 'pending' | 'cancelled' | 'rescheduled' | 'completed' | 'no_show';
  location: string | null;
  calendar_event_id: string | null;
  contact_id: string | null;
  answers: Record<string, string> | null;
  cancellation_reason: string | null;
  cancelled_by: 'guest' | 'host' | null;
  rescheduled_from_id: string | null;
  notes: string | null;
  reminder_sent: boolean;
  created_at: string;
  updated_at: string;
}
```

### 2. Database Schema

Create these tables in Commander Tables. Use the `commander-table-ddl` edge function or run migrations directly.

**bs_event_types** — Seed with defaults:

| title | duration_minutes | location_type | color |
|-------|-----------------|---------------|-------|
| 15 Minute Chat | 15 | video | #06B6D4 |
| 30 Minute Meeting | 30 | video | #4F46E5 |
| 60 Minute Consultation | 60 | video | #7C3AED |
| Discovery Call | 30 | phone | #059669 |
| Demo | 45 | video | #D97706 |

**bs_availability** — Seed with default working hours (Mon-Fri 9am-5pm in host's timezone).

**bs_bookings** — See PRD for full schema. Created in Phase 1 but populated in Phase 2.

**bs_date_overrides** — See PRD. Empty initially, populated via the availability editor.

### 3. API Layer

Create a service module for each entity:

```
src/services/
├── eventTypes.ts    — list, get, create, update, delete, toggleActive
├── availability.ts  — list, get, create, update, delete, bulkUpdate
├── bookings.ts      — list, get, create, update, cancel
├── dateOverrides.ts — list, get, create, update, delete
└── slots.ts         — calculateAvailableSlots (Phase 2, stub here)
```

All table operations go through `commander-table-operations` edge function with the appropriate table name and action.

**Service pattern:**
```typescript
// src/services/eventTypes.ts
import { api } from '../lib/api'
import type { EventType } from '../lib/types'

export async function listEventTypes(token: string): Promise<EventType[]> {
  return api(token, 'commander-table-operations', {
    action: 'query',
    data: { table: 'bs_event_types', order: { column: 'created_at', ascending: false } },
  })
}

export async function createEventType(token: string, data: Partial<EventType>): Promise<EventType> {
  return api(token, 'commander-table-operations', {
    action: 'insert',
    data: { table: 'bs_event_types', record: data },
  })
}

export async function updateEventType(token: string, id: string, data: Partial<EventType>): Promise<EventType> {
  return api(token, 'commander-table-operations', {
    action: 'update',
    data: { table: 'bs_event_types', id, record: data },
  })
}

export async function deleteEventType(token: string, id: string): Promise<void> {
  return api(token, 'commander-table-operations', {
    action: 'delete',
    data: { table: 'bs_event_types', id },
  })
}
```

### 4. Event Types Page (/event-types)

The main admin page for managing bookable meeting types.

**Card grid layout:**
- Each card shows:
  - Colour dot (from event type `color`)
  - Title (e.g., "30 Minute Meeting")
  - Duration badge (e.g., "30 min")
  - Location icon (video camera, phone, map pin, or custom)
  - Public URL preview: `/book/{slug}` — clickable to copy
  - Active/inactive toggle switch
  - Edit button
  - Delete button (with confirmation)

**"New Event Type" button** → opens creation modal/form

**Empty state:** "No event types yet. Create your first event type to start accepting bookings." with Create button.

### 5. Event Type Editor (Modal)

Full form for creating or editing an event type.

**Fields:**
- Title (text input, required — e.g., "30 Minute Meeting")
- Slug (text input, auto-generated from title, editable — e.g., "30-minute-meeting")
- Description (textarea, optional — shown on public booking page)
- Duration (dropdown: 15, 30, 45, 60, 90, 120 minutes)
- Colour (colour picker — for calendar display)
- Location type (radio: Video, Phone, In-Person, Custom)
- Location details (text input, conditional — video link, phone number, address, or custom text)
- Host (dropdown of org members — defaults to current user)
- Booking window (number input — days ahead, default 60)
- Minimum notice (number input — hours, default 24)
- Buffer before (number input — minutes, default 0)
- Buffer after (number input — minutes, default 15)
- Max bookings per day (number input, optional — leave blank for unlimited)
- Custom questions (dynamic list builder):
  - "Add Question" button
  - Each question: label (text), type (dropdown: short text, long text, dropdown, checkbox), required toggle
  - For dropdown type: comma-separated options field
  - Drag to reorder
  - Delete button on each
- Confirmation message (textarea, optional — custom message after booking)
- Requires approval (toggle — default off)

**Slug auto-generation:**
```typescript
function generateSlug(title: string): string {
  return title
    .toLowerCase()
    .replace(/[^a-z0-9]+/g, '-')
    .replace(/^-|-$/g, '')
}
```

**On save:**
1. Validate required fields
2. Check slug uniqueness within organization
3. Create/update via Commander Tables API
4. Close modal, refresh event type list

### 6. Weekly Availability Editor (/availability)

A visual grid for setting weekly recurring availability.

**Layout:**
- Timezone selector at top (dropdown of IANA timezones, default to browser timezone)
- Weekly grid: 7 rows (Monday through Sunday), time columns (6am to 10pm in 30-min increments)
- Each cell is a 30-min block that can be toggled on/off
- Click to toggle a single block
- Click and drag to select/deselect a range of blocks
- Active blocks highlighted in indigo (`#4F46E5`) with white text
- Inactive blocks in light grey

**Availability display:**
- Show consolidated time ranges per day: "Monday: 9:00 AM - 12:00 PM, 1:00 PM - 5:00 PM"
- "Copy to all weekdays" button — applies Monday's schedule to Tue-Fri
- "Clear day" button on each row

**Data save pattern:**
- On change, debounce 500ms
- Convert grid state to availability records (one record per contiguous block per day)
- Bulk update: delete existing availability for host, insert new records
- Show save indicator: "Saving..." → "Saved"

**Default availability seed:**
- Monday-Friday: 09:00-17:00 in browser timezone
- Saturday-Sunday: no availability

### 7. Date Overrides Panel

A panel on the availability page for managing specific date exceptions.

**Calendar picker:**
- Monthly calendar view
- Click a date to open the override form
- Dates with existing overrides shown with a red dot (unavailable) or blue dot (custom hours)
- Past dates greyed out

**Override form (modal):**
- Date (pre-filled from calendar click)
- Override type (radio): "Unavailable all day" or "Custom hours"
- If custom hours: start time + end time pickers
- Reason (text input, optional — e.g., "Holiday", "Conference", "Personal day")
- Save / Delete buttons

**Override list:**
- Below the calendar: list of upcoming date overrides
- Each shows: date, type (unavailable/custom), reason
- Edit and delete buttons

### 8. Design Tokens

Use a clean, professional design:
- Font: `Geist` (load from CDN)
- Primary: `#4F46E5` (indigo) — primary buttons, active states, available time blocks
- Background: `#FFFFFF` (white) — page background
- Surface: `#F9FAFB` (off-white) — card backgrounds, table rows
- Text: `#111827` (near-black)
- Text Muted: `#6B7280` (grey)
- Success/Confirmed: `#059669` (green) — confirmed bookings
- Warning/Pending: `#D97706` (amber) — pending bookings
- Danger/Cancelled: `#DC2626` (red) — cancelled bookings, unavailable dates
- Available Slot: `#DBEAFE` (light blue) — available time slot background
- Border: `#E5E7EB`
- Cards: white, `border-radius: 12px`, subtle shadow
- Spacing: 8px base grid

---

## Acceptance Criteria

- [ ] App loads with Clerk auth (sign-in required for admin pages)
- [ ] All 4 tables created via commander-table-ddl (bs_event_types, bs_availability, bs_bookings, bs_date_overrides)
- [ ] Default event types seeded on first load
- [ ] Event type list shows all event types as cards with colour dot, duration badge, location icon
- [ ] Create event type modal includes all fields: title, slug, description, duration, colour, location, host, booking window, min notice, buffers, max per day, custom questions, confirmation message, requires approval
- [ ] Slug auto-generates from title, is editable, and checks uniqueness
- [ ] Custom questions builder: add, edit, reorder, delete questions with type selection
- [ ] Active/inactive toggle works on event type cards
- [ ] Delete event type with confirmation dialog
- [ ] Public URL preview shown on each card and is copyable
- [ ] Weekly availability grid renders with 7 days and 30-min time blocks
- [ ] Click to toggle individual time blocks
- [ ] Click-and-drag to select/deselect ranges of blocks
- [ ] "Copy to all weekdays" applies one day's schedule to Mon-Fri
- [ ] Timezone selector changes the display timezone
- [ ] Default availability seeded (Mon-Fri 9am-5pm)
- [ ] Availability saves automatically on change (debounced)
- [ ] Date override calendar shows dates with existing overrides
- [ ] Create date override: unavailable all day or custom hours
- [ ] Override reason field is optional and saves correctly
- [ ] Date override list shows upcoming overrides with edit/delete
- [ ] Empty states for event types list and date overrides
- [ ] Responsive: admin pages work on tablet and mobile
- [ ] Design tokens applied: indigo primary, Geist font, 12px border radius cards
