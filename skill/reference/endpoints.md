# Booking Pro API - Endpoint Catalog

Base URL: `https://api.bookingpro.ai/api/v1`
Auth: `Authorization: Bearer bp_sk_live_...` on every request.
All money is in integer cents of the object's `currency` (uppercase ISO; each location has its own, see `GET /locations`). All times are ISO 8601 (UTC).

## Scopes

Each key carries a set of scopes chosen when it was minted. A call that needs a scope the key lacks returns `403 insufficient_scope`.

| Tag | Scope |
| --- | --- |
| General | `(any valid key)` |
| Availability | `read:availability` |
| Catalog | `read:catalog (read), write:catalog (suggested add-ons)` |
| Contacts | `read:contacts (read), write:contacts (create/update)` |
| Bookings | `read:bookings (read), write:bookings (create/cancel/reschedule)` |
| Gift Cards | `read:giftcards` |
| Packages | `read:packages` |
| Memberships | `read:memberships` |
| Members | `checkin:members (resolve/check-in), read:memberships (visit history)` |
| Classes | `read:classes (read), write:classes (book/cancel/check-in)` |
| Waitlist | `read:waitlist (read), write:waitlist (add/cancel)` |
| Webhooks | `read:webhooks (read), write:webhooks (create/delete/rotate secret)` |
| Reviews | `read:reviews` |
| Reward Points | `read:loyalty` |
| Leads | `read:leads (read), write:leads (add/update/notes)` |

---

## GET /ping

Scope: `(any valid key)`

**Verify a key.** Returns the identity a key resolves to. Use it to confirm a key works and to see which company, scopes, environment, and locations it is bound to.

Success: `200`

---

## GET /availability

Scope: `read:availability`

**List open slots.** Returns bookable start times for a service at a location on a given date (or date range). Honors the location's business hours, staff schedules, existing bookings, classes, rooms, and booking rules, exactly like the public booking page. Each slot is sized for the staff member who would do it (their own duration, waiting period and cleanup time for the service).

Without `technician_id`: at a location where every appointment needs a staff member, this is "any available": a time is listed when ANY staff member who performs the service is free, and the slot's `technician_id` is the staff member `POST /bookings` assigns when you book that start without naming one (the first free one in the location's booking priority order). At most 7 days per request in this mode. At a location that books appointments onto rooms, the slots come from the rooms and `technician_id` is null.

The location's online booking times apply too, exactly as on the booking page (Booking rules > Online booking times): when the business set an interval between start times (for example every 45 minutes from opening), only those starts are listed, and with "minimize gaps" on, a staff member who already has bookings that day is offered only the times that leave no gap (right when a booking ends, or ending right when the next one starts).

Every `start` returned here is accepted by `POST /bookings` (unless someone books it first, which returns `409`).

When the requested days have no open time, `next_available` is the first open slot after them (searched up to 60 days ahead, 28 in any-available mode), so you can offer the earliest time without a second call. It is also set to the first slot when there are slots. Pass `limit` to return only the earliest slots (for example `limit=20` for a text conversation).

How far ahead a client may book can depend on the client: a business can give clients with a tag (for example VIP) a longer window than its standard Advance Booking, and can limit how many upcoming appointments one client may hold. Pass `contact_id`, `phone` or `email` to get that client's own window (and `booking_window` in the answer); without one, the standard window applies. `POST /bookings` applies the same rules to the client it books.

Parameters:
- `location_id` (query) (required)
- `service_id` (query) (required)
- `date` (query) (required) - Start date (YYYY-MM-DD), interpreted in the location's timezone.
- `days` (query) - Number of days from `date` to include (1-31). Defaults to 1.
- `technician_id` (query) - Restrict to a specific staff member. Must be someone who performs the service at the location (otherwise `404 technician_not_found`).
- `limit` (query) - Return at most this many slots, earliest first (1-500). Omit for every slot in the range.
- `contact_id` (query) - The client who is booking. Their own booking window applies (a tag rule can let them book further ahead than the standard window).
- `phone` (query) - The client's phone number, when you do not have a `contact_id`. Matched to the client on file; an unknown number gets the standard window.
- `email` (query) - The client's email, when you have neither `contact_id` nor `phone`.

Success: `200`

---

## GET /services

Scope: `read:catalog (read), write:catalog (suggested add-ons)`

**List services.** The bookable services offered, scoped to the key's locations: every active service assigned to each location and open for online booking, with that location's price and duration. Each location lists its own rows (the same service at two locations is two rows with two ids). The list is complete in one response (not paginated).

