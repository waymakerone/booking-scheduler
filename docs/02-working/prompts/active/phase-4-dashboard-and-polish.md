---
sync:
  type: doc
  layer: Booking & Scheduling
build:
  status: todo
  phase: 4
  priority: P0
  depends_on: ["phase-3-confirmation-and-reminders"]
  started_at: null
  completed_at: null
---

# Phase 4: Dashboard & Polish

**Goal:** Booking analytics dashboard with metrics and charts, bookings list with filters and actions, embed snippet generator, QR code for booking pages, complete timezone handling, .ics download, mobile responsive design, and deploy-ready configuration.

**PRD Reference:** `docs/01-planning/product-requirements/booking-scheduler-prd.md` — Phase 4

---

## What to Build

### 1. Dashboard (/dashboard)

A summary view showing booking analytics and upcoming meetings.

**Layout — grid of cards:**

**Row 1: Key Metrics (4 cards)**
- **Upcoming Bookings** — Count of confirmed bookings with start_time > now. Large number + "upcoming" label. Click navigates to bookings list filtered to upcoming.
- **This Week** — Count of bookings this week (Mon-Sun). Compare to last week: "+3 from last week" or "Same as last week".
- **This Month** — Count of bookings this calendar month. Compare to last month percentage.
- **Cancellation Rate** — Percentage of cancelled bookings out of total this month. Red if > 20%, amber if 10-20%, green if < 10%.

**Row 2: Charts (2 cards, equal width)**
- **Popular Times Heatmap** — 7 rows (Mon-Sun) x 12 columns (8am-8pm, 1-hour blocks). Cell colour intensity based on booking count for that day/hour combination. Darker indigo = more bookings. Tooltip: "Monday 9am: 12 bookings". Use the last 90 days of booking data.
- **Event Type Popularity** — Horizontal bar chart. Each bar = an event type, length = booking count. Coloured by event type `color`. Show top 5 event types. Use `recharts` BarChart.

**Row 3: Lists (2 cards)**
- **Upcoming Bookings List** — Next 5 upcoming bookings. Each row: guest name, event type title, date + time (relative: "Tomorrow at 9:00 AM", "In 3 days"), status badge. Click navigates to booking detail.
- **Recent Activity** — Last 5 booking events: "John Smith booked Discovery Call — 2 hours ago", "Jane Doe cancelled 30 Minute Meeting — yesterday". Shows creation, cancellation, reschedule, and completion events.

**Row 4: Quick Actions**
- "Share Booking Link" button — opens share modal with links to all active event types
- "Block Dates" button — navigates to availability page, date overrides panel
- "View All Bookings" link — navigates to bookings list

**Dashboard calculations:**
```typescript
// src/lib/dashboardCalculations.ts

interface DashboardMetrics {
  upcomingCount: number;
  thisWeekCount: number;
  lastWeekCount: number;
  thisMonthCount: number;
  lastMonthCount: number;
  cancellationRate: number;   // 0-100 percentage
  popularTimes: HeatmapCell[];
  eventTypePopularity: { eventTypeId: string; title: string; color: string; count: number }[];
  upcomingBookings: Booking[];
  recentActivity: ActivityItem[];
}

interface HeatmapCell {
  dayOfWeek: number;   // 0-6
  hour: number;        // 0-23
  count: number;
}

interface ActivityItem {
  type: 'created' | 'cancelled' | 'rescheduled' | 'completed' | 'no_show';
  booking: Booking;
  timestamp: string;
  description: string;  // "John Smith booked Discovery Call"
}

function calculateDashboardMetrics(
  bookings: Booking[],
  eventTypes: EventType[]
): DashboardMetrics;
```

### 2. Bookings List (/bookings)

A comprehensive list of all bookings with filters and actions.

