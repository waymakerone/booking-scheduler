# Booking & Scheduling

A complete booking and scheduling app built on WaymakerOS. Customers book meetings from a public page, availability is managed per host, bookings sync to Commander Calendar, and confirmation emails go out automatically — all integrated with Commander Calendar, Email, Contacts, and Automations.

## What You Get

- **Event Types** — Define bookable meeting types with title, duration, location, buffer times, and custom intake questions
- **Availability Editor** — Set weekly availability per host with drag-to-select time blocks, timezone support, and date overrides for holidays
- **Public Booking Page** — Clean, mobile-friendly booking page where guests pick a date, see available slots, fill in their details, and confirm
- **Bookings List** — All bookings with status filters, guest info, quick actions (cancel, reschedule, mark complete, mark no-show)
- **Confirmation Emails** — Automatic emails to guest and host on booking, cancellation, and reschedule
- **Reminders** — Automated reminder emails 24 hours before each booking
- **Dashboard** — Upcoming bookings, weekly/monthly totals, popular times heatmap, cancellation rate, top event types

## Commander Tools Used

| Tool | How the Booking Scheduler Uses It |
|------|------|
| **Tables** | All booking data (event types, availability, bookings, date overrides) |
| **Calendar** | Creates calendar events on booking confirmation |
| **Email** | Sends confirmation, reminder, and cancellation emails |
| **Contacts** | Auto-creates contacts from guest email addresses |
| **Forms** | Custom intake questions on the booking form |
| **Automations** | Auto-send reminders, auto-mark no-shows |
| **Connections** | External calendar sync for conflict detection |

## How to Build

1. Clone this blueprint into your project
2. Open `CLAUDE.md` — it's the router file for your AI coding tool
3. Read the PRD in `docs/01-planning/product-requirements/`
4. Work through the 4 phase prompts in `docs/02-working/prompts/active/`
5. Point Claude Code, Cursor, or Codex at each phase and build

**Estimated build time:** 3-4 hours across all 4 phases.

## Build Phases

| Phase | What You Get |
|-------|-------------|
| 1 — Event Types & Availability | App scaffold, schema (4 tables), event type CRUD, weekly availability editor, date overrides |
| 2 — Public Booking Page | Public booking route, date picker, available slot calculation, guest form, confirmation screen, calendar event creation |
| 3 — Confirmation & Reminders | Email notifications (confirmation, reminder, cancellation), contact auto-creation, reschedule flow, automation rules |
| 4 — Dashboard & Polish | Booking analytics dashboard, embed snippet, timezone handling, mobile responsive, QR code, .ics download |

## Prerequisites

- WaymakerOS organization with Commander access
- Commander Tables enabled
- Commander Calendar enabled
- Commander Email configured (for confirmations and reminders)
- (Optional) Commander Contacts for guest auto-creation
- (Optional) Commander Automations for reminder + no-show rules