Parameters:
- `location_id` (query) - Restrict to a single location. Must be one the key can access.

Success: `200`

---

## GET /services/{id}

Scope: `read:catalog (read), write:catalog (suggested add-ons)`

**Retrieve a service.** The same object `GET /services` returns. A service that list hides (deleted, inactive, not offered at its location, or closed to online booking) is a `404`.

Parameters:
- `id` (path) (required)

Success: `200`

---

## PUT /services/{id}/suggested-addons

Scope: `read:catalog (read), write:catalog (suggested add-ons)`

**Set a service's suggested add-ons.** Replaces the list of add-ons one location suggests with this service: the services and products a client is offered next to it when they book it online, in the customer portal, at the front desk and at checkout, optionally at a special add-on price. The same list as Catalog > a service > Suggested add-ons in the dashboard. Send the WHOLE list in the order to show it (at most 4, the most a client is shown); an empty list removes every suggestion. Each location has its own list: pass `location_id`, unless the service belongs to one location or your key has only one. The whole list is saved or nothing is. An add-on service must be an active appointment service offered at that location; an add-on product must be an active retail product sold there. Calling it again with the same list changes nothing, and `Idempotency-Key` replays the first answer. Needs `write:catalog`.

Parameters:
- `id` (path) (required)
- `location_id` (query) - The location whose list to replace. Must be one the key can access. Required when the service is offered at several locations and the key can reach more than one.
- `Idempotency-Key` (header) - A unique key you generate per logical create. Retrying with the same key returns the original result instead of creating a duplicate.


Request body:
  - `addons`: array (required) - The whole list, in order. Empty = suggest nothing.

Success: `200`

---

## GET /products

Scope: `read:catalog (read), write:catalog (suggested add-ons)`

**List products.** The products of each location's online store, scoped to the key's locations: only a location whose online store is switched on, and only the products shoppers can see there, with that location's price and the name shoppers see (the product's online name when the business set one). Each location lists its own rows. The list is complete in one response (not paginated). Orders are placed through the business's own store checkout, not this API.

Parameters:
- `location_id` (query) - Restrict to a single location. Must be one the key can access.

Success: `200`

---

## GET /products/{id}

Scope: `read:catalog (read), write:catalog (suggested add-ons)`

**Retrieve a product.** The same object `GET /products` returns, from the first of the key's locations whose store sells it (or the `location_id` you pass). A product that list hides (store off, offline, deleted, not stocked at the location) is a `404`.

Parameters:
- `id` (path) (required)
- `location_id` (query) - Restrict to a single location. Must be one the key can access.

Success: `200`

---

## GET /locations

Scope: `read:catalog (read), write:catalog (suggested add-ons)`

**List locations.** The locations this key may act on.

Success: `200`

---

## GET /contacts

Scope: `read:contacts (read), write:contacts (create/update)`

**List contacts.** Contacts are shared by every location of the company.

Parameters:
- `search` (query) - Fuzzy match on name, phone, or email. A name also matches when written with or without accents ("jose" finds "José"); those contacts are listed after the exact-spelling matches.
- `limit` (query)
- `cursor` (query) - The `next_cursor` from a previous page.

Success: `200`

---

## POST /contacts

Scope: `read:contacts (read), write:contacts (create/update)`

**Create a contact.** Creates a customer record. Phone numbers are normalized to E.164. If a contact with the same phone already exists at the location, the existing record is returned (idempotent on phone) rather than duplicated.

Parameters:
- `Idempotency-Key` (header) - A unique key you generate per logical create. Retrying with the same key returns the original result instead of creating a duplicate.


Request body:ContactCreate

Success: `201`

---

## GET /contacts/{id}

Scope: `read:contacts (read), write:contacts (create/update)`

**Retrieve a contact.** 
Parameters:
- `id` (path) (required)

Success: `200`

---

## PATCH /contacts/{id}

Scope: `read:contacts (read), write:contacts (create/update)`

**Update a contact.** 
Parameters:
- `id` (path) (required)

Request body:ContactUpdate

Success: `200`

---

## GET /bookings

Scope: `read:bookings (read), write:bookings (create/cancel/reschedule)`

**List bookings.** Lists bookings, newest first by default. To find a client's appointments from what you know about them, pass `phone` and/or `email`: the client is matched the same way booking matches a contact (any stored phone format), and the response adds `contact_found` and `matched_contacts` (more than one person can share a phone). Each matched contact carries `client_status`: `returning` when they have a past visit (an appointment completed, checked in or passed), otherwise `new`. For a "what are my upcoming appointments" lookup use `from` = now, `order=asc` and `exclude_cancelled=true`.