**Table columns:**
- Guest name (searchable)
- Guest email
- Event type (coloured badge matching event type colour)
- Date & time (in host timezone, sortable)
- Duration (e.g., "30 min")
- Status (badge: confirmed=green, pending=amber, cancelled=red with strikethrough, completed=grey, no_show=red outline, rescheduled=blue)
- Location (icon: video camera, phone, map pin)
- Actions (dropdown: View, Cancel, Reschedule, Mark Complete, Mark No-Show, Add Notes)

**Filters:**
- Status (multi-select: confirmed, pending, cancelled, rescheduled, completed, no_show)
- Event type (dropdown from active event types)
- Date range (this week, this month, last month, custom range)
- Search by guest name or email

**Sort options:**
- Date (newest first — default for past, soonest first for upcoming)
- Guest name (alphabetical)
- Event type

**Tabs or toggle:**
- "Upcoming" — confirmed bookings where start_time > now (default)
- "Past" — all bookings where start_time < now
- "All" — everything

**Empty state:** "No bookings yet. Share your booking link to start receiving bookings." with a "Copy Booking Link" button.

### 3. Booking Detail (Side Panel or Modal)

Full details of a single booking, opened from the bookings list.

**Layout:**
- **Header:** Guest name + event type title + status badge
- **Details card:**
  - Date and time (in both host and guest timezone)
  - Duration
  - Location (with clickable link if video/phone)
  - Guest email (clickable mailto:)
  - Guest phone (clickable tel: if present)
  - Guest timezone
- **Custom question answers** (if any): rendered as label/value pairs
- **Host notes** (editable textarea — saves on blur or with Save button)
- **Status timeline:**
  - Created: "Booked by [guest] on [date]"
  - If rescheduled: "Rescheduled from [old date]"
  - If cancelled: "Cancelled by [guest/host] on [date] — Reason: [text]"
  - If completed: "Marked complete on [date]"
  - If no_show: "Marked no-show on [date]"

**Actions (based on current status):**
- Confirmed: "Mark Complete", "Mark No-Show", "Cancel", "Reschedule"
- Pending: "Confirm", "Cancel"
- Cancelled/Completed/No-Show: read-only (no actions)

### 4. Embed Snippet Generator

Generate embeddable code for website integration.

**Embed modal (accessible from event type cards and dashboard):**

**Tab 1: Direct Link**
- Full URL: `https://app.waymakerone.com/book/discovery-call`
- "Copy Link" button
- Preview of the link as a clickable button

**Tab 2: Inline Embed (iframe)**
```html
<iframe
  src="https://app.waymakerone.com/book/discovery-call?embed=true"
  width="100%"
  height="700"
  frameborder="0"
  style="border-radius: 12px; border: 1px solid #E5E7EB;"
></iframe>
```
- "Copy Code" button
- Preview of the iframe appearance

**Tab 3: Popup Button**
```html
<script src="https://app.waymakerone.com/embed.js"></script>
<button onclick="WaymakerBooking.open('discovery-call')">
  Book a Meeting
</button>
```
- "Copy Code" button
- Button style customisation: colour picker, text input

**Embed mode support:**
When `?embed=true` is in the URL, the public booking page should:
- Hide the header/navigation
- Remove padding/margins for seamless embedding
- Use `postMessage` to communicate height changes to the parent page

### 5. QR Code Generator

Generate a QR code for each booking page link.

**Implementation:**
```typescript
// Use a QR code library: qrcode or qr-code-styling
import QRCode from 'qrcode'

async function generateQRCode(url: string): Promise<string> {
  return QRCode.toDataURL(url, {
    width: 256,
    margin: 2,
    color: { dark: '#4F46E5', light: '#FFFFFF' },
  })
}
```

**QR code display:**
- On each event type card: "QR Code" button opens a modal with the QR code
- Download options: PNG, SVG
- Print-friendly: "Print QR Code" opens print dialog with QR code + event type title + URL

### 6. Timezone Handling (Complete)

Ensure all times are stored in UTC and displayed correctly.

**Storage rule:** All `timestamptz` fields stored in UTC.

**Display rules:**
- Public booking page: display in guest's timezone (auto-detected, user-changeable)
- Admin bookings list: display in host's timezone
- Booking detail: show both host and guest timezones
- Emails: display in recipient's timezone

