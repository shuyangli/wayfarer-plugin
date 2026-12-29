---
name: trip-planning
description: Plan and track group trips in Wayfarer. Use when the user asks about their upcoming travel, wants to add or change a flight, stay, meal or activity, invite people to a trip, find what still needs booking, or split trip costs.
---

# Trip planning with Wayfarer

Wayfarer holds the user's trips, the bookings and plans in them, the people on
them, and what each person paid.

## Find the right trip first

- "What's coming up?" → `list_timeline`. It covers bookings in and out of trips.
- A named trip → `list_trips`, then `get_trip`. Check `filter="past"` before
  saying a trip does not exist.
- "What isn't booked?" → `list_itinerary_items` with `status="planned"` for one
  trip. `get_timeline_readiness` finds missing transport and stays, for journeys
  in the next two weeks only.

If two trips could match, ask which one.

## Add or change a booking

1. Use "booked" only for something the user has a booking for. Use "planned" for
   an idea, a hold or something still to book.
2. Give times in the local time of the place, with its time zone.
3. Put a booking on the people it is for. Ask if that is unclear.
4. Say what was added, with its day and local time.

Never invent a confirmation number, flight number or price. Leave it out and say
it is missing.

## Split costs

- `add_trip_expense` splits evenly between everyone unless `shares` says otherwise.
- `get_trip_balances` says who owes whom. Report its numbers; do not work them
  out again.
- `record_trip_payment` notes a payment that already happened. Nothing here moves
  money or buys travel. If the user asks for that, say so.

## Before something reaches other people

Show the user what will be sent, and to whom, before inviting people, sending a
friend request or a reminder, or making a link. Ask before deleting anything.
