# Waitlist

When the day a customer wants is full, put them on the waitlist. They are texted the moment an opening appears.

## When a day is full

`GET /availability` came back empty for the day your customer wants, or every time
left is wrong for them. Instead of ending the conversation, offer the waitlist, the
same way the business's own booking page does: Booking Pro watches the calendar and,
the moment a matching opening appears (a cancellation, a reschedule, new hours), texts
the customer a one-tap link to take it. With `auto_book_ok: true` (and a location that
allows it) it books the opening for them and tells them.

These endpoints need the `read:waitlist` and `write:waitlist` scopes. They are separate
from `write:bookings` on purpose: a waitlist entry is not a booking.

```bash
curl -X POST https://api.bookingpro.ai/api/v1/waitlist \
  -H "Authorization: Bearer bp_sk_live_..." \
  -H "Idempotency-Key: 6f1d2c..." \
  -H "Content-Type: application/json" \
  -d '{
    "location_id": "loc_...",
    "service_id": "svc_...",
    "phone": "+13055550142",
    "first_name": "Maria",
    "date_from": "2026-12-12",
    "time_from": "12:00",
    "time_to": "18:00"
  }'
```

```json
{
  "id": "wl_...",
  "location_id": "loc_...",
  "contact_id": "con_...",
  "service_id": "svc_...",
  "service_ids": ["svc_..."],
  "technician_ids": [],
  "date_from": "2026-12-12",
  "date_to": "2026-12-12",
  "time_from": "12:00",
  "time_to": "18:00",
  "specific_dates": [],
  "days_of_week": [],
  "duration_minutes": null,
  "auto_book_ok": false,
  "notes": null,
  "status": "active",
  "booking_id": null,
  "created_at": "2026-12-01T15:04:05Z",
  "ended_at": null
}
```

- **Who:** `contact_id`, or `phone` (with a name and email if you have them). A phone
  that matches an existing contact uses that contact as it is; otherwise a new contact
  is created, exactly like `POST /contacts`. A contact needs a phone number, because
  the opening arrives by text.
- **When:** `date_from` to `date_to` (one day when you leave `date_to` out), between
  `time_from` and `time_to` in the location's time (the whole day when you leave them
  out). Narrow it with `days_of_week` (0 = Sunday) or `specific_dates`.
- **With whom:** `technician_ids` limits the openings to those staff members; leave it
  out for anyone. `additional_service_ids` adds services to the same visit, and only an
  opening long enough for all of them is offered.
- **Tell your user what happens next:** "You're on the waitlist. You'll get a text the
  moment a time opens up." Nothing is booked yet.

## When the waitlist is not available

The customer is told they will get a text, so the location must be able to send one.
When it cannot, nothing is added and you get `409 waitlist_unavailable` with the reason
in `error.reasons`:

| Reason | What it means |
| --- | --- |
| `waitlist_disabled` | The business turned the waitlist off at this location. |
| `no_sms_number` | The location has no texting number. |
| `notifications_off` | The business turned off automatic waitlist messages. |

The business fixes these in its settings; retrying does not help until it does. A
customer the business marked "Can't book online" gets `422 contact_blocked_online`.

## Checking and removing

`GET /waitlist?contact_id=...&status=open` lists a customer's entries that are still
waiting (`active`, or `offered`: an opening was texted and they have not answered).
`status` also takes one exact value: `fulfilled` (they took an opening, see
`booking_id`), `fulfilled_elsewhere`, `expired`, `cancelled_by_customer`,
`cancelled_by_staff`.

`POST /waitlist/{id}/cancel` takes them off the list. An opening already texted to them
is withdrawn, so its link stops working. Send `cancelled_by: "business"` when the
business removed them (the default is the customer), and `notify: true` to text them
that their waitlist ended.

Class waitlists are separate: a full class puts the contact on that class's own list
when you book it (see [Classes](./classes.md)).
