---
sync:
  type: doc
  layer: Booking & Scheduling
build:
  status: todo
  phase: 2
  priority: P0
  depends_on: ["phase-1-event-types-and-availability"]
  started_at: null
  completed_at: null
---

# Phase 2: Public Booking Page

**Goal:** A public booking page where guests can view event type details, pick a date, see available time slots calculated from host availability minus existing bookings and overrides, fill in their details, and confirm a booking. The booking is saved to Commander Tables and a Commander Calendar event is created.

**PRD Reference:** `docs/01-planning/product-requirements/booking-scheduler-prd.md` — Phase 2

---

## What to Build

### 1. Slot Calculation Engine

The core algorithm that determines which time slots are available for a given date and event type. This is the most critical piece of the booking system.

**File:** `src/services/slots.ts`

```typescript
interface TimeSlot {
  start: Date;       // UTC start time
  end: Date;         // UTC end time
  startLocal: string; // Formatted in guest timezone: "9:00 AM"
  endLocal: string;   // Formatted in guest timezone: "9:30 AM"
  available: boolean;
}

interface SlotCalculationInput {
  eventType: EventType;
  date: string;                    // ISO date: "2026-03-15"
  hostAvailability: Availability[];
  existingBookings: Booking[];
  dateOverrides: DateOverride[];
  guestTimezone: string;           // "America/New_York"
}

function calculateAvailableSlots(input: SlotCalculationInput): TimeSlot[]
```

**Algorithm (step by step):**

```typescript
function calculateAvailableSlots(input: SlotCalculationInput): TimeSlot[] {
  const { eventType, date, hostAvailability, existingBookings, dateOverrides, guestTimezone } = input;
  const targetDate = new Date(date);
  const dayOfWeek = targetDate.getDay(); // 0=Sunday

  // Step 1: Check date overrides
  const override = dateOverrides.find(o => o.date === date);
  if (override?.is_unavailable) return []; // Entire day blocked

  // Step 2: Get available windows for this day
  let windows: { start: string; end: string }[];
  if (override && !override.is_unavailable && override.start_time && override.end_time) {
    // Custom hours from override
    windows = [{ start: override.start_time, end: override.end_time }];
  } else {
    // Regular weekly availability
    windows = hostAvailability
      .filter(a => a.day_of_week === dayOfWeek && a.is_active)
      .map(a => ({ start: a.start_time, end: a.end_time }));
  }

  if (windows.length === 0) return [];

  // Step 3: Generate slots at duration_minutes intervals
  const slots: TimeSlot[] = [];
  for (const window of windows) {
    let slotStart = parseTimeInTimezone(date, window.start, hostAvailability[0]?.timezone);
    const windowEnd = parseTimeInTimezone(date, window.end, hostAvailability[0]?.timezone);

    while (addMinutes(slotStart, eventType.duration_minutes) <= windowEnd) {
      const slotEnd = addMinutes(slotStart, eventType.duration_minutes);
      slots.push({
        start: slotStart,
        end: slotEnd,
        startLocal: formatInTimezone(slotStart, guestTimezone),
        endLocal: formatInTimezone(slotEnd, guestTimezone),
        available: true,
      });
      slotStart = addMinutes(slotStart, eventType.duration_minutes);
    }
  }

  // Step 4: Remove slots that conflict with existing bookings (including buffers)
  for (const slot of slots) {
    const slotWithBuffer = {
      start: addMinutes(slot.start, -eventType.buffer_before_minutes),
      end: addMinutes(slot.end, eventType.buffer_after_minutes),
    };
    const hasConflict = existingBookings.some(booking =>
      booking.status !== 'cancelled' &&
      booking.status !== 'rescheduled' &&
      new Date(booking.start_time) < slotWithBuffer.end &&
      new Date(booking.end_time) > slotWithBuffer.start
    );
    if (hasConflict) slot.available = false;
  }

  // Step 5: Remove slots within min_notice_hours of now
  const minNotice = addHours(new Date(), eventType.min_notice_hours);
  for (const slot of slots) {
    if (slot.start < minNotice) slot.available = false;
  }

  // Step 6: Check max_bookings_per_day
  if (eventType.max_bookings_per_day) {
    const todayBookings = existingBookings.filter(b =>
      b.status !== 'cancelled' &&
      b.status !== 'rescheduled' &&
      isSameDay(new Date(b.start_time), targetDate)
    );
    if (todayBookings.length >= eventType.max_bookings_per_day) {
      slots.forEach(s => s.available = false);
    }
  }

  return slots.filter(s => s.available);
}
```

### 2. Public Booking Route (/book/:slug)

A public page that does NOT require Clerk auth. Guests can access this page directly.

