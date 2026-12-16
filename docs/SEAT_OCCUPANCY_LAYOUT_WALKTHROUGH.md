# Seat Occupancy — Buyer Names and Layout Search

## Search block notes

1. Open **Seat Occupancy → View Layout** for a session with a saved block note. Search for part of the note using mixed case and extra spaces.
2. Confirm the matching chair stays purple with a gold outline. Check that the result row shows the seat number, **BLOCKED** status and the saved note.
3. Search a buyer or registrant name, then try an unmatched phrase. Clear the field and verify the highlights and dimming disappear.

## Visible block notes

1. Open **Seat Occupancy → View Layout** for a competition session with blocked chairs. Check that each purple chair shows its saved note below the seat number as soon as the layout loads, without hovering.
2. In a test session, check a long or multiline note. Confirm the full text wraps within the seat caption and neighboring seat buttons stay aligned. If a blocked seat has no saved note, expect **Blocked (no note recorded)**.
3. Check that booked chairs still show buyer names and that clicking a blocked chair opens its note editor. Change the note and select **Save note**. Check that the updated text appears and the chair stays purple. **Unblock seat** is a separate action with a confirmation.

## Full-screen layout modal

Updated 9 November 2026. Owner browser acceptance after the frontend update:

1. Open **Seat Occupancy → View Layout**. Check the dialog fills the available browser width and height with no centered 1200px limit or outer top/bottom gap. Resize the browser, and check a narrow/mobile viewport: the session title may wrap without overlapping the close button.
2. Scroll the dialog from availability and the paid assignment list through search and every tier map. The header/close control must remain visible. Search keeps its sticky position within the body. Wide seat rows must scroll horizontally with chair labels and buyer names intact.
3. Check the loading view also uses the full-screen shell. Close, reopen, refresh and switch sessions/events: existing request-reset and stale-response guards should behave as before.
4. In an authorized test session, open a block/unblock or checkout-lock release confirmation from the map. Confirm these remain their normal-sized dialogs above the layout, with the same validation and close/save guards. Cancel to return to the full-screen layout.
5. Check search, availability, missing-seat rows and image downloads still work. Full-screen sizing must not change exported PNG dimensions/content, book/release seats, send email or contact Paper.id by itself.

Verification uses JSX/CSS parsing and source review, with zero Seat Occupancy lint errors and its existing fetchData effect warning. No browser or build was launched. The class-scoped viewport/flex styles apply only to the layout modal; its body replaces the old nested 70vh scroll box.


## Simple Taken and Available summary

Updated 9 November 2026. After the frontend update, re-download a single-session PNG and a bulk ZIP:

1. The header must show **Taken** and **Available** for each tier. For total 48 with verified availability 6, expect **Presto: Taken 42 · Available 6**. Taken includes every unavailable slot, including holds and operational blocks; it is not restricted to paid bookings or numbered-chair ownership.
2. Confirm there are no amber sidebar panels, unnumbered symbols, amber legend item, pending/expired/unresolved explanation or assignment disclaimer. Venue/session/snapshot metadata, numbered-chair colours and the original Presto/Allegro/Not available legend remain.
3. Check empty and sold-out tiers show zero explicitly. Over-capacity demand still produces Available 0 and Taken equal to the tier's total, never a negative or excessive physical count.
4. Check both venue sizes. The header and legend must fit above the exported tier grids, and buyer names and block notes must fit beneath their chairs.
5. Refresh after an authorized booking/block/assignment change and re-export. Availability still comes from the existing sale-capacity calculation. The layout's paid-only **People needing seat assignment** list is separate and need not equal Taken. Previously downloaded files retain their old design.

## People needing seat assignment

Updated 8 November 2026. Owner browser acceptance for **Seat Occupancy → View Layout**:

