# Event-day ticket redemption

Implemented 13 October 2026. Entry point: **Admin Dashboard → Ticketing System → Ticket Redemption**. This page records staff handing over tickets covered by a paid booking and lets staff mark a registered performer present when their registration has no linked paid booking. RSVP confirmation and hall admission use separate workflows.

## Allowances

| Booking / entitlement | Session | Redemption quantity |
| --- | --- | --- |
| Paid performance booking | Saved purchased performance venue/date/time | Paid Presto/Allegro/Lento ticket quantities, each category independently |
| Paid direct public orchestra booking | Saved purchased orchestra session | Purchased categories, free seating, no numbered seats |
| Paid version-2 performance booking's orchestra benefit | Optional valid covering assignment; no in-system session required | Its `orchestraAttendanceTickets`, labeled Orchestra tickets without inferring an orchestra tier from competition categories |
| Performers in a paid winner group | Optional valid covering assignment | One shared performer allowance across the event/registration, based on the maximum valid paid winner performer snapshot |
| Historical complimentary orchestra tickets | Booking's original saved orchestra session | Original `complimentaryTickets`; no new shared performer bonus |

Example: three performers, winner booking A with two paid tickets and booking B with four paid tickets. A can redeem two performance tickets and two orchestra tickets. B can redeem four performance tickets and four orchestra tickets. Either paid booking can access the shared three performer places; redeeming two there leaves one visible through both bookings. All ticket allowances support partial arrivals. A public-only performance group has no performer allowance.

No unpaid booking, assignment-board membership or `willAttend` flag establishes admission. As of 8 November, missing/stale/uncovered assignments do not block version-2 performance-linked orchestra redemption; a previously redeemed nonempty session that changes still requires review. Archived test/wrong-event bookings cannot be opened. Unsupported or invalid historical ticket data is directed to review. Historical Masterclass passes remain outside this workflow.

## Staff walkthrough

Open a booking that has all three allowances to check the card order: **Performance tickets**, **Shared performer places**, then **Orchestra tickets**. A direct orchestra booking shows its **Orchestra tickets** card on its own.

1. Choose the event, find the exact Booking ID from the customer's email, or explicitly search/load the list. Searches use the saved buyer/performance/contact fields. Each server request returns up to 25 matches after examining up to 500 event records; continue with **Search / load more** if more remain. Clear the search text and search again for the full list. No booking collection is loaded automatically on mount.
2. Open redemption and confirm buyer/contact, paid status and the appropriate allowance's venue/date/time. The purchased performance session in the main list is distinct from the assigned orchestra session shown in the booking panel. Resolve missing numbered performance seating through Public Customers/Seat Occupancy; redemption does not allocate seats.
3. Enter the quantity for each applicable category and click **Review redemption**. Review the buyer, session and quantities. Enter an optional **Redemption note** of up to 500 characters and click **Record redemption**. Issue tickets only after the saved claim is confirmed. Counts, remaining entitlement and the latest 20 actions refresh, with the note beside its claim.
4. Use the separate shared block for performers; never add them to each buyer's ticket count. Direct orchestra buyers have category-specific free-seating tickets without performer places.
5. If a claim response is uncertain, retry the saved request. It survives refreshing in the same browser tab and is scoped to the staff UID. Further claims are disabled until resolved. Transport errors, HTTP 408/5xx and incomplete acknowledgements retain the request; authentication or rate limiting also retain it so an earlier uncertain operation is not lost. Sign in again/wait as the error requires, then retry. Do not issue additional tickets during uncertainty. The original request ID, session, revision and quantities stay unchanged.
6. Correct a mistaken active claim with **Undo claim** and an explanatory reason. Original and correction remain recorded; repeated or concurrent undo cannot restore twice. A retry of the now-undone original claim rejects and cannot authorize handover. Undo all active orchestra and performer claims before changing an orchestra group's session. Updating the same session to cover a new purchase preserves existing redemption.

History records the original booking, quantity, session, staff UID/email and server timestamp. Display times use Asia/Jakarta. This is a handover record, not a person-by-person hall-entry scan. Staff verify the actual session; the feature has no automatic event-day date gate. Buying, seat ownership, physical capacity and assigned-group quantities are not changed by redemption.

## Verify the redeemed filters and booking total

1. Choose **Redeemed performance tickets** or **Redeemed orchestra tickets**. Confirm that only paid bookings fully redeemed in the selected channel appear. Check that a partial handover appears in the corresponding unredeemed view.
2. Choose a date or search by buyer. The **Total matching bookings** header should count all matching bookings, including those beyond the first page. Loading more rows should leave the total unchanged.
3. Redeem the final ticket on a test booking from the unredeemed view and confirm the total updates. Undo the claim from the redeemed view and confirm the booking drops out of that view and its total updates.

Release both apps and restart the backend to enable the filters and count.

## Verify the purchased session date filter

1. Select **Purchased session date** and choose **2026-11-14**. Check that bookings for morning and evening sessions on November 14 appear and bookings on other dates are excluded.
2. Combine the date with search and **Unredeemed performance tickets** or **Unredeemed orchestra tickets**. Use **Search / load more** to verify the date still applies on later pages.
3. Clear the date to restore other dates. With **All bookings and attendance** selected, attendance-only rows return.

