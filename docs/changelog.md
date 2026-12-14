# Changelog

API changes, additions, and deprecations.

## 2026-12-14: Set a service's suggested add-ons

Additive. Set which services and products a location suggests with a service (offered
when it is booked online, at the front desk and at checkout). See
[Suggested add-ons](./suggested-addons.md).

- `PUT /services/{id}/suggested-addons` (with `Idempotency-Key`): replaces one location's
  list, at most 4, all or nothing. `GET /services` already returns `suggested_addons`.
- New scope: `write:catalog`.

## 2026-12-10: Leads and lead webhooks

Additive. Read and work the business's leads (the Growth list) from your CRM, ad tool or
website, and get told when a lead comes in or changes status. See [Leads](./leads.md).

- `GET /leads`: the leads at the key's locations, filtered by `location_id`, `status`,
  `state`, `needs_reply`, `updated_since` or `contact_id`. `GET /leads/{id}` adds the
  timeline.
- `POST /leads` (with `Idempotency-Key`): add a lead by `contact_id` or phone / email.
  Never a duplicate: `result` says `created`, `reopened`, `existing` or `kept`.
- `PATCH /leads/{id}`: status, owner, follow-up, estimated value, campaign. A key never
  sets Booked or Purchased (`status_set_by_rules`) and never moves a lead that became a
  customer (`409 lead_converted`).
- `POST /leads/{id}/notes`: a note, also saved on the customer as a Sales note.
- `GET /lead-statuses`: each location's statuses and which a key may set.
- New webhook events: `lead.created`, `lead.stage_changed` (with `data.lead`).
- New scopes: `read:leads`, `write:leads`.

## 2026-12-01: Appointment waitlist

Additive. When the day a customer wants is full, put them on the business's
appointment waitlist, exactly like the booking page's "Join the waitlist"; they are
texted the moment a matching opening appears. See [Waitlist](./waitlist.md).

- `POST /waitlist` (with `Idempotency-Key`): `contact_id` or `phone`, the service(s),
  a date window and optional times, staff and weekdays. A location that cannot text
  waitlist customers answers `409 waitlist_unavailable` with `error.reasons`.
- `GET /waitlist`: the entries at the key's locations, filtered by `contact_id`,
  `service_id`, `location_id` or `status` (`open` = still waiting).
- `POST /waitlist/{id}/cancel`: take a customer off the list (`notify` texts them).
- New scopes: `read:waitlist`, `write:waitlist`.

## 2026-11-17: Booking requests, online booking times, class guests and live stream

Additive; nothing changes for a business that does not use these settings.

- **Booking requests.** At a location that approves online bookings before they are
  confirmed (for every booking, or only for chosen services), `POST /bookings` now
  creates a request, exactly like the booking page: the booking comes back with
  `approval_status: "pending"`, it holds the time, the business is asked to approve or
  decline it, and the customer is sent nothing until it is approved. It then reads
  `approved` (the customer gets the normal confirmation), or `declined` / `expired`
  (cancelled). This applies to services that need several staff members too (one answer
  covers the whole visit). Tell your user the business will confirm it. A new
  `503 approval_policy_unavailable` means the setting could not be read; nothing was
  booked. The AI receptionist (chat and phone) follows the same rule and tells the
  customer the business will confirm.
- **`approval_status` and `staff_requested` on bookings.** Both are on every booking
  object (`GET /bookings`, `GET /bookings/{id}`, the create, cancel and reschedule
  answers). `approval_status` is null for a booking that was never a request.
  `staff_requested` is true when the customer picked the staff member by name (on the
  API: you sent `technician_id`), false for "any available", null for bookings made in
  the dashboard.
- **Online booking times.** `GET /availability` applies the location's online booking
  times (an interval between start times, and "minimize gaps") exactly as the booking
  page does, so you never offer a time the booking page would not. `POST /bookings` and
  `POST /bookings/{id}/reschedule` accept only those times (`409 slot_unavailable`
  otherwise, with alternatives). Locations without these rules are unchanged.
- **Classes.** `POST /classes/{id}/book` takes `attendance_mode` (`in_person`, the
  default, or `livestream`) and `guests` (`{ "count": 2, "names": ["Dana", "Lee"] }`):
  the friends' spots are booked with the contact's own, all or none. New refusals:
  `409 livestream_full`, `409 not_enough_spots`, `400 livestream_no_guests`. The answer
  adds `attendance_mode`, `guest_count` and `guest_attendee_ids`. The roster on
  `GET /classes/{id}` documents `is_extra_spot` (a guest spot; `contact_id` is the host)
  and `guest_name`.
