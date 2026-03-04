# Booking & Scheduling — Product Requirements

**Status:** Approved
**Author:** Waymaker
**Date:** 2026-03-04
**Last Updated:** 2026-03-04

## Problem Statement

Every service business needs a way for customers to book meetings. The workflow is universal: a host defines their availability, a customer picks a time, the meeting lands on the calendar, and both parties get a confirmation email. Yet most SMBs are stuck between two bad options: pay $10-15/user/month for Calendly, Cal.com, or Acuity Scheduling and fight with limited customisation, separate contact databases, and yet another login — or exchange a dozen emails to find a time that works.

The core workflow is straightforward: define your meeting types (30-min intro call, 60-min consultation), set your availability (Mon-Fri 9am-5pm with a 15-min buffer), share a public link, and let customers self-serve. The booking triggers a calendar event and a confirmation email. Reminders go out 24 hours before. Cancellations and reschedules are handled automatically.

This blueprint builds a booking and scheduling app as a WaymakerOS app. Event types, availability, and bookings live in Commander Tables. Calendar events are created through Commander Calendar. Confirmation and reminder emails are sent through Commander Email. Guest contacts are auto-created in Commander Contacts. Automation rules handle reminders and no-show detection. The app is the view and logic layer — Commander is the data and action layer. The result is a booking system that's part of the operating system, not a standalone tool with its own silo.

## Goals

1. **Public booking page** — A clean, mobile-friendly page where customers pick a date, see available slots, fill in details, and confirm a booking
2. **Event type management** — Define multiple meeting types with duration, location, buffer times, booking window, and custom intake questions
3. **Availability management** — Set weekly recurring availability per host with timezone support and date overrides for holidays or blocks
4. **Calendar sync** — Every booking creates a Commander Calendar event for the host
5. **Email notifications** — Confirmation emails to guest and host, reminder emails before the meeting, cancellation notifications
6. **Booking management** — View, filter, cancel, reschedule, and manage all bookings from an admin interface

## Non-Goals

- This is NOT a full calendar application — no multi-day event scheduling, recurring meetings, or team calendar views
- This is NOT a CRM — contact auto-creation is a convenience feature, not a full contact management system
- This is NOT a payment processing tool — no paid bookings, deposits, or Stripe integration
- This is NOT a room/resource booking system — this is for people booking time with other people
- This is NOT a waitlist system — if no slots are available, the guest sees "no availability" not a waitlist form

## Data Model

### Core Objects

**Event Type** — A bookable meeting type offered by a host.
- Core fields: title, slug (for public URL), description, duration_minutes, color
- Location: location_type (in_person, phone, video, custom), location_details
- Booking rules: booking_window_days, min_notice_hours, buffer_before_minutes, buffer_after_minutes, max_bookings_per_day
- Customisation: questions (jsonb array of custom intake questions), confirmation_message, requires_approval
- Ownership: host_id, organization_id
- State: is_active

**Availability** — A recurring weekly time slot when a host is available.
- Fields: host_id, day_of_week (0-6), start_time, end_time, timezone, is_active
- Multiple rows per host per day allowed (e.g., 9am-12pm and 2pm-5pm)

**Booking** — A confirmed (or pending) appointment between a guest and a host.
- Guest: guest_name, guest_email, guest_phone, guest_timezone
- Time: start_time, end_time (both timestamptz, stored UTC)
- Status: confirmed, pending, cancelled, rescheduled, completed, no_show
- Integration: calendar_event_id (Commander Calendar), contact_id (Commander Contacts)
- Custom data: answers (jsonb — responses to event type questions)
- Lifecycle: cancellation_reason, cancelled_by, rescheduled_from_id, notes, reminder_sent
- Ownership: event_type_id, host_id, organization_id

**Date Override** — A specific date where availability differs from the weekly pattern.
- Fields: host_id, date, is_unavailable (true = blocked, false = custom hours), start_time, end_time, reason

### Tables Schema (Commander Tables)

