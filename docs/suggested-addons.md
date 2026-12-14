# Suggested add-ons

Set which services and products a location suggests with a service, online, at the front desk and at checkout.

## What a suggested add-on is

A business can suggest extras with a service: a scalp massage with every haircut, a
deep-conditioning treatment with a color, a shampoo with a blowout. When a client books
that service online or in the customer portal, when the front desk books it, and at
checkout, the suggestions are offered next to it with one tap, optionally at a special
add-on price. In the dashboard this is Catalog > a service > Suggested add-ons.

Each location has its own list for each service, so a location only ever suggests what
it offers. A client is shown at most 4 suggestions per service.

## Reading the list

`GET /services` and `GET /services/{id}` return `suggested_addons` on every service
(needs `read:catalog`):

```json
"suggested_addons": [
  { "type": "service", "id": "svc_...", "name": "Scalp massage", "special_price_cents": 1500 },
  { "type": "product", "id": "prd_...", "name": "Repair shampoo", "special_price_cents": null }
]
```

`special_price_cents` is the price when taken with the service, in minor units of the
location's `currency`; `null` means its normal price.

## Setting the list

`PUT /services/{id}/suggested-addons` replaces one location's list (needs
`write:catalog`). Send the whole list, in the order to show it. An empty list removes
every suggestion.

```bash
curl -X PUT "https://api.bookingpro.ai/api/v1/services/svc_.../suggested-addons?location_id=loc_..." \
  -H "Authorization: Bearer bp_sk_live_..." \
  -H "Idempotency-Key: 2c7e9a..." \
  -H "Content-Type: application/json" \
  -d '{
    "addons": [
      { "type": "service", "id": "svc_...", "special_price_cents": 1500 },
      { "type": "product", "id": "prd_..." }
    ]
  }'
```

The answer is the list as it is now saved, in the same shape `GET /services` returns:

```json
{
  "service_id": "svc_...",
  "location_id": "loc_...",
  "currency": "USD",
  "suggested_addons": [
    { "type": "service", "id": "svc_...", "name": "Scalp massage", "special_price_cents": 1500 },
    { "type": "product", "id": "prd_...", "name": "Repair shampoo", "special_price_cents": null }
  ]
}
```

## The rules

- **The location.** Pass `location_id`. You can leave it out when the service belongs to
  one location, or when your key reaches only one location. It must be one of your key's
  locations (`403 location_out_of_scope`).
- **What can be suggested.** An add-on service must be an active appointment service
  offered at that location (a class is booked on the class schedule, never as an
  add-on). An add-on product must be an active retail product sold at that location.
  Anything else is `422 addon_not_offered`, with `param` naming the item
  (`addons[1].id`).
- **At most 4**, each once, and never the service itself (`too_many_addons`,
  `duplicate_addon`, `invalid_addon`).
- **All or nothing.** A refused request changes nothing: the list stays as it was.
- **Safe to repeat.** Sending the same list again changes nothing, and an
  `Idempotency-Key` replays the first answer.
- **Several locations.** The same service at two locations has two ids (one per
  location, from `GET /services?location_id=...`); set each location's list with that
  location's ids.