Parameters:
- `location_id` (query) - Restrict to a single location. Must be one the key can access.
- `phone` (query) - Only bookings of the contact(s) with this phone number (any format; at least 7 digits).
- `email` (query) - Only bookings of the contact(s) with this email (case-insensitive exact match).
- `exclude_cancelled` (query) - Leave out cancelled bookings.
- `order` (query) - Sort by start time, `desc` (newest first, the default) or `asc` (soonest first).
- `from` (query) - Include bookings starting on/after this date-time.
- `to` (query) - Include bookings starting before this date-time.
- `contact_id` (query)
- `limit` (query)
- `cursor` (query) - The `next_cursor` from a previous page.

Success: `200`

---

## POST /bookings

Scope: `read:bookings (read), write:bookings (create/cancel/reschedule)`

**Create a booking.** Books an appointment. The start is re-checked exactly the way the public booking page re-checks it: the staff member's working hours, the location's hours, existing bookings, classes, rooms, and the location's booking rules (same day, how far ahead, minimum notice). The visit is sized for the staff member doing it (their own duration, waiting period and cleanup time for the service). A taken or closed time returns `409 slot_unavailable`; a broken booking rule returns `422 booking_rule_violation`.

How far ahead is the CLIENT's own window: a business can give clients with a tag (for example VIP) a longer window than its standard Advance Booking. A business can also limit how many upcoming appointments one client may hold at the location; booking one more returns `422 upcoming_limit_reached` (the message says how many). Ask the client to change or cancel one of their appointments instead. `GET /availability` with the same client shows their window in advance.

