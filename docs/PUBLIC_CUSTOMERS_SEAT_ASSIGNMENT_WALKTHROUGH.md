# Public Customers — Seat Tier Assignment Walkthrough

## Filter orchestra-only bookings

1. In **Public Customers**, select an event with an online orchestra booking, an imported orchestra booking, and a performance booking with orchestra places. Select **Orchestra Only** and verify that both direct orchestra bookings appear and the performance booking is excluded. Check that any Masterclass and documentation-only rows are also excluded.
2. Select **Paid** and confirm that pending orchestra bookings are hidden. Search for one of the paid orchestra buyers by name or booking ID. Check that a search with no matches shows the filter-specific empty message.
3. Clear search and select **All Booking Types** to see the other booking types again. Check that changing the booking type returns to page one, Refresh preserves the selection, and switching events restores **All Booking Types**.

**Local release check:** Repeat with a pending test invoice, select **Leave the Paper.id invoice untouched**, and confirm. Verify the hold is released, the invoice is still present in Paper.id, and **Delete** displays the late-payment warning.
## Cancel a pending hold and delete the booking

1. In a test event, create an unpaid Paper.id booking and wait for its invoice link. Use **Public Customers** to find its row by booking ID with the **Pending** filter selected. Repeat with a capacity-only booking and one with selected chairs.
2. While the 30-minute hold is active, choose **Cancel Hold**, optionally enter a note and confirm **Cancel and Release Hold**.
3. Verify the filter switches to **Expired**, the row offers **Delete**, and **Order Details** shows **Canceled by staff**. Refresh Seat Occupancy for the same session and verify that the booking's capacity and any selected chairs are available.
4. Choose **Delete** and confirm. Refresh Public Customers and verify that the booking is gone and that the released inventory is still available.
5. Check that a paid row and a pending Paper.id row without a saved invoice do not offer **Cancel Hold**. If Paper.id rejects cancellation, confirm that inventory stays held and the row offers no **Delete** action.

## Release a failed checkout hold

1. Choose the event in **Public Customers**, set payment status to **Failed** and select **All Seat Assignments**. Search for a test checkout that holds capacity without any selected chairs. Confirm **Release Hold** appears and **Delete** is absent.
2. Open **Release Hold**. With no saved Paper.id invoice ID, confirm the submit button stays disabled until you select a reason and confirm the provider check. Cancel and reopen to verify that both inputs reset. For a booking with a saved invoice ID, verify the dialog explains that APCS must confirm cancellation.
3. For a test checkout verified in Paper.id, select the applicable reason, add a note if needed and confirm. Check that **Order Details** shows the release audit, **Release Hold** disappears and **Delete** appears if reconciliation is complete. The booking should still match the **Failed** filter.
4. In **Seat Occupancy → View Layout**, refresh the same session. Confirm booked/held drops by the released quantity, availability rises by the same amount and blocked chairs stay blocked. Check that paid and fully reconciled failed rows never show **Release Hold**.

## Venue reference image above the picker

Added 26 October 2026. Owner manual acceptance:

1. Select the event, expand an eligible paid booking and open **Assign Missing Seats**. Confirm **Venue Map** and that booking venue's uploaded image appear above the selectable seats. Compare with the same venue on the public booking page: the drawing should match.
2. Repeat for another venue. Confirm its own image/label appears, the full image is visible with its aspect ratio preserved, and the interactive picker still retains stage, tier headers, seat numbers, aisles and existing occupied-seat restrictions.
3. Use a test venue without a configured image: no image section should appear, and the picker should work as before. Switch the selected event and reopen a booking; a previous event's illustration must not appear. Refresh customer data after a venue image update to load its new URL.
4. For an approved test booking, select the usual required missing quantity and save using the existing workflow. The image must not select seats, change counts or affect the assignment payload. It is a static reference, so use the picker to check current availability.

Source review confirms the image uses the existing event read and exact booking venue, without new queries or assignment changes. Browser rendering and real saving remain manual acceptance.