1. Open a competition session containing paid unassigned and partially assigned bookings. Below availability, check the new list shows buyer, saved registrant, Booking ID, purchased tickets, assigned count and **Still needed**. For three competition tickets with one saved assigned chair, expect **Assigned 1**, **Still needed 2**. Check the booking and outstanding-seat totals, alphabetical buyer order and five-row pagination.
2. Confirm only the open event/venue/date/session appears. Fully assigned bookings, pending/expired/failed/canceled/archived purchases, documentation-only, Masterclass-only and free-seating/orchestra bookings must be absent. Mixed competition/Masterclass purchases count only competition tickets. Pending holds remain in capacity above and do not enter this paid-only list. A performer timetable assignment without paid tickets must not create a row.
3. Check legacy buyer names, missing buyer/registrant metadata and multiple bookings for one buyer: each Booking ID remains separate. Missing buyers say **Buyer not recorded**; missing registrants show a dash. Counts follow saved selected-seat IDs, not physical-chair reconciliation.
4. In **Public Customers**, find a listed Booking ID, expand it and use **Assign Missing Seats** in the normal authorized test workflow. Refresh the layout: the remaining count decreases, and a fully assigned booking disappears. Map names/highlighting and ticket availability must still work. Assignment itself does not release paid sale capacity.
5. Switch sessions/events or close the modal during loading. No previous list may appear in the next layout. Refresh must reload the list. A session with no eligible bookings shows the explicit no-work message.
6. With a controlled denied/offline session-booking query, check the list shows **The seat assignment list could not be verified**, not a false empty list. Independent capacity/map data may still load. Restore access and refresh to recover. No background writes, assignment action or email should result from opening/paging this list.

Automated checks cover eligibility, session isolation, paid status variants, partial/full assignments, mixed tickets, legacy identity and source immutability. Browser/live Firestore acceptance remains manual; no browser or build is launched by the agent.

## Buyer names and block notes in bulk images

Updated 13 November 2026. Use **Download All Session Images** and extract the ZIP.

1. Open a PNG from each venue. Confirm the venue map and its legend appear above the color-coded grids. Compare the tier order, stage, row letters, descending chair numbers and aisle spacing with **View Layout**. Check that the widest row fits.

2. Compare a booked, reserved and checkout-held chair with View Layout. Confirm the buyer name sits directly below the number, including the current checkout holder for a locked chair. Check that available chairs have blank captions. In a sold-out tier, compare the white available chairs in the lower grid with the upper map and header, which show sale availability.

3. Check that purple chairs show their saved block notes. Use a long name and a multiline note with punctuation to check wrapping, row spacing and the bottom of the PNG. Check the missing-detail captions **Buyer not recorded** and **Blocked (no note recorded)**.

4. Open **View Layout → Download image** and compare the map, header and legend against the bulk PNG. The single-session download contains the venue map only.

## Amber reservations awaiting seat assignment