Release both apps and restart the backend to enable the date filter.

## Verify the unredeemed ticket filters

1. In the selected event, choose **Unredeemed performance tickets**. Check that a paid performance booking with no claims or a partial claim appears. A fully redeemed performance booking, an unpaid booking and a direct orchestra booking should be absent.
2. Switch to **Unredeemed orchestra tickets**. Check that paid orchestra-only and linked orchestra bookings appear when orchestra tickets remain. Use search and **Search / load more** to find a later matching booking.
3. On a test booking, redeem the last ticket in the filtered channel and check that the refreshed list drops the booking. Undo the claim and check that the booking returns on the matching search page. Switch to **All bookings and attendance** and confirm the standard table returns.

Release the frontend and backend together and restart the backend to enable server-side filtering.

## Verify the registrant award

1. Open a test booking linked to a registration with a saved Silver, Gold or Diamond award. Check that **Registrant award** shows the saved value below the performance name.
2. Open a historical guest booking whose linked registration has only `achievement` and check that the award appears. Open a direct orchestra booking without a linked registration or a linked booking without an award and check that the label is hidden.

Release the frontend and backend together and restart the backend to serve the award field.

## Verify the registrant note

1. In **Registrant Dashboard**, find a registration with a linked test booking and a saved **Admin Note**. In **Ticket Redemption**, open that booking and check that the text appears as **Registrant note** above the cards, with any line breaks preserved.
2. Open a direct orchestra test booking with a saved **Note** in **Public Customers**. Check that **Booking admin note** appears above **Refresh booking and claims**. Update the note in Public Customers and refresh the redemption detail to check that it updates. Clear the note and check that its label is hidden.
3. Open a linked booking with both notes and confirm that each appears with its own label. Check that any handover note still appears beside its individual claim and the **Redemption note** field in **Review redemption** starts empty.

Release the frontend and backend together and restart the backend to serve the new detail field.

## Verify partial handovers with notes

1. On a paid test booking with three tickets remaining in a category, select two and click **Review redemption**. Enter “Mom and friend collected two tickets. Dad will collect the last one later.” Click **Record redemption**.
2. Confirm the allowance shows one ticket remaining. Close and reopen the booking and check that the note appears on the two-ticket entry.
3. Record the final ticket with “Dad collected the last ticket.” Check that zero remain and each entry shows its own note. Use a blank note on another test claim to verify it can still be recorded.
4. Undo a test claim with a correction reason. Check that only its quantities are restored and the original note remains on the **Undone** entry.

The note field is available when recording a new redemption. If the response is uncertain, **Retry saved claim** sends the same note with the original request. Release both apps and restart the backend to enable notes. The existing protected claim documents support the optional field without a migration or rules change.

## Mark performer attendance

1. Select the event, then click **Add performer attendance**. Search for a student by performer name or registration ID. Search skips empty roster pages automatically. Verify that an eligible performer beyond the first 25 registrations appears on the initial search. Use **Search more performers** to find further matches or browse the unfiltered roster. The picker uses registrations for the selected event with no linked paid booking. Each ensemble member is selectable individually.
2. Select the student and click **Mark present**. Confirm the student appears at the top of the Ticket Redemption list with a **Present** badge, Jakarta time and the recording staff email. Use **Refresh list** or search for the student to verify the entry persists.
3. Reopen the picker and confirm the marked student is excluded while eligible ensemble members remain selectable. Verify that a paid linked booking makes its performers ineligible. If a save acknowledgement is lost, retry the same student to confirm the original attendance entry.

Attendance records capture presence only. They leave ticket, payment, seating, orchestra capacity and RSVP data untouched. Release the frontend and backend together and restart the backend.

## Release and owner acceptance

Release the frontend and backend together, restart the backend through the normal workflow, and deploy `apcs_web/firestore.rules`. The new `ticketRedemptions` collection and all descendants allow whitelisted reads and backend-only writes; they are excluded from the broad fallback. Do not claim production rule enforcement before deployment. New collection documents are created only on redemption; no migration or booking backfill is required.

Manually verify these cases in the owner's browser; the agent did not launch/use a browser:

- The new sidebar page, event selection, exact lookup, search continuation and narrow-screen modal/table layout.
- Paid performance: claim part of each category; verify remaining quantities and independently unchanged orchestra/performer counts.
- Direct orchestra: bought category quantities, correct paid session, free seating and no numbered-seat controls.
- Performance-linked orchestra: a paid booking permits handover before assignment, including a new booking outside an older assignment snapshot. Only a valid covering assignment displays an orchestra session.
- Two buyers for one three-person ensemble: performer places are shared once; buyer tickets stay separate. A group with only public competition purchases has no performer places.
- Pending/failed/expired bookings are blocked; archived and wrong-event IDs are unavailable.
- Two staff screens opened before a claim: the second stale submission rejects and refreshes, rather than issuing extra tickets.
- Lost connection/server response: no success notice or new claim; saved retry uses the same ID. Refresh the same tab, retry and see one claim action.
- Undo with a reason: only that claim is restored, history retains both actions; a second undo is unavailable. Orchestra reassignment is blocked while active claims exist and succeeds after they are all corrected.
- Existing Public Customers, payment actions, seat assignment and confirmation emails retain their original behavior.