Updated 14 October 2026. The assignment map labels ticket sections so staff can match numbered seats to purchased tiers.

## Owner browser acceptance

Use an appropriate local/test booking for any save check.

1. In **Ticketing System → Public Customers**, select the booking's event. Expand a paid numbered booking that needs seats and choose **Assign Missing Seats**.
2. Confirm there is one stage and the map shows **Presto section** above the gold Presto seats and **Allegro section** above the blue Allegro seats. Compare the boundaries with the venue's saved seat configuration. Headers appear once per section and use the fetched seats' `areaType`; neither A–D/E–H nor any other row range is hardcoded. If the session has historical Lento seats, check their purple section as well. A missing tier should not produce an empty section.
3. Hover seats in both sections, including occupied seats. The tooltip should show the seat label, section name and existing availability/customer information. Booked, reserved and locked seats keep their status colors and cannot be selected.
4. For a booking with two Presto and two Allegro tickets and no assigned seats, select two available seats in each section. Confirm the dark selected seats retain their section color in the number/border, the total reaches four and an additional seat cannot be selected. Deselect and reselect one seat to check the count. Save once, review the refreshed labels/count and use the existing resend action only if an email is intended.
5. For a partially assigned booking, retain its existing seats and select only the remaining purchased quantities by tier. The note shows the full purchase; the required selection count shows the missing total. Server validation counts existing and new seats together and remains authoritative if the purchase tier or availability does not match.
6. Repeat the display checks for each venue, including the layout with a center aisle. Row labels, seat numbers, aisle spacing and horizontal scrolling should remain usable. Verify an unpaid or free-seating booking has no numbered assignment action and a fully assigned booking has no missing-seat action.
7. Open existing customer seat-selection or Seat Occupancy maps. Their existing labels, presentation and behavior should remain as before; the optional row-header renderer is enabled only in the Public Customers assignment dialog.

## Verified in source

- Seat data follows the existing event/venue/session-scoped read into the layout. Only transient `areaType`, seat color and tooltip/header presentation are added; there is no extra query or saved field.
- `CustomSeatPicker` retains its selection/read-only/locked-seat handlers, reserved disabling and status-color priority. An optional `renderRowHeader` inserts a section label before its first row without adding another stage or changing seat order.
- Saving still sends `{ bookingId, seatIds }` to the existing authenticated assignment endpoint. Its backend transaction continues checking paid state, combined tier quantities, venue/session, availability and physical ownership.
- Changed-file ESLint: **zero errors, two existing warnings** in Public Customers (unused `orderBy`, `fetchCustomers` effect dependency). The running frontend compiler reports warnings with **no compile errors**.
- Standards/spec/hygiene and conditional-branch self-review passed. No declarations were removed. No browser was opened; rendered layout and save/email acceptance remain owner checks.