- **Gift cards.** `GET /gift-cards` and `GET /gift-cards/{id}` return `service_id`,
  `service_name` and `service_quantity` for a card that is for a service rather than an
  amount, and `redeemed_package_id` once it was redeemed into a prepaid package.
- **Packages.** `GET /packages` returns `auto_renew_mode` (`off`, `when_used_up`,
  `schedule`), `auto_renew_interval` (`week` / `month`) and `auto_renew_interval_count`.

## 2026-11-16: Booking window per client and upcoming-appointment limit

Additive; nothing changes for a business that does not turn these on.

- A business can give clients with a tag (for example VIP) a longer booking window than its
  standard Advance Booking, and can limit how many upcoming appointments one client may hold
  at a location (standard and tagged clients can differ).
- `GET /availability` takes optional `contact_id`, `phone` or `email`: the slots then follow
  that client's own window, and the answer carries `booking_window` (`advance_days`,
  `max_upcoming`, `upcoming_count`, `upcoming_limit_reached`). Without them the standard
  window applies, exactly as before.
- `POST /bookings` applies the same rules to the client it books. One appointment over the
  limit returns `422 upcoming_limit_reached`; a date past the client's window is
  `422 booking_rule_violation`, as before. Rescheduling never counts against the limit.

## 2026-11-05: Any Idempotency-Key works on POST /bookings

- Fix: an `Idempotency-Key` that is not a UUID (for example `order-123`) made `POST /bookings`
  answer `500`. Any string up to 255 characters now works, and a retry with the same key
  still returns the original booking.

## 2026-11-02: Staff with Online booking off

Additive; nothing changes for existing keys.

- A staff member whose **Online booking** switch is off at a location is not offered by
  `GET /availability` and cannot be booked or rescheduled onto with `POST /bookings` or
  `POST /bookings/{id}/reschedule` (`technician_not_found`), the same as on the business's
  booking page. Clients never reach them.
- A key with **Can book staff with Online booking off** (set by the business under
  Developers, per key) still sees and books them, for a business's own test or front desk
  integrations. Everything else about the key is unchanged.

## 2026-10-21: Services that need several staff members

Additive; no existing field changed.

- `GET /services` and `GET /services/{id}` return `staff_needed` (1 to 6). A couples massage
  is 2: one appointment, two staff members at the same time, in one room.
- For such a service `GET /availability` only returns times when that many staff members
  who do it are free together, and `POST /bookings` books all of them (you send one
  booking; the business sees one booking per staff member, linked). The price is split
  evenly between them; the customer pays the service price once.

## 2026-10-20: Booking a client who has no phone

- Fix: `POST /bookings` with a `contact_id` for a client who has an email but no phone
  number now keeps that client on the booking. Before, the booking was made without the
  client attached.

## 2026-10-20: Replaced gift cards, and what a cancel does with a deposit

Additive; no existing field changed.

- **Replaced gift cards are linked.** When a business replaces a lost or damaged card, the
  whole balance moves to a new card. `GET /gift-cards` and `GET /gift-cards/{id}` now
  return `replaced_by_gift_card_id` on the old card (it reads `voided` at balance 0; the
  customer kept their money on the new card) and `replaces_gift_card_id` on the new one. Both are `null` otherwise.
- **Cancel and deposits, documented.** `POST /bookings/{id}/cancel` turns anything the
  customer already paid toward the appointment into store credit with the business, and a
  late-cancellation fee from the business's policy is taken from that deposit first. No
  card is refunded automatically.

## 2026-10-16: Location limits everywhere, and a currency error code

- **Location-limited keys are now limited on every location record.** `GET /gift-cards/{id}`,
  `GET /contacts/{id}/memberships`, `GET /members/{id}/visits` and every webhook route now
  honor the key's locations (a record of another location answers `404`), and the
  documented `location_id` filter on `GET /gift-cards`, `GET /packages` and
  `GET /memberships` now narrows the list (it must be one of the key's locations).
- **New error code `currency_mismatch`** (`422`, `type: invalid_request`): a request that
  would carry money or value between locations that use different currencies. Do not
  retry it; the message says why. Class check-in and cancel used to answer
  `500 class_action_failed` for this case. See [Errors](./errors.md).
- **`POST /members/resolve` checks every check-in rule** (blackout window,
  home-location-only, the location's check-in blocks, per-member credits and the currency
  rule), so `valid_for_checkin: true` means the check-in will be accepted. New optional
  fields `message` and `block_reasons`.

## 2026-10: Built for chat and texting assistants

Additive; no existing field changed.

- **Find a client's appointments**: `GET /bookings` takes `phone` and `email` (matched
  the same way booking matches a contact, any stored phone format) and returns
  `contact_found` and `matched_contacts`, each with `client_status` (`new` or
  `returning`). New `exclude_cancelled` and `order` (`asc` / `desc`) filters.