```
bs_event_types
├── id (uuid, PK)
├── organization_id (text)
├── title (text, required)
├── slug (text, unique per org)
├── description (text, nullable)
├── duration_minutes (integer, required)
├── color (text, nullable — hex)
├── location_type (text: in_person, phone, video, custom)
├── location_details (text, nullable)
├── host_id (text, required — Clerk user ID)
├── is_active (boolean, default true)
├── booking_window_days (integer, default 60)
├── min_notice_hours (integer, default 24)
├── buffer_before_minutes (integer, default 0)
├── buffer_after_minutes (integer, default 15)
├── max_bookings_per_day (integer, nullable)
├── questions (jsonb, nullable)
├── confirmation_message (text, nullable)
├── requires_approval (boolean, default false)
├── created_at (timestamptz)
└── updated_at (timestamptz)

bs_availability
├── id (uuid, PK)
├── organization_id (text)
├── host_id (text, required — Clerk user ID)
├── day_of_week (integer, required — 0=Sunday..6=Saturday)
├── start_time (time, required)
├── end_time (time, required)
├── timezone (text, required)
├── is_active (boolean, default true)
└── created_at (timestamptz)

bs_bookings
├── id (uuid, PK)
├── organization_id (text)
├── event_type_id (uuid, FK → bs_event_types)
├── host_id (text, Clerk user ID)
├── guest_name (text, required)
├── guest_email (text, required)
├── guest_phone (text, nullable)
├── guest_timezone (text, required)
├── start_time (timestamptz, required)
├── end_time (timestamptz, required)
├── status (text: confirmed, pending, cancelled, rescheduled, completed, no_show)
├── location (text, nullable)
├── calendar_event_id (text, nullable)
├── contact_id (text, nullable)
├── answers (jsonb, nullable)
├── cancellation_reason (text, nullable)
├── cancelled_by (text: guest, host, nullable)
├── rescheduled_from_id (uuid, nullable, FK → bs_bookings)
├── notes (text, nullable)
├── reminder_sent (boolean, default false)
├── created_at (timestamptz)
└── updated_at (timestamptz)

bs_date_overrides
├── id (uuid, PK)
├── organization_id (text)
├── host_id (text, required — Clerk user ID)
├── date (date, required)
├── is_unavailable (boolean, default true)
├── start_time (time, nullable)
├── end_time (time, nullable)
├── reason (text, nullable)
└── created_at (timestamptz)
```

### Default Event Type Seeds

| Title | Duration | Location Type | Colour |
|-------|----------|---------------|--------|
| 15 Minute Chat | 15 | video | #06B6D4 |
| 30 Minute Meeting | 30 | video | #4F46E5 |
| 60 Minute Consultation | 60 | video | #7C3AED |
| Discovery Call | 30 | phone | #059669 |
| Demo | 45 | video | #D97706 |

### Commander Integration Map

| Action | Commander Tool | How |
|--------|---------------|-----|
| All booking data | Tables | `commander-table-operations` → CRUD on bs_event_types, bs_availability, bs_bookings, bs_date_overrides |
| Calendar event creation | Calendar | `commander-calendar` → create_event on booking confirmation, delete_event on cancellation |
| Confirmation email (guest) | Email | `commander-email-send` → booking confirmation with date, time, location, cancel/reschedule link |
| Confirmation email (host) | Email | `commander-email-send` → new booking notification to host |
| Reminder email | Email | `journeys-send-email` → 24 hours before the booking |
| Cancellation email | Email | `commander-email-send` → cancellation notification to both parties |
| Guest contact creation | Contacts | `commander-contacts` → auto-create contact from guest email on booking |
| Reminder automation | Automations | `commander-automation-operations` → auto-send reminders, auto-mark no-shows |
| Custom intake questions | Forms | Configurable questions per event type, answers stored in booking.answers |
| External calendar sync | Connections | `commander-connection-operations` → connect Google/Outlook calendar for conflict detection |

## Proposed Solution

### Overview

