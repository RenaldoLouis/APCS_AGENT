# Seat assignment list versus exported image — 8 November 2026

Read-only production reconciliation of `apcs-profile`, event `APCS2026`, completed **8 November 2026, 22:50 WIB**. All eight generated competition sessions were checked. No provider API, payment status, capacity, booking, seat, ownership, email or deployment was changed. Results are independent server-read snapshots and can change after this audit; they do not prove whether an unresolved provider invoice has been paid or canceled.

## Result

**0 paid tickets currently need numbered-seat assignment.** The 189 paid bookings contain 343 competition tickets. All 343 have saved assigned-seat IDs and matching counts of distinct currently occupied chair labels belonging to their bookings. No paid booking has a count mismatch, and no occupied chair is linked to a booking outside the loaded session booking set. This was a count/booking-link check, not a full canonical-ownership, physical-layout or per-tier integrity audit.

The existing image calculation produces **30** amber unassigned symbols across the same sessions:

| Venue | Date | Stored session | Paid seats still needed (table) | Image Presto | Image Allegro | Image total |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Behring Theatre | 2026-11-14 | 11:05-13:20 | 0 | 1 | 0 | 1 |
| Behring Theatre | 2026-11-14 | 15:35-17:35 | 0 | 4 | 7 | 11 |
| Behring Theatre | 2026-11-14 | 19:40-21:20 | 0 | 0 | 0 | 0 |
| Behring Theatre | 2026-11-15 | 11:35-14:20 | 0 | 2 | 2 | 4 |
| Behring Theatre | 2026-11-15 | 16:05-17:40 | 0 | 0 | 8 | 8 |
| Titan Theatre | 2026-11-14 | 13:35-15:25 | 0 | 0 | 0 | 0 |
| Titan Theatre | 2026-11-14 | 18:30-20:25 | 0 | 0 | 1 | 1 |
| Titan Theatre | 2026-11-15 | 10:20-12:15 | 0 | 4 | 1 | 5 |
| **Total** | | | **0** | **11** | **19** | **30** |

## Why the displays differ

`buildSeatAssignmentRows` in `apcs_web/src/utils/seatOccupancyLookup.js` counts paid competition ticket quantities minus the saved booking's `selectedSeatIds.length`, per booking, and includes only positive deficits. This is actionable paid-booking assignment work.

`getUnassignedReservations` in `apcs_web/src/utils/seatMapSnapshot.js` subtracts distinct `booked`/`reserved`/`locked` chair labels from `ticketCapacity.reservedByTier`, per tier, clamped at zero. This measures reserved/held capacity without a currently occupied chair, including unpaid or unresolved reservations. The image's **Seats awaiting assignment** label therefore describes a broader population than the table. It cannot identify how many paid customers need seats.

The actual difference reconciles as:

- **24 tickets** across 17 failed checkouts with `checkoutFailure.cleanupStatus: awaiting_cancellation` and held quota; these have no occupied chairs and remain in the standard capacity bootstrap predicate.
- **1 pending ticket without a chair**, in Titan Theatre on 15 November, 10:20–12:15. Other pending bookings have their chairs and do not contribute to the amber difference.
- **5 additional retained counter slots** beyond the standard paid/pending/unresolved-failed bootstrap: Behring Theatre on 14 November, 11:05–13:20 has one extra Presto slot; 15:35–17:35 has two extra Presto and two extra Allegro slots. The same sessions contain unresolved expired reservations matching those quantities: the first has no expiry-cancellation result, and the afternoon has failed cancellation results. This is consistent with retained expired-booking capacity, but the aggregate counter does not itself provide a definitive per-booking release ledger. These five slots need provider/account and booking-state reconciliation before any release decision.

All paid saved-assignment counts match occupied chair counts. Therefore stale paid seat IDs do not explain the observed current discrepancy. Both calculations were run against the same read data, so different export times are unnecessary to reproduce this discrepancy. An older downloaded PNG may additionally differ because it is a historical snapshot.

## Reproduction and verification

A temporary Node harness loaded the actual frontend calculation modules, then evaluated three paid tickets with one assigned chair and two pending tickets without chairs. It produced `table: 2`, `image: 4`; an equality assertion failed with `2 !== 4`. The same actual functions were then evaluated over session-scoped production REST reads of existing event, booking, seat and capacity documents. Reads were authenticated using the existing backend service account without printing credentials; no application dependencies or packages were installed.

No application fix is included in this audit. The paid-only list is correct for current assignment work. The image's broad label needs clearer distinction between paid tickets needing assignment and unpaid/unresolved held capacity if the displays are expected to reconcile visually. Sale capacity must continue accounting for unresolved holds independently of the paid work list.

Self-review: production reads were scoped to this event and its exact configured/generated competition sessions; only existing calculation functions were used; all session totals and the status/counter breakdown sum to 30. No application declarations or conditional branches were edited. No browser, start/build, commit or push was used.
