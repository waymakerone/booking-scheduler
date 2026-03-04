---
sync:
  type: doc
  layer: Booking & Scheduling
build:
  status: todo
  phase: 3
  priority: P0
  depends_on: ["phase-2-public-booking-page"]
  started_at: null
  completed_at: null
---

# Phase 3: Confirmation & Reminders

**Goal:** Email notifications for booking confirmation (guest + host), reminders (24h before), cancellation, and reschedule. Auto-create Commander Contacts from guest emails. Reschedule flow where guests pick a new time and the old booking is cancelled. Automation rules for reminders and no-show detection.

**PRD Reference:** `docs/01-planning/product-requirements/booking-scheduler-prd.md` — Phase 3

---

## What to Build

### 1. Email Service Layer

Create a service for sending emails through Commander Email.

**File:** `src/services/email.ts`

```typescript
interface EmailPayload {
  to: string;
  subject: string;
  html: string;
  replyTo?: string;
}

async function sendEmail(token: string, payload: EmailPayload): Promise<void> {
  return api(token, 'commander-email-send', {
    action: 'send',
    data: payload,
  })
}
```

**Email templates (as functions returning HTML):**
```typescript
// src/lib/emailTemplates.ts

interface BookingEmailData {
  guestName: string;
  eventTitle: string;
  duration: number;
  dateFormatted: string;   // "Wednesday, March 15, 2026"
  timeFormatted: string;   // "9:00 AM - 9:30 AM (Eastern Time)"
  location: string;
  hostName: string;
  cancelUrl: string;
  rescheduleUrl: string;
  confirmationMessage?: string;
}

function guestConfirmationEmail(data: BookingEmailData): EmailPayload {
  return {
    to: data.guestEmail,
    subject: `Booking Confirmed: ${data.eventTitle} with ${data.hostName}`,
    html: `
      <div style="font-family: 'Geist', sans-serif; max-width: 600px; margin: 0 auto;">
        <h2 style="color: #059669;">Booking Confirmed</h2>
        <p>Hi ${data.guestName},</p>
        <p>Your booking has been confirmed.</p>
        <div style="background: #F9FAFB; padding: 20px; border-radius: 12px; margin: 20px 0;">
          <p><strong>${data.eventTitle}</strong></p>
          <p>${data.dateFormatted}</p>
          <p>${data.timeFormatted}</p>
          <p>${data.location}</p>
          <p>Host: ${data.hostName}</p>
        </div>
        ${data.confirmationMessage ? `<p>${data.confirmationMessage}</p>` : ''}
        <p>
          <a href="${data.rescheduleUrl}" style="color: #4F46E5;">Reschedule</a> |
          <a href="${data.cancelUrl}" style="color: #DC2626;">Cancel</a>
        </p>
      </div>
    `,
  }
}

function hostNotificationEmail(data: BookingEmailData): EmailPayload {
  return {
    to: data.hostEmail,
    subject: `New Booking: ${data.eventTitle} with ${data.guestName}`,
    html: `
      <div style="font-family: 'Geist', sans-serif; max-width: 600px; margin: 0 auto;">
        <h2 style="color: #4F46E5;">New Booking</h2>
        <p>You have a new booking.</p>
        <div style="background: #F9FAFB; padding: 20px; border-radius: 12px; margin: 20px 0;">
          <p><strong>${data.eventTitle}</strong></p>
          <p>Guest: ${data.guestName} (${data.guestEmail})</p>
          <p>${data.dateFormatted}</p>
          <p>${data.timeFormatted}</p>
          <p>${data.location}</p>
        </div>
      </div>
    `,
  }
}

function reminderEmail(data: BookingEmailData): EmailPayload {
  return {
    to: data.guestEmail,
    subject: `Reminder: ${data.eventTitle} tomorrow with ${data.hostName}`,
    html: `
      <div style="font-family: 'Geist', sans-serif; max-width: 600px; margin: 0 auto;">
        <h2 style="color: #D97706;">Reminder: Upcoming Booking</h2>
        <p>Hi ${data.guestName},</p>
        <p>This is a reminder about your upcoming booking tomorrow.</p>
        <div style="background: #F9FAFB; padding: 20px; border-radius: 12px; margin: 20px 0;">
          <p><strong>${data.eventTitle}</strong></p>
          <p>${data.dateFormatted}</p>
          <p>${data.timeFormatted}</p>
          <p>${data.location}</p>
        </div>
        <p>
          <a href="${data.rescheduleUrl}" style="color: #4F46E5;">Reschedule</a> |
          <a href="${data.cancelUrl}" style="color: #DC2626;">Cancel</a>
        </p>
      </div>
    `,
  }
}

function cancellationEmail(data: BookingEmailData & { cancelledBy: string; reason?: string }): EmailPayload {
  return {
    to: data.guestEmail,
    subject: `Booking Cancelled: ${data.eventTitle}`,
    html: `
      <div style="font-family: 'Geist', sans-serif; max-width: 600px; margin: 0 auto;">
        <h2 style="color: #DC2626;">Booking Cancelled</h2>
        <p>Hi ${data.guestName},</p>
        <p>Your booking has been cancelled${data.reason ? `: ${data.reason}` : '.'}</p>
        <div style="background: #F9FAFB; padding: 20px; border-radius: 12px; margin: 20px 0;">
          <p><strong>${data.eventTitle}</strong> (cancelled)</p>
          <p>${data.dateFormatted}</p>
          <p>${data.timeFormatted}</p>
        </div>
        <p><a href="${data.bookingPageUrl}" style="color: #4F46E5;">Book a new time</a></p>
      </div>
    `,
  }
}
```