**Route setup:**
```typescript
// In App.tsx — public route (no auth wrapper)
<Route path="/book/:slug" element={<PublicBookingPage />} />

// All other routes wrapped in Clerk auth
<ClerkProvider>
  <Route path="/event-types" element={<EventTypesPage />} />
  ...
</ClerkProvider>
```

**Data fetching (unauthenticated):**
The public booking page needs to fetch event type and availability data without a Clerk token. Options:
1. Create a public edge function `booking-public` that reads event types, availability, and bookings for slot calculation (read-only, scoped by organization)
2. Or use a Supabase anon key with RLS policies that allow public read on bs_event_types (where is_active=true) and bs_availability

**Recommended: public edge function pattern:**
```typescript
// Public API — no auth required
const res = await fetch(`${SUPABASE_URL}/functions/v1/booking-public`, {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    action: 'get_event_type',
    data: { slug: 'discovery-call', organization_id: 'org_xxx' },
  }),
})

// Also: get_available_dates, get_available_slots, create_booking
```

### 3. Public Booking Page — Step 1: Event Type Details

The first thing the guest sees.

**Layout:**
- Organisation logo (if available) or name at top
- Event type title (large, bold): "Discovery Call"
- Duration badge: "30 min"
- Location icon + text: "Video call" or "Phone call" or address
- Description (if set): "A quick introductory call to discuss your needs."
- "Select a date" prompt below

**Colour:**
- Page accent colour matches event type `color`
- Clean white background with minimal chrome

### 4. Public Booking Page — Step 2: Date Picker

A calendar for selecting an available date.

**Calendar component:**
- Monthly calendar view (current month, with next/previous navigation)
- Available dates: normal text, clickable, subtle indigo highlight on hover
- Unavailable dates: greyed out, not clickable (weekends with no availability, dates with overrides, past dates, dates beyond booking_window_days)
- Selected date: indigo background with white text
- Today indicator: small dot below the date number
- Navigate up to `booking_window_days` into the future

**Available date calculation:**
- For each date in the calendar: check if the host has availability for that day_of_week AND no full-day override AND the date is within the booking window AND at least one slot would remain after filtering
- This can be done efficiently: check day_of_week availability first (fast), then only check overrides and bookings for dates that have weekly availability

### 5. Public Booking Page — Step 3: Time Slot Grid

After selecting a date, show available time slots.