**Timezone utility functions:**
```typescript
// src/lib/timezone.ts
import { formatInTimeZone, toZonedTime } from 'date-fns-tz'

function formatBookingTime(utcDate: string, timezone: string): string {
  return formatInTimeZone(new Date(utcDate), timezone, 'h:mm a')
  // "9:00 AM"
}

function formatBookingDate(utcDate: string, timezone: string): string {
  return formatInTimeZone(new Date(utcDate), timezone, 'EEEE, MMMM d, yyyy')
  // "Wednesday, March 15, 2026"
}

function formatBookingDateShort(utcDate: string, timezone: string): string {
  return formatInTimeZone(new Date(utcDate), timezone, 'MMM d, yyyy')
  // "Mar 15, 2026"
}

function getTimezoneAbbreviation(timezone: string, date: Date): string {
  return formatInTimeZone(date, timezone, 'zzz')
  // "EST", "PDT", "AEST"
}

function detectBrowserTimezone(): string {
  return Intl.DateTimeFormat().resolvedOptions().timeZone
  // "America/New_York"
}
```

### 7. .ics Calendar Download

Generate .ics files for Google Calendar, Apple Calendar, and Outlook.

**File:** `src/lib/icsGenerator.ts`

```typescript
function generateICS(booking: Booking, eventType: EventType): string {
  const uid = `${booking.id}@waymakerone.com`;
  const now = formatICSDate(new Date());
  const start = formatICSDate(new Date(booking.start_time));
  const end = formatICSDate(new Date(booking.end_time));

  return [
    'BEGIN:VCALENDAR',
    'VERSION:2.0',
    'PRODID:-//WaymakerOS//Booking//EN',
    'CALSCALE:GREGORIAN',
    'METHOD:REQUEST',
    'BEGIN:VEVENT',
    `UID:${uid}`,
    `DTSTAMP:${now}`,
    `DTSTART:${start}`,
    `DTEND:${end}`,
    `SUMMARY:${eventType.title}`,
    `DESCRIPTION:Booked via WaymakerOS\\nGuest: ${booking.guest_name}\\nEmail: ${booking.guest_email}`,
    `LOCATION:${booking.location || ''}`,
    `ORGANIZER;CN=${eventType.host_id}:mailto:host@example.com`,
    `ATTENDEE;CN=${booking.guest_name}:mailto:${booking.guest_email}`,
    'STATUS:CONFIRMED',
    'END:VEVENT',
    'END:VCALENDAR',
  ].join('\r\n');
}

function formatICSDate(date: Date): string {
  return date.toISOString().replace(/[-:]/g, '').replace(/\.\d{3}/, '');
  // "20260315T090000Z"
}

function downloadICS(booking: Booking, eventType: EventType): void {
  const ics = generateICS(booking, eventType);
  const blob = new Blob([ics], { type: 'text/calendar;charset=utf-8' });
  const url = URL.createObjectURL(blob);
  const link = document.createElement('a');
  link.href = url;
  link.download = `${eventType.slug}-${booking.id.slice(0, 8)}.ics`;
  link.click();
  URL.revokeObjectURL(url);
}
```

### 8. Mobile Responsive Design

Ensure all views work on mobile devices.

**Public booking page (mobile-first — most important):**
- Event type details: full-width card
- Date picker: full-width calendar, touch-friendly day cells (min 44px tap targets)
- Time slots: full-width vertical list of buttons, large tap targets
- Guest form: single-column, full-width inputs
- Confirmation: centred card with "Add to Calendar" buttons stacked vertically

**Admin — bookings list (mobile):**
- Card view instead of table
- Each card: guest name + event type (top), date + time (middle), status badge (bottom)
- Tap card to open detail side panel
- Floating action button: "+" to manually add a booking

**Admin — event types (mobile):**
- Single-column card layout
- Edit button on each card (full-screen modal on mobile)
- Public URL as a tappable "Copy" button