### 2. Confirmation Emails (On Booking Creation)

Send emails to both guest and host immediately when a booking is created.

**Integration point:** After the booking record is saved in the `booking-public` edge function (Phase 2).

**Flow:**
1. Booking saved to bs_bookings
2. Calendar event created in Commander Calendar
3. Send guest confirmation email via `commander-email-send`
4. Send host notification email via `commander-email-send`
5. Return confirmation to the guest

**Server-side implementation (in the edge function):**
```typescript
// After booking creation and calendar event creation
const emailData = buildBookingEmailData(booking, eventType, host);

// Send guest confirmation
await sendEmail(serviceRoleKey, guestConfirmationEmail(emailData));

// Send host notification
await sendEmail(serviceRoleKey, hostNotificationEmail(emailData));
```

**Cancel and reschedule URLs:**
```typescript
const cancelUrl = `${APP_URL}/book/${eventType.slug}/cancel/${booking.id}`;
const rescheduleUrl = `${APP_URL}/book/${eventType.slug}/reschedule/${booking.id}`;
```

### 3. Reminder Emails

Send a reminder email 24 hours before the booking.

**Implementation via Commander Automations:**
```typescript
// Create an automation rule when the app is first set up
const reminderRule = {
  name: 'Booking Reminder - 24h',
  trigger: {
    type: 'schedule',
    cron: '0 * * * *',  // Check every hour
  },
  condition: {
    table: 'bs_bookings',
    filters: {
      status: ['confirmed'],
      reminder_sent: false,
      start_time_between: [
        'NOW()',
        'NOW() + INTERVAL 25 HOURS',  // 24h window with 1h buffer
      ],
    },
  },
  action: {
    type: 'send_email',
    template: 'booking_reminder',
  },
}
```

**Alternative: Check on dashboard/bookings list load:**
If Commander Automations is not yet available, implement a simpler approach:
```typescript
// On admin dashboard load, check for bookings needing reminders
async function checkAndSendReminders(token: string) {
  const now = new Date();
  const in25Hours = addHours(now, 25);

  const bookingsNeedingReminder = await queryBookings(token, {
    status: 'confirmed',
    reminder_sent: false,
    start_time_after: now.toISOString(),
    start_time_before: in25Hours.toISOString(),
  });

  for (const booking of bookingsNeedingReminder) {
    const eventType = await getEventType(token, booking.event_type_id);
    const emailData = buildBookingEmailData(booking, eventType);
    await sendEmail(token, reminderEmail(emailData));
    await updateBooking(token, booking.id, { reminder_sent: true });
  }
}
```