- **Alternatives on a taken time**: `409 slot_unavailable` on create and reschedule
  now includes `error.alternatives`, up to 3 of the next open slots for the same
  service and staff member. A failed reschedule leaves the original untouched.
- **Availability**: the response includes the location's `timezone` and
  `next_available` (the earliest open slot, searched past the requested days when
  they have none). New `limit` parameter. Every slot carries `technician_name`.

## 2026-10: Scheduling fixes and new fields

Fixes (behavior now matches the public booking page):

- `GET /availability` returned slot times shifted by the location's UTC offset. Slot
  `start` / `end` are now the correct instants.
- "Any available": without `technician_id`, at a location where every appointment
  needs a staff member, availability is the union across everyone who performs the
  service, each slot names the staff member who is free (`technician_id`), and
  `POST /bookings` without `technician_id` assigns that person. At most 7 days per
  request in this mode (`422 days_too_large`).
- Availability, create and reschedule size the visit for the staff member doing it
  (their own duration, waiting period and cleanup time), and create and reschedule
  re-check the start against working and location hours and the booking rules.
- `POST /bookings/{id}/cancel` now cancels exactly like the dashboard (status,
  notifications, calendar, `booking.cancelled` webhook and automations).
- Rescheduling to another staff member re-sizes the visit for that person. A
  cancelled booking can no longer be rescheduled (`409 booking_cancelled`).
- `GET /services/{id}` and `POST /bookings` use the same catalog as `GET /services`
  (the location's price; deleted, inactive or not-offered services are not found).
  An unknown `service_id` on `GET /availability` is a `404` instead of a 30 minute guess.
- A malformed id (not a UUID) is a `422 invalid_id` / `invalid_field`, not a `500`.
- `GET /contacts?search=` finds a name written with or without accents ("jose" finds
  "José", "pena" finds "Peña"). Contacts that match the exact spelling come first, in
  the same order as before; accent-only matches are listed after them.
- Temporary read failures answer `503` (retry) instead of a partial result.

New fields:

- **Service**: `wait_minutes`, `finish_minutes`, `client_stays_in_room`.
- **Booking**: `status` is now always one of the documented values, mapped from the
  status's meaning (new values `checked_in`, `passed`); the business's own name is
  `status_name`. `staff_busy` lists when the staff member is actually busy. `slug`
  is documented.
- **Currency**: every priced object (`Location`, `Service`, gift cards, packages,
  membership plans) has a `currency` (uppercase ISO 4217), and webhook payment events
  (`payment.received`, `payment.refunded`) carry `data.currency` next to
  `amount_cents` and `tip_cents`. Additive; no existing field changed. Never assume USD.
- **Webhooks**: the delivery body is documented as `WebhookEvent`.

Spec corrections: `GET /services` is not paginated (it never was), and fields the API
never returned were removed from the spec (`Service.category`, `Location.slug`,
`Contact.location_id`, and the `location_id` filter on `GET /contacts`).

## 2026-09: Classes (gyms and studios)

- **Classes**: `GET /classes` (the timetable with booked / spots left), `GET /classes/{id}`
  (roster with what covers each spot, plus the waitlist), `POST /classes/{id}/book`,
  `POST /classes/{id}/cancel`, `POST /classes/{id}/check-in` (consumes the covering
  membership visit or package credit; honors the member check-in alert blocks).
- New scopes: `read:classes`, `write:classes`.

## 2026-09: Members and check-in

- **Members**: `POST /members/resolve` (map a member code or fob UID to a member and
  check eligibility, for kiosks, turnstiles, and biometric devices),
  `POST /members/check-in` (record a facility check-in), `GET /members/{id}/visits`.
- **Memberships**: `GET /contacts/{id}/memberships` (what a customer holds, with status
  and remaining credits).
- New scopes: `write:memberships`, `checkin:members`.

## 2026-09: v1 launch

The first public version of the Booking Pro API:

- **General**: `GET /ping`.
- **Availability**: `GET /availability`.
- **Catalog**: `GET /services`, `GET /services/{id}`, `GET /locations`.
- **Contacts**: `GET /contacts`, `GET /contacts/{id}`, `POST /contacts`, `PATCH /contacts/{id}`.
- **Bookings**: `GET /bookings`, `GET /bookings/{id}`, `POST /bookings`,
  `POST /bookings/{id}/cancel`, `POST /bookings/{id}/reschedule`.
- **Stored value (read)**: gift cards, package templates, membership plans.
- Per-key API keys with scopes, cursor pagination, idempotency keys, and a published
  Claude Agent Skill.
