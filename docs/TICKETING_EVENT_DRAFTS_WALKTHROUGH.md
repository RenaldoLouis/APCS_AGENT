# Ticketing event drafts

Step 5 adds a private setup screen in **Admin Dashboard → Ticketing System → Ticket Settings → Event drafts**.

## API contract

The authenticated, whitelist-protected endpoints are relative to `/api/v1/apcs/ticket-event-drafts`.

- `GET /` returns a page of draft summaries and an optional `nextCursor`. Send that value as `cursor` to continue.
- `GET /:eventId` returns the draft and its setup checklist.
- `POST /` creates a draft from `eventId`, `title`, `preset` and optional `sourceEventId`. Presets are `competition` and `general_admission`. A conflicting ID returns 409.
- `PUT /:eventId` saves editable `settings` with the draft's current `revision`. A stale revision returns 409. Invalid data returns 400. Incomplete but valid setup can be saved. The checklist identifies fields still needed for the next milestone.

## Operator walkthrough

1. Create a unique test competition draft from the preset, or enter a known event ID to copy its reusable venue and tier settings. Check copied venue rows and prices. Sale dates, sessions, assignments, seats, payments and bookings begin empty.
2. Configure the event title, sale dates in Jakarta time, venue and numbered seating blueprint, ticket tiers and per-venue prices, optional eligibility days and buyer copy. Save and reopen.
3. Create a general-admission draft. Enter a venue, admission cap, ticket price and sale dates. Check that it has no numbered seats or winner eligibility. Save and reopen.
4. Open a draft in two admin tabs. Save one tab, then save from the other and verify the stale revision is rejected. Check that duplicate event IDs are rejected.
5. Check that the existing registration event, public ticket link and past bookings still behave as before. Draft completeness is a setup check. The sales switch and checkout integrations are later milestones.