## Verification

**Isolation follow-up:** **234/234 backend audits, 311/311 frontend unit/logic tests, 3/3 actual HTTP checks and 4/4 source comparisons** passed. The broader frontend run uses explicit Node-only Firebase/file shims, without a browser. Busy redemption traffic originally shared the buyer/API rate-limit bucket; it now uses a separate protected 100-request/minute/IP bucket, leaving the existing buying/global budget intact. Normal backend restart is required to load the middleware repair. The deliberate assignment guard still applies only to issued orchestra/performer entitlements; purchase and same-session updates remain available. [Full review and repeatable evidence](audits/TICKET_REDEMPTION_ISOLATION_REVIEW_2026-10-13.md).

Offline audit command: `node --test --test-reporter=spec apcs_service/audit/*.audit.cjs`: **225/225 passed**. Focused Node-only frontend tests cover the actual API wrapper, actual handover handler and pending-request helpers: **26/26 passed**, with no DOM/browser. Changed-file ESLint has no errors and two existing shared-API warnings (unused `patchRequest`, duplicate legacy `payment` key). Backend syntax, whitespace and removed-reference checks passed. Standards/spec/hygiene review checked independent allowance branches, paid/assignment guards, shared counts, replay/correction paths and all newly introduced declarations.

An isolated real Firestore emulator on `127.0.0.1:8082`, project `demo-apcs-redemption-qa`, passed **7/7 checks** with synthetic data: concurrent staff claims, identical concurrent request replay, shared performer claims through different bookings, concurrent undo, rejection of replay after undo, redeemed-assignment move rejection, and actual rules denying whitelisted client writes to state/history/replay keys while permitting reads. The script explicitly refuses other emulator hosts or a nonempty QA project, never loads the application configuration/jobs/providers, deletes its synthetic records, and terminates its SDKs. The disposable emulator was stopped afterward. Its lock-contention warnings converged through SDK retries; all seven assertions passed. [Saved results](audits/evidence/2026-10-13-ticket-redemption/emulator-results.json), [executable check](../apcs_service/audit/ticket-redemption-emulator.integration.cjs).

The already running frontend compiler reported warnings, with no errors. Browser layout/usability, the released backend/API and deployed production rules remain separate owner/release acceptance. No customer database, live invoice/payment, email, export, production deployment, dependency install, commit or push was performed. Existing unrelated working-tree changes were preserved.

## Optional orchestra session — 8 November 2026

Paid version-2 performance-linked orchestra tickets and shared performer places can be handed over when their sessions were arranged outside APCS. Both the allowance and review show **Session not recorded (optional)** when no valid covering assignment exists. No placeholder assignment or performance-session reuse is written. Staff still check the externally arranged session themselves. Direct orchestra/imported bookings and historical complimentary bookings retain their saved-session rules.

Shared performer quantity is the maximum valid performer count across the group's paid version-2 winner purchases, never their sum. A paid public-competition booking can access the same shared balance when that qualifying winner exists; public-only groups receive none. The exact event/registration query is read inside the claim transaction. Invalid/negative/fractional quantities, unpaid bookings, stale revisions, mismatched retries and repeated corrections remain rejected.

Additional manual acceptance:

1. Open a paid winner with no assignment, redeem part of its orchestra and performer quantities, refresh, and confirm remaining counts. Neither payment nor assigned attendance totals should change.
2. Open another paid booking for the same performance: its purchased ticket balance is separate, and performer remaining matches the first booking. Attempting to exceed either allowance rejects.
3. Save the first assignment after a sessionless claim. Remaining balances and original history stay intact; retrying an uncertain original request returns the same claim. New claims display the saved session. Moving an existing assigned group still requires undoing active orchestra/performer claims.
4. Check a paid public-only group, an unpaid winner, a direct orchestra purchase, and a historical complimentary booking. Only eligible paid winner groups gain shared performer places; direct/historical session checks remain.
5. Check both allowance/review text and the enabled quantity controls in the owner's browser, including narrow screens. No agent browser verification was performed.

Release both apps and restart the backend normally. Existing redemption schema/rules/indexes remain sufficient; no data migration, provider calls or notification changes are introduced.

Verification on 8 November: **42/42 targeted backend checks** and **32/32 focused Node-only frontend tests passed**. The full offline backend audit run passed **606/607**; the sole failure is the pre-existing orchestra-email wording assertion (`will be sent by email` versus `are sent via email`) in unchanged HEAD files. Focused frontend ESLint has zero errors/warnings; backend syntax, whitespace, declaration/reference and conditional-branch self-review pass. Frontend dependencies were absent, so frontend tests/lint used existing temporary tooling under `/tmp/apcs-orchestra-import-checks`, without changing manifests or lockfiles. No frontend dev server was running. Browser/live Firestore contention, deployment and mailbox verification remain owner acceptance. No browser, start/build, production write, email/provider action, deployment, commit or push was performed.