Without `technician_id`, at a location where every appointment needs a staff member, the first free staff member who performs the service (in the location's booking priority order) is assigned: the same person `GET /availability` named for that slot. At a location that books onto rooms, the appointment is booked onto a room with no staff member (the service must have a room there, else `422 service_not_bookable`). The start must also sit on the location's online booking times (interval between start times, minimize gaps), the same times `GET /availability` lists.

A customer with Can't book online on (`online_booking_blocked` on the contact) is refused with `422 contact_blocked_online`: the business books them itself.

Card on file: by default this endpoint does not apply the business's "Require a card on file to book online" rule, because the key is trusted like the business's own team. Our team can turn it on for a business whose outside AI or bot books for its clients. Then a client who must have a card and has none saved is not booked: you get `200` (not `201`) with `status: "card_required"`, `booked: false`, `message`, `add_card_url` (a secure page where the client saves their card; it is saved, not charged; the link lasts 7 days, `add_card_url_expires_at`) and `contact_id` (the client's record, created if new). It is a normal answer, not an error, so an AI agent's tool passes it on. The time is not held. Send the client that link, and once they have saved the card, send the same booking again (the same Idempotency-Key is fine: this answer is not replayed): it goes through. When the request has no phone or email to find the client by, `add_card_url` is null.

Booking requests: a location can approve online bookings before they are confirmed (Booking rules > Approve online bookings, for every booking or only for chosen services). There, a booking made through the API is a REQUEST, exactly like one made on the booking page: it is created with `approval_status: "pending"`, it holds the time, the business is notified to approve or decline it, and the customer is sent nothing yet (no confirmation, no reminders). When the business approves it, `approval_status` becomes `approved` and the customer gets the normal confirmation; declined, or not answered before its start time, it becomes `declined` / `expired` and is cancelled. Tell your user it is a request the business will confirm, never that it is booked. Read `GET /bookings/{id}` (or listen for the booking webhooks) to follow it. At every other location `approval_status` is null and nothing changes. `503 approval_policy_unavailable` = the setting could not be read; nothing was booked, retry shortly.

`staff_requested` on the created booking is true when you named a `technician_id`, false when the first free staff member was assigned.

Parameters:
- `Idempotency-Key` (header) - A unique key you generate per logical create. Retrying with the same key returns the original result instead of creating a duplicate.


Request body:BookingCreate

Success: `201`

Also `200`: Not booked, a card on file is needed first (only for a business our team turned this on for). Send the client add_card_url, then send the same booking again.

---

## GET /bookings/{id}

Scope: `read:bookings (read), write:bookings (create/cancel/reschedule)`

**Retrieve a booking.** 
Parameters:
- `id` (path) (required)

Success: `200`

---

## POST /bookings/{id}/cancel

Scope: `read:bookings (read), write:bookings (create/cancel/reschedule)`

**Cancel a booking.** Cancels the appointment the same way the dashboard does: it gets the business's Cancelled status, the customer and staff are notified, the calendar event is removed, and automations and webhooks (`booking.cancelled`) fire. Cancelling a booking that is already cancelled changes nothing and returns it.
Money: anything the customer already paid toward the appointment (a deposit) becomes their store credit with the business. When the business's late-cancellation policy applies, the fee is taken from that deposit first (a $100 deposit with a $25 late fee leaves $75 of credit). Nothing is refunded to a card automatically; the business can refund the credit or waive the fee from the dashboard.

Parameters:
- `id` (path) (required)

Request body:
  - `reason`: string - Optional cancellation reason (stored on the booking).

Success: `200`

---

## POST /bookings/cancel-by-phone

Scope: `read:bookings (read), write:bookings (create/cancel/reschedule)`

**Find and cancel a caller's appointment by phone.** Built for phone and voice AI agents (some voice platforms can only send POST). Send the caller's number and what they said: the day, and when they have more than one appointment that day, the time or the service. The server finds that client's upcoming appointments (any stored phone format; everyone with that number) in this key's locations, and cancels ONLY when exactly one appointment fits. Anything else cancels nothing and says why.
Matching: `date` is the calendar day in the appointment location's own timezone. Every filter you send must fit: with `time`, the appointment must start at that minute; with `service`, its services must contain what the caller said (case, accents and punctuation ignored, so "cut in" finds "Cut-In"; words like "my" and "appointment" are skipped, so "my color appointment" finds "Color"). A `time` with no AM/PM between 1:00 and 11:59 ("2:00") matches the morning or the afternoon start, whichever the caller has; if they have both, the answer is `multiple`. No `date` means `date_required`: nothing is cancelled.
`message` is one plain English sentence the agent can read to the caller, for example "You have a Cut-In with Ana on Tuesday, December 22 at 12 PM." `upcoming` always lists the caller's upcoming appointments, soonest first.
`dry_run: true` answers exactly the same without cancelling (result `match` instead of `cancelled`) and needs only `read:bookings`, so the agent can confirm with the caller first, or just list their appointments by sending only `phone`. A real cancel needs `write:bookings` and works exactly like `POST /bookings/{id}/cancel` (Cancelled status, notifications, calendar, `booking.cancelled` webhook, deposit becomes store credit). Calling it again for the same appointment answers `already_cancelled`.

Request body:
  - `phone`: string (required) - The caller's number, any format with the full number (e.g. +16785550123 or 6785550123).
  - `date`: string - The day of the appointment, YYYY-MM-DD, in the location's timezone.
  - `time`: string - Optional start time: with AM/PM (2:30 PM) or 24-hour (14:00). A bare 2:00 matches 2 AM or 2 PM, whichever the caller has.
  - `service`: string - Optional: the service the caller named, as they said it.
  - `dry_run`: boolean - true = find only, cancel nothing.
  - `reason`: string - Optional cancellation reason stored on the booking. Default: Cancelled by phone.

Success: `200`

---

## POST /bookings/{id}/reschedule

Scope: `read:bookings (read), write:bookings (create/cancel/reschedule)`

**Reschedule a booking.** Moves a booking to a new start time (and optionally to another staff member). The new start is re-checked exactly like create: working and location hours, existing bookings, classes, rooms, and the booking rules. When `technician_id` names a different staff member, the visit is re-sized for that person (their own duration, waiting period and cleanup time for each service); each service keeps its quantity, price and room. A cancelled booking cannot be rescheduled (`409 booking_cancelled`); create a new one.

Parameters:
- `id` (path) (required)

Request body:
  - `start`: string (required) - The new start. Use a start from `GET /availability`.
  - `technician_id`: string - Move the booking to this staff member (must perform its services at the location). Omit to keep the current one.

Success: `200`

---

## GET /gift-cards

Scope: `read:giftcards`

**List gift cards.** Gift cards issued at the key's locations (a location-limited key does not see cards of other locations, or cards that belong to no single location). Pass `location_id` to narrow to one of the key's locations, and `owner_contact_id` to list only the cards on one customer's account.

Parameters:
- `location_id` (query) - Restrict to a single location. Must be one the key can access.
- `owner_contact_id` (query) - Only cards that belong to this customer (a contact id from `GET /contacts`).
- `limit` (query)
- `cursor` (query) - The `next_cursor` from a previous page.

Success: `200`

---

## GET /gift-cards/{id}

Scope: `read:giftcards`

**Retrieve a gift card.** A gift card outside the key's locations answers `404`, exactly like one that does not exist (same rule as the list).

Parameters:
- `id` (path) (required)

Success: `200`

---

## GET /packages

Scope: `read:packages`

**List package templates.** 
Parameters:
- `location_id` (query) - Restrict to a single location. Must be one the key can access.

Success: `200`

---

## GET /memberships

Scope: `read:memberships`

**List membership plans.** 
Parameters:
- `location_id` (query) - Restrict to a single location. Must be one the key can access.

Success: `200`

---

## GET /contacts/{id}/memberships

Scope: `read:memberships`

**List a contact's memberships.** The memberships a contact holds (as primary member or family member), with status and remaining credits. A location-limited key sees only memberships whose home location is one of its locations.

Parameters:
- `id` (path) (required)

Success: `200`

---

## GET /contacts/{id}/reward-points

Scope: `read:loyalty`

**Retrieve a contact's reward points.** The contact's reward points balance at each of the key's locations (points are kept per location), and whether the business runs the reward points program there. A location with no points for this contact answers `balance: 0`. A location-limited key sees only its own locations. Pass `include=history` to also get the latest 50 points changes (earned, spent, given back, adjusted), newest first. A contact that is not in the key's company answers `404`.

Parameters:
- `id` (path) (required)
- `include` (query) - `history` adds the latest 50 points changes at the key's locations.

Success: `200`

---

## GET /reviews

Scope: `read:reviews`

**List published reviews.** The business's own customer reviews that are published (the same reviews its booking page shows), newest first. Private feedback and hidden reviews are never returned. The reviewer is shown as first name and last initial ("Shev S."): no contact id, full name, email or phone is ever sent. A location-limited key sees only reviews of its own locations. Pass `location_id` to narrow to one of the key's locations, and `technician_id` for the reviews of one staff member.

Parameters:
- `location_id` (query) - Restrict to a single location. Must be one the key can access.
- `technician_id` (query) - Only reviews of this staff member.
- `limit` (query)
- `cursor` (query) - The `next_cursor` from a previous page.

Success: `200`

---

## POST /members/resolve

Scope: `checkin:members (resolve/check-in), read:memberships (visit history)`

**Resolve a member (code, fob, or device) and check eligibility.** Given a credential (a member code or an RFID fob/card UID) and a location, returns the matching membership and whether the member is currently eligible to check in. Use this from a kiosk, turnstile, or a biometric device (map a face/fingerprint to the member's code, then call this) to decide whether to let someone in, without recording a visit. The answer runs every rule `POST /members/check-in` runs (membership active, facility plan, blackout window, location covered, home-location-only, the location's check-in blocks, credits, and the currency rule), so `valid_for_checkin: true` means the check-in will be accepted.

Request body:
  - `identifier`: string (required) - The member's code or fob/card UID.
  - `location_id`: string (required)

Success: `200`

---

## POST /members/check-in

Scope: `checkin:members (resolve/check-in), read:memberships (visit history)`

**Check a member in (records a visit).** Records a facility check-in for a member. Provide either an `identifier` (member code or fob UID, which is resolved for you) or an explicit `membership_id` + `contact_id`. Enforces the same rules as the dashboard: membership active, plan allows facility access, the location is covered, cross-location rules, and available credits. Send an `Idempotency-Key` so a retry or a double-scan does not log two visits.

Parameters:
- `Idempotency-Key` (header) - A unique key you generate per logical create. Retrying with the same key returns the original result instead of creating a duplicate.


Request body:
  - `location_id`: string (required)
  - `identifier`: string - Member code or fob UID (resolve for me).
  - `membership_id`: string
  - `contact_id`: string
  - `method`: string - How the member was identified.

Success: `201`

---

## GET /members/{id}/visits

Scope: `checkin:members (resolve/check-in), read:memberships (visit history)`

**List a membership's check-ins.** A location-limited key sees only memberships whose home location is one of its locations (another answers `404`), and only the check-ins made at its locations.

Parameters:
- `id` (path) (required)
- `limit` (query)

Success: `200`

---

## GET /classes

Scope: `read:classes (read), write:classes (book/cancel/check-in)`

**List classes (the timetable).** Group classes scheduled in a window (default: the next 7 days, at most 31). Each row carries how many spots are booked and how many are left. Only gyms and studios run classes; other businesses get an empty list.

Parameters:
- `location_id` (query) - Restrict to a single location. Must be one the key can access.
- `from` (query) - Window start (ISO 8601). Defaults to now.
- `to` (query) - Window end (ISO 8601). Defaults to from + 7 days; at most 31 days after from.
- `service_id` (query) - Only classes of this service.
- `limit` (query)
- `cursor` (query) - The `next_cursor` from a previous page.

Success: `200`

---

## GET /classes/{id}

Scope: `read:classes (read), write:classes (book/cancel/check-in)`

**Retrieve a class with its roster.** 
Parameters:
- `id` (path) (required)

Success: `200`

---

## POST /classes/{id}/book

Scope: `read:classes (read), write:classes (book/cancel/check-in)`

**Book a contact into a class.** Reserves a spot on the roster. Nothing is charged: the spot records what will cover it at check-in (`membership`, `package`, `free_class`) or `none`. The class rules apply: capacity (409 `class_full`), signup cutoff / max per day / first-timers only (422 `booking_rule`), and, when the service requires a membership or package, entitlement (422 `entitlement_required`) unless `allow_without_entitlement` is true (a staff-style booking the desk charges at checkout). Send an `Idempotency-Key`.

`attendance_mode: "livestream"` books a live-stream spot instead of an in-person one (the class must have a live stream; it has its own limit, 409 `livestream_full`). `guests` books extra spots for friends in the same step as the contact's own spot, all of them or none (409 `not_enough_spots` when fewer spots are left than the party needs; the message says how many). Guest spots show on the roster with `is_extra_spot: true` and the friend's `guest_name`. A live-stream spot is for one person (400 `livestream_no_guests`).

Parameters:
- `id` (path) (required)
- `Idempotency-Key` (header) - A unique key you generate per logical create. Retrying with the same key returns the original result instead of creating a duplicate.


Request body:
  - `contact_id`: string (required)
  - `allow_without_entitlement`: boolean - Book even when no membership or package covers the class (charge at checkout).
  - `attendance_mode`: string - In person (default) or on the class's live stream.
  - `guests`: object - Extra spots the contact holds for friends (in person only).

Success: `201`

---

## POST /classes/{id}/cancel

Scope: `read:classes (read), write:classes (book/cancel/check-in)`

**Cancel a contact's spot.** Releases the contact's spot. Inside the location's cancellation window it is a late cancel (`late: true`) that still consumes the covering credit unless `excuse` is true. A freed spot is offered to the waitlist automatically.

Parameters:
- `id` (path) (required)

Request body:
  - `contact_id`: string (required)
  - `reason`: string
  - `excuse`: boolean - Return the credit even on a late cancel.

Success: `200`

---

## POST /classes/{id}/check-in

Scope: `read:classes (read), write:classes (book/cancel/check-in)`

**Check a booked contact in.** Marks the contact's spot checked in and consumes what covers it (a membership visit or a package credit). Honors the location's member check-in alert blocks (422 `checkin_blocked` with `reasons`; a manager overrides at the desk). Send an `Idempotency-Key`.

Parameters:
- `id` (path) (required)
- `Idempotency-Key` (header) - A unique key you generate per logical create. Retrying with the same key returns the original result instead of creating a duplicate.


Request body:
  - `contact_id`: string (required)

Success: `201`

---

## GET /waitlist

Scope: `read:waitlist (read), write:waitlist (add/cancel)`

**List waitlist entries.** The appointment waitlist at the key's locations, newest first. Filter by customer (`contact_id`), service, location or status. `status=open` returns the entries still waiting (`active`, plus `offered`: an opening was sent to them and they have not answered yet).

Parameters:
- `location_id` (query) - Restrict to a single location. Must be one the key can access.
- `contact_id` (query) - Only this customer's entries.
- `service_id` (query) - Only entries for this service (the entry's first service).
- `status` (query) - `open` (still waiting) or one exact status.
- `limit` (query)
- `cursor` (query) - The `next_cursor` from a previous page.

Success: `200`

---

## POST /waitlist

Scope: `read:waitlist (read), write:waitlist (add/cancel)`

**Add a customer to the waitlist.** When the day (or time) a customer wants is full, put them on the location's appointment waitlist instead. The moment a matching opening appears, Booking Pro texts them a one-tap link to take it, or books it for them when you send `auto_book_ok: true` and the location allows automatic booking. The entry is the same one the booking page's "Join the waitlist" creates.

Name the customer with `contact_id`, or send their `phone` (plus `first_name` / `last_name` / `email` if you have them): an existing contact with that phone is used as it is, otherwise a new contact is created, exactly like `POST /contacts`.

The customer is told they will get a text, so the location must be able to text waitlist customers: when the waitlist is off there, or it has no texting number, or automatic waitlist messages are off, nothing is added and you get `409 waitlist_unavailable` with `error.reasons`. A customer the business blocked from booking online (`online_booking_blocked`) is refused with `422 contact_blocked_online`. Without `date_to` the window is the one day `date_from`; without times it is the whole day (the waitlist only ever offers times the business is open).

Parameters:
- `Idempotency-Key` (header) - A unique key you generate per logical create. Retrying with the same key returns the original result instead of creating a duplicate.


Request body:WaitlistCreate

Success: `201`

---

## POST /waitlist/{id}/cancel

Scope: `read:waitlist (read), write:waitlist (add/cancel)`

**Take a customer off the waitlist.** Ends a waiting entry (`active` or `offered`). An opening already sent to the customer is withdrawn, so its link can no longer book them. By default the entry is recorded as cancelled by the customer; send `cancelled_by: "business"` when the business removed them. `notify: true` texts the customer that their waitlist ended. An entry that is no longer waiting answers `409 waitlist_entry_not_active`.

Parameters:
- `id` (path) (required)

Request body:
  - `cancelled_by`: string
  - `notify`: boolean - Text the customer that their waitlist ended.
  - `reason`: string - Stored on the entry for the business.

Success: `200`

---

## GET /lead-statuses

Scope: `read:leads (read), write:leads (add/update/notes)`

**List lead statuses.** Each location has its own lead statuses (the business can rename them and add its own). This lists them per location, in order, with the `key` you send as `status` and whether a key may set it (`settable`). Statuses whose `state` is `won` (Booked, Purchased) are never settable: they come from real bookings and sales.

Parameters:
- `location_id` (query) - Restrict to a single location. Must be one the key can access.

Success: `200`

---

## GET /leads

Scope: `read:leads (read), write:leads (add/update/notes)`

**List leads.** The leads at the key's locations (the business's Growth list: everyone who reached out to a location and has not booked or bought, plus the ones who did, which are `won`), most recently changed first. Filter by location, status, state, "needs a reply" or customer. To keep your own system in step, page through `updated_since=<the time your previous sync started>`.

Parameters:
- `location_id` (query) - Restrict to a single location. Must be one the key can access.
- `status` (query) - One or more status keys, separated by commas (`new,warm`). See `GET /lead-statuses`.
- `state` (query) - `open` (still being worked), `won` (became a customer) or `lost` (not interested).
- `needs_reply` (query) - `true`: only leads who wrote or called and nobody answered yet. `false`: the others.
- `updated_since` (query) - Only leads changed after this time (ISO 8601).
- `contact_id` (query) - Only this customer's leads (one per location at most).
- `limit` (query)
- `cursor` (query) - The `next_cursor` from a previous page.

Success: `200`

---

## POST /leads

Scope: `read:leads (read), write:leads (add/update/notes)`

**Add a lead.** Adds a person to a location's leads. Name the person with `contact_id`, or send their `phone` and/or `email` (plus `first_name` / `last_name`): an existing contact with that phone or email is used, otherwise a new contact is created, exactly like `POST /contacts`. `location_id` is required unless the key is limited to one location.

A person has at most one open lead per location, so this never makes a duplicate. `result` says what happened: `created` (201, a new lead), `reopened` (201, a Not interested lead came back in the status you asked, with its history; `previous_status` says where it was), `existing` (200, they already have an open lead there: it is returned unchanged, use `PATCH /leads/{id}` to change it) or `kept` (200, they already became a customer there, or texted STOP: the lead is returned unchanged, because what really happened wins). The other fields (owner, follow-up, value, campaign, note) apply to a created or reopened lead only; with `existing` or `kept` the answer lists the ones you sent in `ignored_fields`. A refused request saves nothing, not even the person. When the phone or email matched someone the business already has and the key lacks `read:contacts`, `contact` holds only their `id`; without `read:leads`, an existing lead comes back with only its id, location, contact, status and dates (no timeline, notes, messages, owner or value).

A new or reopened lead fires the `lead.created` / `lead.stage_changed` webhooks and the business's own lead automations, like a lead from any other channel. Send an `Idempotency-Key` so a retry never adds twice.

Parameters:
- `Idempotency-Key` (header) - A unique key you generate per logical create. Retrying with the same key returns the original result instead of creating a duplicate.


Request body:LeadCreate

Success: `201`

Also `200`: `existing` or `kept`: the person already had a lead there; it is returned unchanged.

---

## GET /leads/{id}

Scope: `read:leads (read), write:leads (add/update/notes)`

**Retrieve a lead.** One lead with its timeline (newest first, the latest 200 entries): every status change, owner change, follow-up, note, message and answer, and who did it (`by.type`: `person`, `system` or `api`).

Parameters:
- `id` (path) (required)

Success: `200`

---

## PATCH /leads/{id}

Scope: `read:leads (read), write:leads (add/update/notes)`

**Update a lead.** Change a lead's status, owner, follow-up, estimated value or campaign. Send only the fields you change; everything in one request is saved together or not at all. A key may move a lead between the working statuses and to a `lost` status (Not interested); it may never set a `won` status (Booked, Purchased), and it may not move a lead that already became a customer (`409 lead_converted`): those follow real bookings and sales. A status change fires the `lead.stage_changed` webhook and the business's lead automations. The answer is the lead as `GET /leads/{id}` returns it, plus `changed` (what was written; a status, owner or value that was already set is not a change).

Parameters:
- `id` (path) (required)

Request body:LeadUpdate

Success: `200`

---

## POST /leads/{id}/notes

Scope: `read:leads (read), write:leads (add/update/notes)`

**Add a note to a lead.** Adds a note to the lead. It is also saved on the customer's profile as a Sales note, the same as a note the team writes on a lead. `author_name` is the name shown on it (defaults to your API key's name). Send an `Idempotency-Key` so a retry never adds the note twice.

Parameters:
- `id` (path) (required)
- `Idempotency-Key` (header) - A unique key you generate per logical create. Retrying with the same key returns the original result instead of creating a duplicate.


Request body:
  - `note`: string (required)
  - `author_name`: string - Shown as the note's author. Defaults to the API key's name.

Success: `201`

---

## GET /webhooks

Scope: `read:webhooks (read), write:webhooks (create/delete/rotate secret)`

**List webhook endpoints.** Returns the webhook endpoints registered for your account. The signing secret is never returned here; it is shown only once, when the endpoint is created (or its secret rotated). A location-limited key sees and manages only endpoints limited to its own locations (never an all-locations endpoint); any other endpoint answers `404` to it on every webhook route.

Success: `200`

---

## POST /webhooks

Scope: `read:webhooks (read), write:webhooks (create/delete/rotate secret)`

**Register a webhook endpoint.** Register an https URL to receive events. Booking Pro POSTs a JSON body for each subscribed event, signed with HMAC-SHA256 in the `X-BookingPro-Signature` header (`sha256=<hex>`) using the `secret` returned here. Verify every delivery by recomputing the HMAC of the raw request body with that secret. Each delivery also carries a unique `X-BookingPro-Event-Id` you can use to deduplicate. The `secret` is shown ONLY in this response. Subscribe to specific event types, or `"*"` for all. Send an `Idempotency-Key` so a retried create does not register twice. The body of every delivery is a `WebhookEvent`; payment events carry `amount_cents`, `tip_cents` and their `currency` (uppercase ISO 4217).

Parameters:
- `Idempotency-Key` (header) - A unique key you generate per logical create. Retrying with the same key returns the original result instead of creating a duplicate.


Request body:
  - `url`: string (required) - An https:// URL that will receive POSTed events.
  - `event_types`: array (required) - Events to receive, or ["*"] for all.
  - `description`: string

Success: `201`

---

## GET /webhooks/{id}

Scope: `read:webhooks (read), write:webhooks (create/delete/rotate secret)`

**Get a webhook endpoint.** 
Parameters:
- `id` (path) (required)

Success: `200`

---

## DELETE /webhooks/{id}

Scope: `read:webhooks (read), write:webhooks (create/delete/rotate secret)`

**Delete a webhook endpoint.** Permanently removes the endpoint. Pending deliveries to it are dropped.

Parameters:
- `id` (path) (required)

Success: `200`

---

## POST /webhooks/{id}/rotate-secret

Scope: `read:webhooks (read), write:webhooks (create/delete/rotate secret)`

**Rotate a webhook's signing secret.** Generates a new signing secret and returns it ONCE. Update your receiver to verify with the new secret. The old secret stops working immediately.

Parameters:
- `id` (path) (required)

Success: `200`

---

## GET /webhooks/{id}/deliveries

Scope: `read:webhooks (read), write:webhooks (create/delete/rotate secret)`

**List recent deliveries for a webhook.** The delivery log for an endpoint: one row per event sent to it, with the delivery status, attempt count, last HTTP response status, and any error. Use it to debug a receiver that is not acknowledging events.

Parameters:
- `id` (path) (required)
- `limit` (query)

Success: `200`

---