A dual-mode app deployed to Waymaker Host: a public booking page (CX — no auth required) where customers self-serve, and an admin interface (EX — Clerk auth required) for managing event types, availability, bookings, and viewing analytics. All data lives in Commander Tables. Calendar events created through Commander Calendar. Emails sent through Commander Email. Guest contacts auto-created in Commander Contacts.

The app is the view layer and the scheduling logic. Commander is the data and action layer.

### Key Views

1. **Event Types** (`/event-types`) — Admin page. Card grid of all event types with title, duration badge, location icon, colour dot, active toggle, and public URL preview. Click to edit. "New Event Type" button opens creation form.

2. **Event Type Editor** (modal or page) — Full form: title, slug (auto-generated from title), description, duration (dropdown: 15/30/45/60/90/120 min), location type + details, colour picker, booking window, minimum notice, buffer before/after, max per day, custom questions builder, confirmation message, requires approval toggle.

3. **Availability** (`/availability`) — Weekly grid editor. Rows = days (Mon-Sun). Columns = time slots (30-min increments). Click/drag to set available hours. Timezone selector at top. Date overrides panel: calendar picker, mark dates unavailable or set custom hours.

4. **Public Booking Page** (`/book/:slug`) — No auth. Shows event type title, description, duration, location. Date picker (calendar showing available dates within booking window). Time slot grid (available slots calculated from availability minus bookings minus overrides minus buffers, displayed in guest timezone). Guest form: name, email, phone (optional), timezone (auto-detected), custom question answers. Confirmation screen: date, time, location, "Add to Calendar" links.

5. **Bookings List** (`/bookings`) — Admin page. Table of all bookings with guest name, event type, date/time, status badge, location. Filterable by status, event type, date range. Click row to open detail. Actions: cancel, reschedule, mark complete, mark no-show, add notes.

6. **Booking Detail** (modal or side panel) — Full booking info: guest details, event type, date/time (in host and guest timezone), location, status timeline, custom question answers, host notes, cancel/reschedule buttons.

7. **Dashboard** (`/dashboard`) — Metric cards (upcoming count, this week total, this month total, cancellation rate). Popular times heatmap. Event type popularity chart. Upcoming bookings list.

### User Flow (Guest)

1. Guest receives a booking link: `https://app.waymakerone.com/book/discovery-call`
2. Sees event type details: "Discovery Call — 30 minutes — Video call"
3. Picks a date from the calendar (available dates highlighted)
4. Sees available time slots for that date in their local timezone
5. Picks a slot, fills in name + email + any custom questions
6. Clicks "Confirm Booking"
7. Sees confirmation: "You're booked! Check your email for details."
8. Receives confirmation email with date, time, video link, and cancel/reschedule link
9. Receives reminder email 24 hours before

### User Flow (Host/Admin)

1. Admin creates event types with duration, location, and custom questions
2. Sets weekly availability (Mon-Fri 9am-5pm, with lunch break 12-1pm)
3. Blocks holiday dates in date overrides
4. Shares booking link on website/email signature
5. Gets email notification when a booking is made
6. Sees booking in Commander Calendar
7. Views all bookings in the admin bookings list
8. After the meeting: marks as completed or no-show

### Slot Calculation Logic

The available slot calculation is the core algorithm:

```
For a given date and event type:
1. Get host availability for that day_of_week
2. Check for date overrides — if is_unavailable=true, no slots; if custom hours, use those instead
3. Generate time slots at duration_minutes intervals within available hours
4. Subtract existing confirmed/pending bookings (including buffer_before and buffer_after)
5. Subtract slots within min_notice_hours of current time
6. Subtract if date is beyond booking_window_days
7. Subtract if max_bookings_per_day already reached
8. Return remaining slots
```

## Scope

### Phase 1 (MVP) — Event Types & Availability

- [ ] App scaffold: React + Vite + Tailwind + Clerk auth
- [ ] Tables schema: bs_event_types, bs_availability, bs_bookings, bs_date_overrides
- [ ] API layer: CRUD operations for all tables via authenticated edge function
- [ ] Event type CRUD with all fields
- [ ] Slug auto-generation from title
- [ ] Active/inactive toggle for event types
- [ ] Public URL preview on each event type card
- [ ] Weekly availability editor (day/time grid)
- [ ] Multiple time blocks per day
- [ ] Timezone selector
- [ ] Date overrides: block dates or set custom hours
- [ ] Seed default event types on first load