**Admin — availability (mobile):**
- Simplified grid: one day at a time (tab between days)
- Time blocks as toggleable list items instead of a grid
- Date overrides: full-screen calendar

**Admin — dashboard (mobile):**
- Single-column layout
- Metric cards: 2x2 grid
- Charts: full-width, horizontal scroll if needed
- Upcoming bookings and activity: stacked full-width cards

**Breakpoints:**
```css
/* Mobile first */
@media (min-width: 640px) { /* sm — tablet */ }
@media (min-width: 768px) { /* md — small laptop */ }
@media (min-width: 1024px) { /* lg — desktop */ }
```

### 9. Bookings Admin Actions

Complete the admin action buttons on the bookings list and detail.

**Mark Complete:**
- Button on booking detail (when status = confirmed and end_time has passed)
- Sets status to `completed`
- Toast: "Booking marked as complete"

**Mark No-Show:**
- Button on booking detail (when status = confirmed and end_time has passed)
- Sets status to `no_show`
- Toast: "Booking marked as no-show"

**Host-Initiated Reschedule:**
- Button on booking detail (when status = confirmed)
- Opens date/slot picker (same as public page)
- On confirm: creates new booking, old set to rescheduled, emails sent

**Add/Edit Notes:**
- Textarea on booking detail view
- Auto-save on blur (debounced)
- Notes are private to the host (not sent to guest)

### 10. Final Polish

- [ ] Loading skeletons for all data-fetching views
- [ ] Error boundaries with friendly error messages
- [ ] Toast notifications for all actions (booking created, cancelled, rescheduled, marked complete, etc.)
- [ ] Page titles (document.title) on all routes
- [ ] URL-based filters on bookings list (query params for shareable links)
- [ ] Favicon matching indigo brand colour
- [ ] Open Graph meta tags for public booking pages (title, description, image)
- [ ] waymaker.config.ts manifest for Host Schema
- [ ] Deploy-ready configuration (environment variables, build settings)
- [ ] Verify all flows end-to-end: create event type → set availability → share link → guest books → confirmation email → reminder → complete/cancel/reschedule
- [ ] Test timezone handling: book across timezones (e.g., guest in London, host in New York)
- [ ] Test edge cases: booking at midnight, DST transitions, booking window boundaries

---

## Acceptance Criteria

- [ ] Dashboard loads with 4 metric cards (upcoming, this week, this month, cancellation rate)
- [ ] Popular times heatmap displays correctly with colour intensity based on booking count
- [ ] Event type popularity bar chart shows top 5 event types with correct colours
- [ ] Upcoming bookings list shows next 5 bookings with relative dates
- [ ] Recent activity list shows last 5 booking events
- [ ] Bookings list shows all bookings with correct status badges and colours
- [ ] Filters work: status, event type, date range, search by guest name/email
- [ ] Tabs switch between Upcoming, Past, and All bookings
- [ ] Booking detail shows all info including both host and guest timezones
- [ ] Host notes save and persist on booking detail
- [ ] Mark Complete button works (sets status, shows toast)
- [ ] Mark No-Show button works (sets status, shows toast)
- [ ] Embed snippet modal shows direct link, iframe code, and popup button code
- [ ] "Copy" buttons work for all embed formats
- [ ] ?embed=true mode hides navigation and adjusts padding
- [ ] QR code generates with correct URL and indigo colour
- [ ] QR code downloadable as PNG
- [ ] All times stored in UTC, displayed in correct timezone
- [ ] Timezone abbreviation shown next to times (EST, PDT, AEST)
- [ ] .ics file downloads correctly and opens in Apple Calendar / Outlook
- [ ] Google Calendar link opens pre-filled event in new tab
- [ ] Public booking page is fully mobile-responsive
- [ ] Admin pages switch to card view on mobile
- [ ] Touch targets are at least 44px on mobile
- [ ] Loading skeletons on all views
- [ ] Toast notifications on all actions
- [ ] waymaker.config.ts manifest created
- [ ] Deploy succeeds to Waymaker Host