### 4. Cancellation Flow

Allow both guests and hosts to cancel bookings.

**Guest cancellation (public — no auth):**
- Route: `/book/:slug/cancel/:bookingId`
- Shows booking details with a "Cancel Booking" button
- Optional: cancellation reason text field
- On confirm:
  1. Update booking status to `cancelled`, set `cancelled_by: 'guest'`, save reason
  2. Delete Commander Calendar event (via calendar_event_id)
  3. Send cancellation email to guest
  4. Send cancellation notification to host
  5. Show "Booking cancelled" confirmation with "Book a new time" link

**Host cancellation (admin — auth required):**
- Button on the booking detail view
- Required: cancellation reason (since host is cancelling on a guest)
- Same flow as above but `cancelled_by: 'host'`

**Cancellation email service:**
```typescript
async function cancelBooking(
  token: string,
  bookingId: string,
  cancelledBy: 'guest' | 'host',
  reason?: string
): Promise<void> {
  // 1. Update booking
  const booking = await updateBooking(token, bookingId, {
    status: 'cancelled',
    cancelled_by: cancelledBy,
    cancellation_reason: reason || null,
  });

  // 2. Delete calendar event
  if (booking.calendar_event_id) {
    await deleteCalendarEvent(token, booking.calendar_event_id);
  }

  // 3. Send cancellation emails
  const eventType = await getEventType(token, booking.event_type_id);
  const emailData = buildBookingEmailData(booking, eventType);

  await sendEmail(token, cancellationEmail({
    ...emailData,
    to: booking.guest_email,
    cancelledBy,
    reason,
  }));

  await sendEmail(token, cancellationEmail({
    ...emailData,
    to: hostEmail,
    cancelledBy,
    reason,
  }));
}
```

### 5. Reschedule Flow

Allow guests to move their booking to a new time.

**Guest reschedule route:** `/book/:slug/reschedule/:bookingId`

**Flow:**
1. Show current booking details at the top: "Current booking: March 15, 9:00 AM"
2. Show the same date picker + slot grid from the booking page (reuse PublicBookingPage components)
3. Guest selects a new date and time slot
4. On confirm:
   a. Create a NEW booking record with `rescheduled_from_id` pointing to the old booking
   b. Update the OLD booking: status = `rescheduled`
   c. Delete old Commander Calendar event
   d. Create new Commander Calendar event
   e. Send reschedule confirmation email to guest (shows old time → new time)
   f. Send reschedule notification to host
5. Show confirmation: "Booking rescheduled!"

**Reschedule email template:**
```typescript
function rescheduleEmail(data: BookingEmailData & { oldDate: string; oldTime: string }): EmailPayload {
  return {
    to: data.guestEmail,
    subject: `Booking Rescheduled: ${data.eventTitle}`,
    html: `
      <div style="font-family: 'Geist', sans-serif; max-width: 600px; margin: 0 auto;">
        <h2 style="color: #4F46E5;">Booking Rescheduled</h2>
        <p>Hi ${data.guestName},</p>
        <p>Your booking has been rescheduled.</p>
        <div style="background: #FEF3C7; padding: 16px; border-radius: 8px; margin: 12px 0;">
          <p><strong>Previous:</strong> ${data.oldDate} at ${data.oldTime}</p>
        </div>
        <div style="background: #D1FAE5; padding: 16px; border-radius: 8px; margin: 12px 0;">
          <p><strong>New:</strong> ${data.dateFormatted} at ${data.timeFormatted}</p>
        </div>
        <p>${data.location}</p>
        <p>
          <a href="${data.rescheduleUrl}" style="color: #4F46E5;">Reschedule again</a> |
          <a href="${data.cancelUrl}" style="color: #DC2626;">Cancel</a>
        </p>
      </div>
    `,
  }
}
```