**Layout:**
- Date shown at top: "Wednesday, March 15, 2026"
- Timezone indicator: "Times shown in Eastern Time (ET)" with a change link
- Timezone selector (dropdown, auto-detected from browser on first load)
- Time slots as a vertical list of buttons:
  - Each button: "9:00 AM" — start time only (duration is known from event type)
  - Available slots: light blue background (`#DBEAFE`), indigo text, clickable
  - Selected slot: indigo background (`#4F46E5`), white text
  - No hover on unavailable (they're already filtered out)
- If no slots available: "No available times on this date. Please select another date."

**On slot select:**
- Slot highlights in indigo
- "Confirm" button appears below the slot list (or automatically scroll to the guest form)

### 6. Public Booking Page — Step 4: Guest Details Form

After selecting a time slot, collect guest information.

**Form fields:**
- Name (text input, required)
- Email (email input, required)
- Phone (tel input, optional — shown if event type location is phone)
- Timezone (dropdown, pre-filled from auto-detection, editable)
- Custom questions (rendered dynamically from event type `questions` jsonb):
  - For type "text": single-line text input
  - For type "textarea": multi-line textarea
  - For type "select": dropdown with options
  - For type "checkbox": checkbox
  - Required questions marked with asterisk
- "Additional notes" (textarea, optional — always shown)

**Timezone auto-detection:**
```typescript
const detectedTimezone = Intl.DateTimeFormat().resolvedOptions().timeZone;
// e.g., "America/New_York"
```

### 7. Public Booking Page — Step 5: Confirmation

After the guest submits, show confirmation and create the booking.

**On submit:**
1. Validate all required fields
2. Re-check slot availability (prevent race condition — someone else may have booked the same slot)
3. If conflict: show error "Sorry, this time slot was just taken. Please select another time." and return to slot selection
4. Create booking record in bs_bookings via the public edge function
5. Create Commander Calendar event for the host (server-side in the edge function)
6. Show confirmation screen

**Booking record:**
```typescript
{
  event_type_id: eventType.id,
  host_id: eventType.host_id,
  organization_id: eventType.organization_id,
  guest_name: form.name,
  guest_email: form.email,
  guest_phone: form.phone || null,
  guest_timezone: form.timezone,
  start_time: selectedSlot.start.toISOString(),
  end_time: selectedSlot.end.toISOString(),
  status: eventType.requires_approval ? 'pending' : 'confirmed',
  location: resolveLocation(eventType),
  answers: form.customAnswers || null,
}
```

**Confirmation screen:**
- Green checkmark icon
- "You're booked!" (or "Booking request submitted!" if requires_approval)
- Event type title + duration
- Date and time (in guest's timezone)
- Location details
- "Add to Calendar" buttons:
  - Google Calendar (URL: `https://calendar.google.com/calendar/render?action=TEMPLATE&text=...&dates=...&details=...`)
  - Apple Calendar (.ics file download)
  - Outlook (.ics file download)
- Custom confirmation message (if set on event type)
- "Book another" link

**"Add to Calendar" URL generation:**
```typescript
function generateGoogleCalendarUrl(booking: Booking, eventType: EventType): string {
  const start = formatDateForGoogle(booking.start_time); // "20260315T090000Z"
  const end = formatDateForGoogle(booking.end_time);
  const params = new URLSearchParams({
    action: 'TEMPLATE',
    text: eventType.title,
    dates: `${start}/${end}`,
    details: `Booked via ${eventType.title}`,
    location: booking.location || '',
  });
  return `https://calendar.google.com/calendar/render?${params}`;
}

function generateICSFile(booking: Booking, eventType: EventType): string {
  return `BEGIN:VCALENDAR
VERSION:2.0
BEGIN:VEVENT
DTSTART:${formatDateForICS(booking.start_time)}
DTEND:${formatDateForICS(booking.end_time)}
SUMMARY:${eventType.title}
DESCRIPTION:Booked via WaymakerOS
LOCATION:${booking.location || ''}
END:VEVENT
END:VCALENDAR`;
}
```

### 8. Commander Calendar Integration

Create a calendar event when a booking is confirmed.

**Server-side (in the public edge function):**
```typescript
// After saving the booking record
const calendarRes = await fetch(`${SUPABASE_URL}/functions/v1/commander-calendar`, {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${serviceRoleKey}`, // Server-side uses service role
  },
  body: JSON.stringify({
    action: 'create_event',
    data: {
      title: `${eventType.title} with ${guestName}`,
      start_time: booking.start_time,
      end_time: booking.end_time,
      description: `Guest: ${guestName} (${guestEmail})\nLocation: ${booking.location}`,
      attendees: [guestEmail],
    },
  }),
})

// Save calendar_event_id on the booking record
await updateBooking(booking.id, { calendar_event_id: calendarRes.event_id })
```

### 9. Conflict Detection

Prevent double-bookings at the database and application level.

**Application-level check:**
Before creating a booking, query existing bookings for the same host and time range:
```typescript
const conflicts = await queryBookings(token, {
  host_id: eventType.host_id,
  status: ['confirmed', 'pending'],
  start_time_before: selectedSlot.end.toISOString(),
  end_time_after: selectedSlot.start.toISOString(),
})

if (conflicts.length > 0) {
  throw new Error('This time slot is no longer available')
}
```

**Database-level constraint (recommended):**
Add a check constraint or use a database function that prevents overlapping bookings for the same host.

---

## Acceptance Criteria

- [ ] Public booking page loads at /book/:slug without requiring auth
- [ ] Event type details display correctly (title, duration, location, description)
- [ ] Date picker shows a monthly calendar with available/unavailable dates
- [ ] Unavailable dates are greyed out (no availability, overrides, past dates, beyond booking window)
- [ ] Available time slots calculated correctly from availability minus bookings minus overrides minus buffers
- [ ] Time slots displayed in guest's auto-detected timezone
- [ ] Timezone selector allows guest to change display timezone
- [ ] All time slots recalculate when timezone changes
- [ ] Guest form collects name, email, phone (conditional), timezone, custom questions
- [ ] Custom questions render correctly based on type (text, textarea, select, checkbox)
- [ ] Required custom questions validated before submission
- [ ] Conflict re-check on submit prevents double-booking
- [ ] Booking saved to bs_bookings with correct status (confirmed or pending based on requires_approval)
- [ ] Commander Calendar event created with correct title, time, and guest details
- [ ] calendar_event_id saved on the booking record
- [ ] Confirmation screen shows booking details with "Add to Calendar" buttons
- [ ] Google Calendar link opens pre-filled event
- [ ] .ics file downloads for Apple Calendar and Outlook
- [ ] Custom confirmation message displayed if set on event type
- [ ] "No available times" message shown when all slots are taken
- [ ] "This time was just taken" error shown on concurrent booking conflict
- [ ] Public page is mobile-responsive (calendar and slots stack vertically)
- [ ] Loading states: fetching event type, calculating slots, submitting booking
- [ ] Error states: invalid slug (404), no active event type, submission failure