### Phase 2 — Public Booking Page

- [ ] Public booking route (/book/:slug) — no auth required
- [ ] Event type details display
- [ ] Date picker showing available dates
- [ ] Available slot calculation (availability - bookings - overrides - buffers)
- [ ] Time slots displayed in guest timezone
- [ ] Guest form: name, email, phone, timezone, custom question answers
- [ ] Confirmation screen with "Add to Calendar" links
- [ ] Booking saved to bs_bookings
- [ ] Commander Calendar event created on confirmation
- [ ] Time conflict detection (prevent double-booking)

### Phase 3 — Confirmation & Reminders

- [ ] Confirmation email to guest on booking
- [ ] Confirmation email to host on new booking
- [ ] Reminder email 24 hours before booking
- [ ] Cancellation email to both parties
- [ ] Reschedule flow (guest picks new time, old booking cancelled, new created)
- [ ] Auto-create Commander Contact from guest email
- [ ] Automation rules: auto-send reminders, auto-mark no-shows

### Phase 4 — Dashboard & Polish

- [ ] Dashboard with metric cards, heatmap, charts
- [ ] Bookings list with filters and actions
- [ ] Booking detail with host notes, mark complete, mark no-show
- [ ] Embed snippet generator (iframe + direct link)
- [ ] QR code for booking page
- [ ] Timezone handling (all UTC storage, local display)
- [ ] .ics download for Google Calendar / Outlook
- [ ] Mobile responsive (booking page + admin)
- [ ] waymaker.config.ts manifest for Host Schema
- [ ] Deploy-ready configuration

### Out of Scope

- Paid bookings or payment integration (Stripe, PayPal)
- Multi-host round-robin assignment (one host per event type)
- Waitlist when no slots are available
- Room or resource booking (this is for people, not rooms)
- Recurring meetings (series of bookings on a schedule)
- Video call hosting (uses external video link — Zoom, Google Meet, etc.)
- Multi-timezone team coordination (one timezone per availability set)
- SMS notifications (email only)

## Success Criteria

| Metric | Target |
|--------|--------|
| Public page load | < 2 seconds to render available slots |
| Slot calculation | Correct result in < 500ms (availability - bookings - overrides - buffers) |
| Booking confirmation | < 3 seconds from click to confirmation screen |
| Email delivery | Confirmation email sent within 30 seconds of booking |
| Double-booking prevention | Zero double-bookings under concurrent access |
| Build time (with AI) | < 4 hours for all 4 phases |

## Dependencies

- WaymakerOS organization with Commander access
- Commander Tables for data storage
- Commander Calendar for event creation
- Commander Email for notifications
- (Optional) Commander Contacts for guest auto-creation
- (Optional) Commander Automations for reminders and no-show detection
- (Optional) Commander Connections for external calendar sync

## Risks

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Timezone complexity | High | Medium | Store everything UTC, convert on display; use established libraries (date-fns-tz, luxon) |
| Race condition on booking | Medium | High | Check for conflicts server-side before confirming; use database-level constraints |
| Email deliverability | Medium | Medium | Commander Email handles deliverability; fallback to confirmation screen |
| Slot calculation accuracy | Medium | High | Comprehensive test cases covering edge cases (midnight crossings, DST changes) |
| Calendar sync failures | Low | Medium | Booking is saved regardless of calendar API result; retry on failure |

## Open Questions

- [x] CX (public) or EX (internal)? **Both — CX for public booking page, EX for admin/management**
- [x] Paid bookings? **Out of scope — no payment integration**
- [x] Round-robin host assignment? **Out of scope — single host per event type**
- [ ] Google/Outlook calendar two-way sync? **Out of scope for MVP — one-way create via Commander Calendar**
- [ ] Team availability (multiple hosts for one event type)? **Out of scope — future enhancement**