See [seat booking architecture](SEAT_BOOKING_FLOW.md#2026-10-14--ticket-tiers-visible-during-staff-seat-assignment) and [staff guide](TICKETING_SYSTEM_GUIDE.md#2026-10-14--identify-presto-and-allegro-when-assigning-seats).

## Filter buyers needing seat assignment

Added 25 October 2026. Owner browser acceptance:

1. Select an event and choose **Needs seat assignment** from **All Seat Assignments**. Every result should have the existing gold missing-seat badge, including partially assigned paid bookings.
2. Confirm fully assigned, unpaid, free-seating, Masterclass-only and documentation-only purchases are excluded. Mixed competition/Masterclass purchases count only competition tickets.
3. Search for a matching name/email; clear the search. Paid retains matches; Pending or Expired shows the no-match message. Restore All Payment Statuses.
4. From a later page if available, change the seat filter and confirm page one. All Seat Assignments restores rows hidden by this filter.
5. Refresh retains filters. Switching events resets search, both filters and pagination. The gold event-wide count stays independent of display filters.
6. For a local/test booking, use the existing assignment workflow above. After all seats are assigned and the list refreshes, it should disappear from the filtered results. Filtering itself must not assign seats or send email.


## Edit staff-assigned seats

Updated 9 November: **Edit Seats** remains beside **Upgrade Seat**. Same-tier editing now protects buyer-selected chairs individually in mixed bookings.

Added 7 November 2026. Release frontend/backend together and restart the backend normally before testing. Use local/test paid competition bookings; these steps are owner browser acceptance, not previously executed browser checks.

1. Expand a paid booking without any seat-selection add-on and with assigned chairs. Confirm **Edit Seats** and **Upgrade Seat** both appear. For an empty assignment, only **Assign Missing Seats** appears. For a partial assignment, both actions appear.
2. Open Edit Seats. Confirm the existing chairs are selected, the current labels and unchanged assigned count are shown, the venue image/tier headings still appear, and **Save Seat Changes** is disabled until a chair changes.
3. Deselect one current Presto chair and select an available Presto replacement. Save. Confirm the new labels appear in Public Customers and Seat Occupancy, the removed chair becomes available, and retained chairs remain booked. The missing-seat count must stay the same for a partial booking.
4. With a booking containing multiple assigned tiers, try replacing a Presto chair with an Allegro chair. The server must reject the tier-count change without releasing any originals. Reopen/refesh and try valid replacements in both tiers.
5. Confirm booked, locked, reserved and blocked chairs belonging to other bookings cannot be selected. If another staff member books the desired replacement or changes the original assignment after opening, Save must reject and leave the persisted chairs intact. Close and refresh before retrying, including after a network error or uncertain acknowledgement.
6. Cancel a draft and confirm no seats change. Open then cancel while the map is loading; switching events or reopening another booking must not show a stale map. During Save, picker changes, dialog close/cancel and event selection must be disabled.
7. Verify **Edit Seats** is absent for pending/failed/expired, documentation-only, free-seating/orchestra and Masterclass-only records, and for bookings with only buyer-selected chairs. In a mixed booking with `seat_selection_performer` or legacy `seat_selection`, verify the staff-assigned chair can move while the buyer-selected chair stays selected and disabled. A direct authenticated attempt to move the buyer-selected chair must reject. Unrelated merchandise does not confer seat selection.
8. Saving must not send an email or reset historical email status. No resend is required for this internal workflow; the separate general Resend Email action remains independent and previous emails remain unchanged. Payment, invoice, ticket quantities/prices, orchestra allocations and redemption history must remain unchanged.
9. Complete a partial booking through its existing **Assign Missing Seats** action and verify its badge/filter updates normally. Existing no-addon assigned chairs can still be edited afterward.

Automated checks exercise production repository transactions with in-memory Firestore fixtures, production eligibility/submit functions without a rendered UI, authenticated API bodies/acknowledgements, alias/owner conflicts, stale snapshots, partial/retained chairs and rollback. They do not prove rendered layout, mailbox delivery or real Firestore contention.

Follow-up offline process checks on 7 November also verify that missing-seat assignment still works after editing, released chairs can be purchased through the existing checkout while replacements remain protected, duplicate paid callbacks retain the new chairs, and redemption shows the new labels without changing issued or remaining quantities. The combined reassignment/redemption run passes all 59 checks. Actual database contention and owner browser acceptance remain unverified.


## Upgrade Seat and resolve outside payment

Added 9 November 2026. Release frontend/backend together and restart the backend normally. Use suitable test bookings. These browser and real Firestore checks are for the owner; no browser was opened by the agent.

1. Expand a paid numbered competition booking with staff-assigned chairs. Confirm **Edit Seats** and **Upgrade Seat** both appear. Open Upgrade Seat: existing labels, venue image and tier headings remain visible. **Seats to upgrade** lists only movable staff chairs and selects all of them initially. For five eligible assigned chairs, confirm **Please select 5 seats**, select five available replacements, and review all five ordered pairs and their combined additional amount. Save once; all five originals must release and all five replacements must belong to this booking, or no chair may change if any validation fails.
2. For a two-ticket purchase with one paid seat-selection add-on and one staff-assigned chair, confirm only the staff chair appears in **Seats to upgrade**. The buyer-selected chair remains occupied/disabled in the map and does not move. If the staff chair is still missing, assign it first with **Assign Missing Seats**, then repeat. Mixed historical records without recorded staff provenance must not expose the buyer chair for movement.
3. Choose a staff-assigned Allegro ticket originally priced at IDR 100,000 and a Presto chair currently priced at IDR 150,000 at that venue. Confirm **Additional payment: IDR 50,000** (local currency formatting may use Rp). Save and verify one Allegro ticket/reserved slot moved to Presto, the total ticket quantity/session stayed the same and the original paid invoice amount/status remained unchanged.
4. Confirm a warning icon appears beside the seats, with the outstanding amount on hover. Expand the row: **Upgrade payment due** and **Resolve Payment** must show IDR 50,000. Review **Seat change history** for the old/new chairs, tiers, amount and changer. The new chair/tier applies immediately; the extra balance is an administrative collection reminder.
5. Where a second staff chair is eligible, upgrade it before confirming payment. Confirm the outstanding amounts accumulate. A same-tier zero-cost replacement must preserve the existing due amount. Choose a different subset in the source multiselect and confirm all draft replacements clear and the count/quote update. Select All Eligible Seats must restore all movable sources.
6. After actually verifying the outside payment for the test case, choose **Resolve Payment**. Review the confirmation’s exact total and confirm. The warning/balance should clear; pending entries should show **Outside payment confirmed**, staff identity/time and a retained history. No invoice/provider call or automatic email should occur. Canceling the confirmation must write nothing.
7. Keep an older upgrade dialog/payment confirmation open in a second staff session while the first session saves another change. Its old chair set, quote, revision or balance must reject without moving chairs or clearing a newer balance. Refresh before retrying. Repeating a confirmed payment must not create a second resolution.
8. Test a booked/held/blocked destination, a physically duplicated chair alias, a full tier containing unassigned paid tickets, one unavailable chair in a five-seat batch, a destination tier with room for four but not five, duplicate sources/targets, an incorrect combined quote, a missing/invalid original price, and a missing/mismatched capacity counter. Every save must reject without releasing the original. A lower-tier move is disallowed. Change venue pricing after opening the modal: an obsolete quoted difference must reject.
9. With source-tier tickets already redeemed, an upgrade that would reduce that tier below its redeemed count must reject. Correct the handover through the existing audited redemption workflow first. Verify orchestra ticket/performer balances and unrelated Masterclass allocations stay unchanged.
10. Repeat for partial assignments: Upgrade Seat changes an existing chair only; Assign Missing Seats still fills the remaining purchased tier quantity afterwards. Subsequent moves must use each chair’s saved source price correctly. Unpaid, documentation-only, free-seating/orchestra and Masterclass-only purchases must not offer this action.
11. Save/resolve must send no email, create no invoice and contact no Paper.id endpoint. No Resend Email step is required for this fully internal workflow. Review the chair/tier change and outside-payment audit entirely in Public Customers; the existing general resend control remains independent. Previously delivered email content cannot change.

Offline verification and known limitations are recorded in [progress](progress.md). Real contention, browser layout, inbox delivery and deployed behavior require owner acceptance.


### Edit beside Upgrade and batch acceptance

For a five-chair booking, verify Edit Seats preselects all five existing chairs and uses same-tier validation, while Upgrade Seat separately permits one through five replacements in one save. For a mixed booking, both actions protect every buyer-selected chair. A same-tier edit after an unresolved upgrade must preserve the exact outstanding balance, original ticket prices/quantities and capacity counters while moving the saved per-chair price snapshot. Confirm every batch history row remains visible even though its entries share a revision. Resolve Payment must confirm the full batch balance in one internal action. No email or Paper.id request should occur.