### 6. Auto-Create Commander Contact

When a new guest books, automatically create (or update) a contact in Commander Contacts.

**Implementation (server-side in edge function):**
```typescript
async function ensureContact(
  token: string,
  guestName: string,
  guestEmail: string,
  guestPhone: string | null,
  organizationId: string
): Promise<string> {
  // Check if contact exists by email
  const existing = await queryContacts(token, {
    email: guestEmail,
    organization_id: organizationId,
  });

  if (existing.length > 0) {
    // Update phone if provided and not set
    if (guestPhone && !existing[0].phone) {
      await updateContact(token, existing[0].id, { phone: guestPhone });
    }
    return existing[0].id;
  }

  // Create new contact
  const contact = await createContact(token, {
    name: guestName,
    email: guestEmail,
    phone: guestPhone,
    organization_id: organizationId,
    source: 'booking',  // Tag the source
  });

  return contact.id;
}
```

**Integration:**
After booking is created, call `ensureContact` and save the `contact_id` on the booking record.

### 7. No-Show Detection Automation

Automatically mark bookings as no-show if the meeting time has passed.

**Automation rule:**
```typescript
const noShowRule = {
  name: 'Auto-mark No-Shows',
  trigger: {
    type: 'schedule',
    cron: '*/30 * * * *',  // Check every 30 minutes
  },
  condition: {
    table: 'bs_bookings',
    filters: {
      status: 'confirmed',
      end_time_before: 'NOW() - INTERVAL 30 MINUTES',  // 30 min after meeting end
    },
  },
  action: {
    type: 'update',
    data: { status: 'no_show' },
  },
}
```

**Alternative: Admin action:**
- "Mark No-Show" button on the booking detail view
- Sets status to `no_show`
- No email sent (the guest didn't show up)

**Simpler approach (if automations not available):**
On bookings list load, show a banner: "3 bookings may be no-shows" for confirmed bookings past their end time. "Mark all as no-show" button or individual "Mark no-show" on each.

### 8. Booking Status Lifecycle

Ensure all status transitions are properly handled:

```
confirmed ──→ completed    (host marks complete after meeting)
confirmed ──→ cancelled    (guest or host cancels)
confirmed ──→ rescheduled  (guest reschedules → new booking created)
confirmed ──→ no_show      (auto or manual after meeting time passes)
pending   ──→ confirmed    (host approves if requires_approval)
pending   ──→ cancelled    (guest or host cancels)
```

---

## Acceptance Criteria

- [ ] Guest receives confirmation email on booking with correct date, time, location, and cancel/reschedule links
- [ ] Host receives notification email on new booking with guest details
- [ ] Confirmation email includes custom confirmation message if set on event type
- [ ] Reminder email sent 24 hours before booking (via automation or dashboard check)
- [ ] reminder_sent flag set to true after sending to prevent duplicate sends
- [ ] Guest cancellation page loads at /book/:slug/cancel/:bookingId without auth
- [ ] Cancellation updates booking status, deletes calendar event, sends emails to both parties
- [ ] Cancellation reason saved if provided
- [ ] cancelled_by field correctly set to 'guest' or 'host'
- [ ] Host cancellation from admin requires a reason
- [ ] Reschedule page loads at /book/:slug/reschedule/:bookingId
- [ ] Reschedule shows current booking details and date/slot picker for new time
- [ ] Old booking set to 'rescheduled', new booking created with rescheduled_from_id link
- [ ] Reschedule emails show old time and new time
- [ ] Commander Contact auto-created from guest email on first booking
- [ ] Existing contact found by email and reused (no duplicates)
- [ ] contact_id saved on booking record
- [ ] No-show detection available (auto or manual)
- [ ] "Mark Complete" button on booking detail sets status to 'completed'
- [ ] All email templates render correctly with proper formatting
- [ ] Email sending failures do not block booking creation (graceful degradation)
