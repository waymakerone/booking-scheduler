# Booking & Scheduling

Let customers book meetings from a public page, sync to Commander Calendar, and send confirmation emails — powered by Commander Calendar, Email, Contacts, and Automations. Replaces Calendly, Cal.com, and Acuity Scheduling.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React + TypeScript + Vite + Tailwind CSS |
| Auth | Clerk (via WaymakerOS) |
| Data | Commander Tables (Supabase PostgreSQL) |
| Calendar | Commander Calendar (event creation + sync) |
| Email | Commander Email (confirmation + reminders) |
| Contacts | Commander Contacts (auto-create guest contacts) |
| Automations | Commander Automations (reminders, no-show detection) |
| Hosting | Waymaker Host (CX public page + EX admin) |

## Documentation

| Folder | Contents |
|--------|----------|
| `docs/01-planning/product-requirements/` | PRD — data model, views, integration map |
| `docs/02-working/prompts/active/` | Build prompts — 4 phases with YAML front matter |
| `docs/02-working/sessions/` | Session briefs as you build |
| `docs/03-knowledge/` | Patterns discovered during the build |

## Build Phases

| Phase | Prompt | Status |
|-------|--------|--------|
| 1 — Event Types & Availability | `docs/02-working/prompts/active/phase-1-event-types-and-availability.md` | todo |
| 2 — Public Booking Page | `docs/02-working/prompts/active/phase-2-public-booking-page.md` | todo |
| 3 — Confirmation & Reminders | `docs/02-working/prompts/active/phase-3-confirmation-and-reminders.md` | todo |
| 4 — Dashboard & Polish | `docs/02-working/prompts/active/phase-4-dashboard-and-polish.md` | todo |

## Data Model (Quick Reference)

```
bs_event_types ──< bs_bookings >── bs_availability
                       │
                  bs_date_overrides
                  (blocks/custom hours)
```

- **Event Type** defines bookable meeting types — title, duration, location, buffer times, custom questions
- **Availability** defines weekly recurring time slots per host (day_of_week + start/end time)
- **Booking** is the core record — one row per booked appointment, linked to event type and guest details
- **Date Override** blocks specific dates or sets custom hours (holidays, conferences, time off)

## Commander Integration

| Action | Commander Tool | API |
|--------|---------------|-----|
| All booking data | Tables | `commander-table-operations` → CRUD on bs_event_types, bs_availability, bs_bookings, bs_date_overrides |
| Calendar event creation | Calendar | `commander-calendar` → create_event on booking confirmation |
| Confirmation emails | Email | `commander-email-send` → guest + host confirmation |
| Reminder emails | Email | `journeys-send-email` → 24h reminder before booking |
| Guest contact creation | Contacts | `commander-contacts` → auto-create contact from guest email |
| Reminder automation | Automations | `commander-automation-operations` → auto-send reminders, auto-mark no-shows |
| Custom intake questions | Forms | Booking form with custom questions from event type config |
| External calendar sync | Connections | Connect Google/Outlook calendar for conflict detection |

## Critical Rules

- All data lives in Commander Tables — the app is the view + logic layer
- Auth via Clerk: `useAuth().getToken()` → Bearer token on all API calls
- API calls POST to `${SUPABASE_URL}/functions/v1/{function-name}` with `{ action, data }` body
- Public booking page does NOT require auth — guests book without signing in
- Admin pages (event types, availability, bookings list, dashboard) require Clerk auth
- All times stored in UTC, displayed in the viewer's timezone
- Slot calculation: host availability - existing bookings - buffer times - date overrides = available slots
- Design tokens: Indigo `#4F46E5` primary, White `#FFFFFF` background, Green `#059669` confirmed, Amber `#D97706` pending, Red `#DC2626` cancelled, Light blue `#DBEAFE` available slots
- Use Geist font family
- All tables scoped by `organization_id` with RLS policies

## How to Build

1. Read the PRD: `docs/01-planning/product-requirements/booking-scheduler-prd.md`
2. Work through each phase prompt in order
3. Update the YAML `status` field as you go: `todo` → `in-progress` → `review` → `done`
4. Write session briefs in `docs/02-working/sessions/completed/` between sessions

## Quick Reference

| What | How |
|------|-----|
| Dev server | `npm run dev` |
| Build | `npm run build` |
| Tables API | `commander-table-operations` → `query`, `insert`, `update`, `delete` |
| Calendar API | `commander-calendar` → `create_event`, `update_event`, `delete_event` |
| Email API | `commander-email-send` → send confirmation/cancellation emails |
| Contacts API | `commander-contacts` → auto-create guest contacts |
| Automations API | `commander-automation-operations` → reminder + no-show rules |