**Retired on 9 November 2026.** Amber reservation panels/symbols were replaced by the [simple Taken and Available summary](#simple-taken-and-available-summary). Older PNGs retain their original design; re-export to verify the current behavior.

## Download all session images

Added 26 October 2026. The overview toolbar now includes **Download All Session Images**, using the same venue-SVG prerequisites as the single-image download below.

Owner manual acceptance:

1. Select an event with generated competition layouts and click **Download All Session Images** above the table. Confirm progress appears and one event-named ZIP downloads. Extract it: the PNG count must equal all generated sessions across every overview page, excluding ungenerated sessions.
2. Check filenames: each has a distinct numbered prefix plus venue/date/stored-time information. Check a PNG from each venue/session: map, tier counts, grey unavailable seats, display-time header and WIB timestamp follow the single-image rules. A sold-out tier must be grey even for unassigned chairs.
3. Compare a bulk image with **View Layout → Download image** at the same inventory state. Both use the same drawing and availability logic. Bulk preparation should not open/change the layout dialog or clear its search. Check the [tier grids beneath the venue map](#buyer-names-and-block-notes-in-bulk-images).
4. Cancel during preparation. No ZIP should be saved, and a new batch can be started. Switch events or leave during preparation/packaging: no stale archive should download, and new-event controls reset. Overview Refresh is disabled while preparing.
5. In a test environment, fail one session's capacity read or use a map missing a seat ID. Confirm the error identifies the venue/date/time, progress resets and no incomplete ZIP is saved. Restore the fixture and retry. Single-image errors remain separate.
6. Select an event with no generated layouts: the bulk button is disabled. Confirm the overview, lookup, single-image download and authorized seat actions still work.

Verification: **32 focused tests pass** across bulk export (7), existing snapshot logic (12) and capacity logic (13). Bulk checks cover sessions beyond pagination, ungenerated exclusions, unique names, real ZIP contents, per-venue SVG caching, separate session inventory, failure identity/no partial archive, snapshot validation and cancellation during loading/rendering. Batch tests substitute PNG rendering; real canvas/download behavior and deployed SVG/API access remain manual. Changed-file lint has zero errors and one existing hook-dependency warning; the running frontend compiler reports warnings without errors.

## Download image

Added 26 October 2026. Owner manual acceptance:

1. Restart the backend. Upload `docs/seat-maps/Behring-seat-map.svg` and `Titan-seat-map.svg` as each venue's image in **Venue Settings**. Confirm the public booking page shows the same images as before, including Behring's 15 grey team-blocked seats, and that an open Admin Content schedule and Seat Occupancy still load.
2. Open **View Layout** for a Behring and a Titan session and select **Download image**. Compare the PNG with the dialog map: every booked, reserved, locked and blocked seat is grey, all others keep gold/blue. Check the header venue, date, time (customer display time where one is set), tickets left and snapshot time, and the legend.
3. Pick a session where a tier shows **0** in **Actual ticket availability**. All chairs of that tier are grey in the image, including unassigned chairs.
4. Block one available test-session seat, let the layout reload and download again; the seat is grey. Unblock it.
5. With **Ticket availability could not be verified** shown, the button is disabled. Before the upload in step 1, a download stops with a message listing missing seats instead of saving an image.
6. Close the dialog or select **Refresh layout & availability** while a download runs: no image from the old layout is saved, and Refresh is disabled during the download.

Source verification: see [progress](progress.md) for the 26 October 2026 entry.

## Actual ticket availability

Added 25 October 2026. **View Layout** now shows a Presto/Allegro summary above the existing map, using current checkout capacity rather than the number of chairs still awaiting assignment.

Owner manual acceptance (use existing suitable records or an approved test environment):

1. Open a generated competition layout. Confirm both tiers show total slots, booked/held tickets, blocked slots and actually available slots for this exact venue/date/time. Compare totals with Venue Settings and existing capacity/booking records; the calculation is total minus booked/held minus blocked.
2. Check a paid booking with no seat-selection add-on and no assigned chairs. Its whole ticket quantity must still be included. A fully reserved tier must show zero and **Fully booked / unavailable** even while its map contains unassigned chairs. Partial seat assignments must not subtract tickets twice.
3. Check pending Paper.id and manual-payment holds. They remain included regardless of an elapsed local timer. An unresolved failed checkout remains held according to its saved counter. A normal confirmed release reduces demand; selecting or assigning chairs for an already counted ticket must not change the ticket demand.
4. For an existing authorized block, confirm it reduces availability once without changing booked/held demand. Following an approved block/unblock action, the layout and summary refresh together. Do not create a production block only to test the display.
5. Use **Refresh layout & availability** after another staff/customer action. Close/reopen, choose a different session/venue, and switch events while a layout read is pending. Old counts must not appear in the new context. Name search changes only highlights/results and must not affect capacity.
6. In a test environment, check a session without a counter: only that exact session's paid/pending/unresolved-failed ticket quantities are summed, excluding completed failures, expired/canceled/archived and Masterclass bookings. No counter is written. Existing counter-backed sessions must keep using their saved counter, including retained reservations.
7. Simulate a denied/offline capacity read or invalid count in the test environment. Expect **Ticket availability could not be verified**, with refresh available and no invented available number. A saved over-capacity count shows zero remaining plus the explicit excess-demand warning. Existing seat-map and buyer-detail failures retain their separate behavior.
8. Confirm the existing name search, buyer captions, scrolling, map tiers/aisles and locked-seat review still behave as below. This summary does not change checkout, assignment, payment or email data.

Source verification: 13 focused capacity tests pass, covering unselected tickets, counter precedence/retained demand, legacy statuses and expired local holds, blocks, current configuration, invalid counts, oversubscription, immutability and session identity encoding. Changed-file ESLint reports zero errors and the existing Seat Occupancy hook-dependency warning. Browser rendering and live Firestore access remain owner acceptance. The new server reads are snapshots, not a reservation or a concurrent inventory audit. See the dated sections in [architecture](architecture.md), [booking flow](SEAT_BOOKING_FLOW.md) and [staff guide](TICKETING_SYSTEM_GUIDE.md).

Updated 14 October 2026. This change makes current numbered seat holders visible and searchable inside a selected session's layout.

## Owner browser acceptance

Use suitable local/test records for any reconciliation action. Opening/searching the map itself is read-only.

1. Open **Seat Occupancy → View Layout** for a generated competition session with booked seats. Confirm buyer names appear directly below their seat numbers. Hover a seat/caption: **Buyer** must match its current Public Customers booking's `buyerName` or legacy `userName`, while **Registrant** shows its saved performer/ensemble identity. For the supplied example, a seat should retain its ensemble's registrant names and show its buyer independently, rather than calling the ensemble the buyer.
2. Type the buyer's name in the dialog search. Check the matching-seat count and result table show the current labels, buyer, registrant and status. Those seats have gold outlines; other seats are dimmed. Clear the field and verify the normal map returns with buyer captions still visible.
3. Search a registrant or one ensemble member. Repeat using mixed case, partial name words and extra spaces. All typed words must match. If several buyers booked for one registrant, all of their current seats in this session should appear, with each buyer shown separately. Search a nonexistent name and check the explicit no-match result while the full map stays visible.
4. Check available, booked, reserved and locked seats. Available seats have no buyer caption and cannot match a stale owner name. Occupied seats retain red/gray/amber status colors even when outlined in gold. Pending locked seats can show their linked buyer before payment; a name or search match does not imply paid admission. A legacy reserved/locked seat can show its holder's recorded buyer/registrant metadata; missing buyers say **Buyer not recorded**, without relabeling the registrant as buyer.
5. Reopen the layout after a payment, assignment, cancellation or reallocation made through an authorized normal workflow. Verify names follow current seat ownership, not an old booking's saved labels. A paid booking with no numbered seat should not appear in the layout results; it remains findable through the separate event-wide **Load Lookup** below the overview.
6. Try both venue layouts, including the wide map with a center aisle. Captions should fit two lines, show full names in tooltips and align seat rows. Horizontally scroll wide maps to both outer sides; all original numbers, row labels, tiers and aisle spacers should remain reachable. The search field remains visible while scrolling vertically through the map.
7. Close/reopen the dialog, open another session and switch the active event. Search/results should reset. Closing or switching while a layout is loading must not display late results from the previous session/event. If a booking-detail read fails, check the warning that names may be incomplete and reopen to retry; inventory still renders from the seat read.
8. A locked **seat button** still opens the existing booking review/reconciliation dialog; hovering its caption or typing a name must not release seats or change payment state. Other seat-picker pages retain their existing selection/read-only behavior. Verify **Public Customers → Assign Missing Seats** still shows the previously added Presto/Allegro section labels without buyer captions.

## Source verification

- Layout opening deduplicates only current occupied-seat booking references, reading `publicBookings/{id}` once per distinct reference after the existing event/venue/session seat query. No full-event booking/registration scan or typing-time read is added.
- Names use scoped booking identity when available, with current status-appropriate seat metadata as the missing/legacy fallback. Loaded cross-event/venue/session, archived-test or orchestra/free-seating documents cannot supply names. Current seat references, not saved selected-seat arrays, establish the association.
- The existing event-wide lookup builder and normalized search are retained. The new dialog uses the same all-word matching over its transient buyer/registrant search metadata.
- Shared-picker captions are optional; the original selection, reserved/read-only disabling and locked-seat click handlers remain. Gold search outlines preserve existing background/status colors, and the prior optional tier-header renderer remains intact.
- Changed-file ESLint: **zero errors, one existing warning** (`fetchData` effect dependency in Seat Occupancy). The running compiler reports warnings with **no compile errors**. Changed-file whitespace checks and standards/spec/hygiene/conditional-branch self-review passed, including zero stale `tooltipText` references.
- No browser or live customer/provider operation was used for verification. These checks establish source/compiler consistency; the owner verifies rendered layout and actual Firestore name reads through the steps above. Changes remain uncommitted.

See [architecture](architecture.md#2026-10-14--buyer-captions-and-name-search-in-a-seat-layout), [seat booking flow](SEAT_BOOKING_FLOW.md#2026-10-14--identify-buyers-and-search-names-inside-a-seat-layout) and [staff guide](TICKETING_SYSTEM_GUIDE.md#2026-10-14--find-a-buyers-or-registrants-seats-in-the-open-layout).
