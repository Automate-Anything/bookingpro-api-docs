# Leads

Read the business's leads, add one from your ad tool or website, work it (status, owner, follow-up, notes) and get told when a lead comes in or moves.

## What a lead is

A lead is someone who reached out to a location (a text, a WhatsApp message, a call, a
web chat, a website form) and has not booked or bought yet. The business works them in
its Growth list: answer everyone who **needs a reply**, work the **follow-ups due**, and
move each person through its statuses until they book.

- **Leads belong to a location.** A person has at most one open lead per location. A
  location-limited key only ever sees and changes its own locations' leads; a lead at
  another location answers `404`.
- **Statuses are the business's own.** Each location has a list (the standard one is New
  Lead, Replied, Warm Lead, Cold Lead, Not Interested, Booked, Purchased) and the business
  can rename them or add its own. You always send the status **key** (`warm`), never the
  name. `GET /lead-statuses` lists each location's statuses.
- **Every status has a `state`:** `open` (still being worked), `won` (became a customer:
  Booked, Purchased) or `lost` (Not interested).

These endpoints need the `read:leads` and `write:leads` scopes.

## What moves a lead by itself

Most of a lead's life is automatic, and that keeps the list honest: a message or call
makes the lead (or moves it), an answer from the team moves it to Replied, a booking
moves it to Booked, a sale to Purchased, a cancellation back to Warm, and a lead who goes
quiet becomes Cold. The business decides these rules per location.

So what a key may change is deliberately narrower than what a person in the app may:

| You may | You may not |
| --- | --- |
| Add a lead (`POST /leads`) | Set a `won` status (Booked, Purchased): `422 status_set_by_rules` |
| Move it between the working statuses and to Not interested | Move a lead that already became a customer: `409 lead_converted` |
| Set or clear its owner, follow-up, estimated value and campaign | Change the person's messages, calls, bookings or sales |
| Add notes | |

To make a lead Booked, book the appointment (`POST /bookings`): the lead moves by itself,
exactly as when the business books it.

## Needs a reply

`needs_reply` is `true` when the lead is open, they wrote or called, and nobody on the
team (or the business's AI) answered since. It is the same rule the business sees in the
app. `GET /leads?needs_reply=true` is the list of people waiting on an answer right now.

## Adding a lead

```bash
curl -X POST https://api.bookingpro.ai/api/v1/leads \
  -H "Authorization: Bearer bp_sk_live_..." \
  -H "Idempotency-Key: fb-lead-48213" \
  -H "Content-Type: application/json" \
  -d '{
    "location_id": "loc_...",
    "first_name": "Maria",
    "phone": "+13055550142",
    "custom_campaign": "Facebook spring promo",
    "note": "Asked about laser hair removal, prefers evenings."
  }'
```

Name the person with `contact_id`, or with their `phone` and/or `email`: an existing
customer with that phone or email is used, otherwise a new one is created. Adding never
makes a duplicate; `result` tells you what happened:

| `result` | HTTP | Meaning |
| --- | --- | --- |
| `created` | 201 | A new lead. |
| `reopened` | 201 | They had a Not interested lead there; it came back in the status you asked, with its history (`previous_status`). |
| `existing` | 200 | They already have an open lead there. It is returned unchanged; use `PATCH /leads/{id}` to change it. |
| `kept` | 200 | They already became a customer there, or texted STOP. The lead is returned unchanged: what really happened wins. |

With `existing` or `kept`, anything else you sent (status, owner, follow-up, value,
campaign, note) was not applied: the answer lists those fields in `ignored_fields`, with a
`message`. Nothing is saved when the request is refused (a wrong location or status, for
example): the person is not added either.

When the phone or email matched someone the business already has and your key does not
have `read:contacts`, `contact` holds only their `id`: adding a lead never shows what the
business has stored about a person. Without `read:leads`, an existing lead comes back
with only its `id`, `location_id`, `location_name`, `contact`, `status`, `status_name`, `state`,
`created_at` and `updated_at` (no timeline, notes, messages, owner or value).

A created or reopened lead fires the `lead.created` / `lead.stage_changed` webhooks and
the business's own lead automations (a welcome text, for example), the same as a lead
from any other channel. Send an `Idempotency-Key`, so a retry never adds twice.

## Working a lead

```bash
curl -X PATCH https://api.bookingpro.ai/api/v1/leads/lead_... \
  -H "Authorization: Bearer bp_sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{ "status": "warm", "follow_up_at": "2026-12-14T15:00:00Z", "follow_up_note": "Call about evening slots" }'
```

Send only what you change; one request is saved together or not at all. `owner_user_id`
must be a team member who works at the lead's location (`null` clears the owner).
`follow_up_done: true` marks the follow-up done. `value_cents` is an estimate in the
location's currency (it is never counted as revenue). The campaign belongs to the
customer, so it shows on all their leads. Notes go to `POST /leads/{id}/notes` and are
also saved on the customer's profile as a Sales note.

Everything a key changes shows in the lead's history in the app as done by a connected
app, with the key's name, so the team always knows who did what. `GET /leads/{id}`
returns that history as `timeline` (`by.type` is `person`, `system` or `api`).

## Keeping your system in step

Use webhooks for the moment something happens, and `updated_since` to catch up:

- Subscribe an endpoint to `lead.created` and `lead.stage_changed`. Each delivery carries
  the person (`data.contact`: id, phone, email, name), the location and `data.lead`
  (id, `status`, `status_name`, `state`, and for a change `previous_status`).
- To sync in bulk, call `GET /leads?updated_since=<the time your previous sync started>`
  and follow `next_cursor` to the end. Any change (a status, a reply, a note, a follow-up)
  moves `updated_at`.
