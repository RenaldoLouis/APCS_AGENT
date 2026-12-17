# APCS Project — Progress Tracker

## 2026-12-17 — Documentation-only checkout and sales reporting

Added performer-linked public documentation checkout without admission, documentation payment messages and three Public Customers filters with paid counts, unique buyer emails and known documentation revenue. Kept offline records separate and excluded documentation-only orders from ticket benefits and ticket announcements.

## 2026-12-17 — Custom country labels for About profiles

Admins can choose preset countries or type custom labels and press Enter in the Website Content editor for jurists, guest artists and ensembles. Drafts and published profiles preserve both. About displays preset flags and custom labels as text.

## 2026-12-17 — Black backgrounds for sponsor logo previews

The Website Content sponsor list and Add sponsor modal show logo thumbnails on black so white logos remain visible.

## 2026-12-17 — Website Content tests in the root push check

The Website Content tests disable editor animations during rendering and use field labels and logo alt text to find the controls under test. The bulk upload scenario checks that successful uploads follow the bundled sponsor list and are saved only when staff click **Save Draft**. The root pre-push hook passed all 615 frontend tests, 45 backend tests, and 14 backend script tests.

## 2026-12-17 — APCS Competition 2027 announcements

The desktop homepage announcement now defaults to **APCS Competition 2027** and **Coming soon. Stay tuned.** The closed registration page defaults to **APCS 2027** and **Coming soon.** Both use the existing admin content settings.

## 2026-12-17 — Firebase initialization during development refresh

Webpack can reload the Firebase module while the browser still holds the initialized app. Development reloads reuse that app and skip reattaching the Firestore emulator. This prevents Firebase option changes from leaving Analytics and the API module unavailable on Home and Admin Dashboard.

## 2026-12-17 — Venue and website image uploads use S3

New general Website Content images and Venue Settings images use the APCS media S3 bucket. Published website pages and the public ticket map display the stored URLs. Seat Occupancy PNG exports accept S3 and older Firebase venue URLs. The [media configuration](architecture.md#apcs-public-media-on-s3) documents the bucket permissions and test environment.

## 2026-12-17 — Retired frontend Firebase Hosting configuration

Removed the GitHub Actions workflows for live and preview Firebase Hosting deploys and the frontend Hosting configuration. Production web hosting uses the manual Rumahweb cPanel process.

## 2026-12-17 — Sponsor uploads use AWS S3

The Sponsors modal uploads new logos to `sponsorlogo/website-content/` from both production and localhost. The public homepage uses the published sponsor list. The legacy feed skips the upload prefix so uploads alone do not add logos to Home. Verified a local-mode S3 upload, retrieval and removal of the temporary test object.

## 2026-12-17 — Bulk sponsor logo upload and thumbnails

The Add sponsor modal accepts several logos at once and reports failures by filename. Admins can add successful uploads to the draft together. Sponsor logos in the admin list and upload modal fit inside a 96 × 64 px thumbnail with their original proportions.

## 2026-12-16 — Sponsor logo upload

Website Content shows sponsor logo thumbnails and an **Add sponsor** upload modal. The editor appends uploaded logos to the draft list. Local drafts accept images from the Storage emulator when the API runs in emulator mode. [Owner walkthrough](WEBSITE_CONTENT_STAGE_2_WALKTHROUGH.md).

## 2026-12-16 — Mobile homepage spacing

Below 600px, We Believe and Experience APCS now size to their content. Both paragraphs and Join Us sit below the stage photo, with space for longer translations. The two mobile buttons use gold styling and a minimum height of 44px. Desktop layout and link destinations are unchanged.

For manual review, check 320px, 390px and 599px in both languages. Increase text size and confirm the full heading, paragraphs and buttons stay separate from each other and the jury section. Check See Our Story and Join Us against the configured links, then confirm the desktop layout at 600px.

## 2026-12-15 — General admission and event isolation

Implemented Gala general admission with event-specific price, quantity, cap, Paper.id, manual bank transfer, event-scoped redemption and separate competition registration. Added a [two-event test and owner rehearsal walkthrough](GALA_GENERAL_ADMISSION_WALKTHROUGH.md).

## 2026-12-15 — Competition ticket sales and changeover

Implemented competition event preparation, event selection in existing planning and ticket administration screens, and readiness, open, pause and switch controls for the public ticket link. Checkout revalidates the selling event, sale revision and eligibility before holding inventory. The [manual walkthrough](TICKETING_SALES_CHANGEOVER_WALKTHROUGH.md) covers a stale cart, a delayed payment and historical reporting. Browser acceptance and the live rehearsal remain pending.

## 2026-12-15 — Private ticket event drafts

Added competition and general-admission event draft setup in Ticket Settings. Admins can seed from compatible configuration, configure venues and sales settings, and use the setup checklist. Updates are revision-checked. Active sales, inventory and existing bookings continue through their existing paths. [Owner walkthrough](TICKETING_EVENT_DRAFTS_WALKTHROUGH.md).

## 2026-12-10 — Website Content for Gallery, Achievers and Registration

Added bilingual Gallery album and media controls, public Achievers display settings, and Registration and Login presentation controls. Reused existing feeds and operational registration data. Added the published closed-notice scenario and manual test instructions. [Owner walkthrough](WEBSITE_CONTENT_STAGE_4_WALKTHROUGH.md).

## 2026-12-10 — Website Content for About and Contact Us

Added prefilled bilingual editors for About and Contact Us, including the company story, founder, guest artists, ensembles and notable jurists. Added both pages to draft preview. Contact Us uses existing enquiry storage and disables submission in draft preview. [Owner walkthrough](WEBSITE_CONTENT_STAGE_3_WALKTHROUGH.md).

## 2026-12-07 — Prefill Website Content with current site values

Shared website, Landing and Home now show their current values in the editor. Saved draft edits take precedence, and ordinary saves preserve inherited values as fallbacks. Current event banners, jury highlights and sponsor logos can be edited from their existing lists. [Owner walkthrough](WEBSITE_CONTENT_STAGE_2_WALKTHROUGH.md).

## 2026-12-06 — Shared website and homepage content editor

Added **Website Content** to the Admin Dashboard for bilingual shared and homepage content. The editor supports draft, same-origin homepage preview, publish, restore, and Firebase Storage image uploads. Preserved bundled and feed defaults for unset values. Fixed persistence and authorization for the legacy copyright setting. Added backend-only rules for website content snapshots. [Owner walkthrough](WEBSITE_CONTENT_STAGE_2_WALKTHROUGH.md).

## 2026-12-06 — Website content and ticketing inventory

Mapped the public page sources, existing admin controls and gaps in event selection, checkout, payment and redemption for the February handoff. The owner confirmed Paper.id and manual bank transfer for the Gala rehearsal. Deployed content and account access still need the owner walkthrough. [Inventory and walkthrough](WEBSITE_CONTENT_AND_TICKETING_INVENTORY.md).

## 2026-12-04 — Public Customers PDF and Excel exports

Added **Export Customers** for all matching customer records in PDF and for paid ticket-only and documentation purchases in two Excel files. Exports retain saved notes and distinguish recorded payment time from record creation. Both workbooks include numeric purchased-ticket totals per row and the tier breakdown. The exports use the selected event's filtered list across all pages. [Manual checks](DOCUMENTATION_CUSTOMERS_WALKTHROUGH.md#verify-customer-exports).

## 2026-12-02 — Homepage popup settings

In **Admin Dashboard → System Settings → Homepage Popup**, set **Show Homepage Popup** and edit the heading, message and More Info button label. Choose **Save Homepage Popup**. Clear a text field to restore its default. The current poster and WhatsApp destination are fixed.

To verify, save with the popup hidden and reload the homepage. Save again with the popup shown and distinct text in every field, then reload and confirm the new heading, multiline message, and button label. Dismiss the popup, confirm it stays dismissed during that visit, and reload to confirm it appears again.

## 2026-12-02 — Editable closed-registration notice

In **Admin Dashboard → System Settings → Registration Configuration**, edit **Closed Registration Heading** and **Closed Registration Message**, then choose **Save Registration Settings**. Use line breaks to separate paragraphs. Clear either field to restore its default.

For manual verification, use a test environment with registration disabled. Save distinct values for both fields, then reload `/register` and verify the heading, multiline message, and **MORE INFO APCS 2027** link. Clear one field and save again to check the default for that field. Enable registration and reload to confirm the registration form appears.

## 2026-11-15 — Filter Public Customers to orchestra-only bookings

Public Customers offers **Orchestra Only** for direct orchestra bookings, including paid Excel imports. Combine it with **Paid** to view completed purchases. [Manual acceptance](PUBLIC_CUSTOMERS_SEAT_ASSIGNMENT_WALKTHROUGH.md#filter-orchestra-only-bookings).

## 2026-11-14 — Redeemed ticket filters and booking totals

Ticket Redemption now offers fully redeemed performance and orchestra filters and an all-pages matching booking count. Search and purchased date apply to the rows and count. All 39 backend audit checks and 32 focused frontend tests passed. Targeted lint and source review passed. [Manual acceptance](TICKET_REDEMPTION.md#verify-the-redeemed-filters-and-booking-total).

## 2026-11-14 — Filter Ticket Redemption by purchased session date

Ticket Redemption can filter by purchased session date across all times. The date combines with search, channel filters and pagination. All 38 backend audit checks and 32 focused frontend tests passed. Lint and source review passed. [Manual acceptance](TICKET_REDEMPTION.md#verify-the-purchased-session-date-filter).

## 2026-11-14 — Bulk email for paid ticket buyers

Public Customers can preview and queue an APCS-branded announcement for every unique buyer email attached to a paid ticket booking in the selected event. APCS2026 preloads the 15 November schedule update. Staff send a branded dummy to `renaldolousi555@gmail.com` before queueing. Firestore stores the reviewed snapshot and delivery progress so the backend can resume following a restart. Focused verification passed 65 backend audits and 12 frontend tests. Targeted lint reported the existing Public Customers hook warning and zero errors. [Manual checks](PUBLIC_CUSTOMERS_BULK_ANNOUNCEMENT_WALKTHROUGH.md).

## 2026-11-14 — Search blocked-seat notes in Seat Occupancy

The session layout search matches saved block notes alongside buyer and registrant names. Matching blocked seats get gold outlines and show their notes in the result table. [Manual checks](SEAT_OCCUPANCY_LAYOUT_WALKTHROUGH.md#search-block-notes).

**Local hold release:** In the pending booking’s **Cancel Hold** dialog, select **Leave the Paper.id invoice untouched** and confirm. APCS releases the reserved inventory without calling Paper.id. The invoice may still accept payment. The **Expired** row offers **Delete** after cleanup, subject to the payment review guard.
## 2026-11-14 — Cancel pending ticket holds from Public Customers

Staff can use **Cancel Hold** before the Paper.id hold expires, then delete the canceled booking after confirmed inventory release. The Pending filter switches to Expired so the canceled row remains visible. The release audit records the staff action, and the delete check preserves bookings with payment receipts requiring reconciliation.

All 83 focused backend audits and 57 frontend tests passed. Targeted lint reported zero errors and the existing `fetchCustomers` hook warning. Source review checked action eligibility, modal branches and the transactional delete guard. Deploy the frontend and backend together. [Manual acceptance](PUBLIC_CUSTOMERS_SEAT_ASSIGNMENT_WALKTHROUGH.md#cancel-a-pending-hold-and-delete-the-booking).

## 2026-11-14 — Continue performer attendance searches automatically

Performer attendance name and registration ID searches now skip empty pages automatically. All 37 backend audits and 32 focused frontend tests passed. Targeted lint and source review passed. [Manual acceptance](TICKET_REDEMPTION.md#mark-performer-attendance).

## 2026-11-14 — Filter unredeemed performance and orchestra tickets

Ticket Redemption has a filter for each ticket channel. Paid bookings with a positive balance remain visible after partial handovers. Filters use the existing event search and cursor. All 37 backend audit checks and 32 focused frontend tests passed. Targeted lint and source review passed. [Manual acceptance](TICKET_REDEMPTION.md#verify-the-unredeemed-ticket-filters).

## 2026-11-14 — Show the registrant award on booking redemption

The Booking redemption dialog displays the linked registration's saved award. Historical APCS2025 records can use their saved achievement. The staff detail reuses the registrant note read. All 36 focused backend audit checks and 12 frontend tests passed. Targeted lint and source review passed. [Manual acceptance](TICKET_REDEMPTION.md#verify-the-registrant-award).

## 2026-11-14 — Show booking admin notes on direct orchestra redemption

The staff detail response now includes the booking's Public Customers note. The dialog displays it above the refresh button, including for direct orchestra bookings without linked registrations. A regression fixture verified imported multiline notes and bookings with both notes. All 35 focused backend audit checks and 12 frontend tests passed. [Manual acceptance](TICKET_REDEMPTION.md#verify-the-registrant-note).

## 2026-11-14 — Show the registrant note on booking redemption

The Booking redemption dialog displays the saved Registrant Dashboard Admin Note above the allowance cards. Opening or refreshing the booking reads the linked registration, including guest registrations. Blank notes are hidden. The handover note still belongs to each individual claim.

All 35 focused backend audit checks and 12 frontend tests passed. Targeted lint and source review passed. Release both apps and restart the backend. [Manual acceptance](TICKET_REDEMPTION.md#verify-the-registrant-note).

## 2026-11-13 — Show tier seat grids in bulk session PNGs

**Seat Occupancy → Download All Session Images** appends the color-coded tier grids beneath the venue map and legend. The grids share View Layout’s tier and chair order, aisle spacing and captions. Names and block notes wrap beneath their numbered chairs. The upper map and header show sale availability, while the lower grid shows individual chair status.

All 73 focused frontend tests passed. Targeted lint found zero errors and the existing `fetchData` hook warning. Source review covered both export paths, the shared grid, caption fallbacks and seat-action branches. [Manual PNG checks](SEAT_OCCUPANCY_LAYOUT_WALKTHROUGH.md#buyer-names-and-block-notes-in-bulk-images).

## 2026-11-13 — Release failed checkout holds from Public Customers

Public Customers can filter by **Failed** and release eligible failed Paper.id checkout holds directly from the booking row, including holds without selected chairs. The dialog uses the existing authenticated release and audit flow, with explicit Paper.id verification for bookings without a saved invoice ID. [Manual walkthrough](PUBLIC_CUSTOMERS_SEAT_ASSIGNMENT_WALKTHROUGH.md#release-a-failed-checkout-hold).

All 57 focused frontend tests and 14 release audits passed. The capacity-only fixture verifies that the release subtracts two held Presto tickets once and preserves blocked capacity. Lint reported one existing hook warning and zero errors. Browser acceptance is pending.

## 2026-11-13 — Edit notes on blocked seats

Staff can click a blocked seat, edit its existing note and choose **Save note**. The updated note appears on the layout and the seat stays blocked. The transaction updates the note and revision on all physical seat aliases, records the latest editor and advances the ownership revision. The capacity counter is untouched. **Unblock seat** has a separate confirmation.

All 90 focused backend audits and 10 frontend API tests passed. Lint found no errors and three existing warnings. Source review covered the save and unblock paths, stale revisions and public note redaction. Release the frontend and backend together. [Manual walkthrough](SEAT_BLOCKING_WALKTHROUGH.md#staff-steps).

## 2026-11-13 — Show block notes on the Seat Occupancy layout

**Seat Occupancy → View Layout** shows the saved note directly below each purple blocked chair. Long notes wrap without clipping. Seats without a saved note show **Blocked (no note recorded)**. The layout uses the existing session seat data; no backend change is needed. [Manual layout checks](SEAT_OCCUPANCY_LAYOUT_WALKTHROUGH.md#visible-block-notes).

## 2026-11-13 — Mark performers present without a paid ticket booking

**Ticket Redemption → Add performer attendance** searches the selected event's roster for individual performers whose registration has no linked paid booking. **Mark present** saves the performer, staff identity and timestamp and shows a **Present** row in the same list. Repeated saves return the existing record, and the backend rechecks paid bookings before saving. Presence carries zero ticket entitlement and leaves RSVP and orchestra capacity data untouched.

All 32 focused frontend tests and 35 backend audit and local HTTP test results passed. Targeted lint, syntax, whitespace and standards/spec/hygiene/conditional-path self-review passed. Release both apps and restart the backend. [Manual browser walkthrough](TICKET_REDEMPTION.md#mark-performer-attendance).

## 2026-11-13 — Show shared performer places before orchestra tickets

The Booking redemption dialog now displays **Performance tickets**, **Shared performer places**, then **Orchestra tickets** when all three allowances apply. All 12 focused frontend tests passed. Targeted lint and self-review passed. [Manual browser check](TICKET_REDEMPTION.md#staff-walkthrough).

## 2026-11-13 — Add notes to individual ticket redemptions

Staff can enter an optional note of up to 500 characters in **Review redemption**. The note is saved with that handover and appears next to its quantities in the booking's claim history. Later handovers have their own notes. Retrying a saved claim preserves its note and undo keeps the note on the original entry.

All 12 focused frontend tests and 30 offline backend audit checks passed. Targeted lint, backend syntax, whitespace and standards, spec, hygiene and conditional-path self-review passed. Release the frontend and backend together and restart the backend. [Manual browser walkthrough](TICKET_REDEMPTION.md#verify-partial-handovers-with-notes).

## 2026-11-12 — Expand orchestra sessions to see purchased ticket tiers

Added a collapsible detail row in Orchestra Settings. It combines paid Presto and Allegro quantities from direct orchestra purchases and paid bookings covered by saved performance assignments. Complimentary performer places are listed separately, along with other purchased tiers when present. The authorized read runs on expansion and updates when an open row is refreshed. Updated architecture and both ticketing guides with the [manual walkthrough](TICKETING_SYSTEM_GUIDE.md#review-session-ticket-tiers).

Read-only verification against APCS2026 confirmed 104 Presto + 80 Allegro + 49 performer places = 233 for 15:30, and 74 Presto + 114 Allegro + 97 performer places = 285 for 19:30. All 10 focused frontend tests passed. The full offline backend run passed 637 of 638 checks, including the new session-tier regression. The sole failure remains the pre-existing orchestra email wording assertion. Lint, syntax, whitespace and self-review passed. No frontend dev server was running. Browser acceptance remains manual.

## 2026-11-12 — Add an Excel legend to Orchestra Assignments

Added a filterable **Legend** sheet documenting all 23 columns across **Performance Summary** and **Paid Bookings**. It explains the row scope, field types, Registrant ID join, attendance calculations and how to count the informational quota once per session. The data-sheet headers and legend use the same definitions. The XLSX round-trip test verifies every column has a matching definition and the two existing sheets retain their data.

All seven focused tests passed. Targeted lint, whitespace checks and self-review passed. The running frontend compiler reported warnings only. Updated both ticketing guides with the export walkthrough.

## 2026-11-12 — Import confirmed orchestra assignments from CSV

Added **Import Sessions CSV** under Orchestra Assignments. It previews `Name,session` against the selected event's qualifying paid bookings, using exact saved performance/roster names after removing parenthetical text and normalizing case and whitespace. Each start time must resolve to one configured orchestra session. Repeated matches for the same registrant and time are combined, and the preview shows why ambiguous, unpaid, conflicting or already assigned rows are skipped.

The protected save creates only missing confirmed assignments, using the existing paid group and redemption checks. One transaction updates the new assignment documents and the affected attendance counters. Stale previews and concurrent assignments abort the save. Existing assignments and notification history are preserved. Imported assignments have email delivery pending. See the [manual walkthrough](TICKETING_SYSTEM_GUIDE.md#import-orchestra-sessions-from-csv).

Read-only APCS2026 preview of the owner's 250-row file found 178 new assignments (82 at 15:30 and 96 at 19:30), 14 rows consolidated into those assignments, 52 rows without a paid match and six ambiguous rows. The file was not applied to Firestore. All five new import audits and all 593 frontend tests passed. The full offline backend audit passed 636 of 637 checks, with the pre-existing orchestra email wording expectation as the sole failure. Targeted lint, backend syntax, whitespace and self-review passed. The running frontend compiler reports warnings only. The existing local backend needs a restart to load the two routes. Browser acceptance remains manual.

## 2026-11-12 — Orchestra Assignments ticket breakdown and Excel export

Orchestra Assignments displays paid Presto and Allegro totals for each performance. Expanding a performance shows one row per eligible paid booking with the buyer, booking ID, tier quantities and total purchased tickets. Separate orders from the same buyer appear separately. Shared performer places remain part of the attendance calculation. The existing authenticated list API derives these display fields from the same paid booking reads.

**Export Excel** follows all paid discovery pages for the selected event and deduplicates registrants. **Performance Summary** includes paid tier counts, performer places, attendance and confirmed assignment details with the informational session quota. **Paid Bookings** includes the buyer and quantities for each order. Updated both ticketing guides, architecture and the [manual walkthrough](TICKETING_SYSTEM_GUIDE.md#review-and-export-paid-ticket-tiers). Release both the frontend and backend before using the feature on the deployed site.

Verification: all seven frontend tests passed, including an XLSX round trip, pagination and duplicate-group handling. The focused backend run passed 40 of 41 checks. The pre-existing orchestra email wording assertion remains the sole failure. Targeted lint, syntax, whitespace and standards/spec/hygiene/conditional-path self-review passed. No declarations were removed. Browser verification remains manual.

## 2026-11-09 — Keep Edit Seats beside Upgrade Seat and upgrade multiple chairs atomically

Clarified the owner’s intended UI: **Edit Seats** remains beside **Upgrade Seat**. Restored same-tier editing through the existing `reassign-seats` API, with all current chairs preselected and only recorded staff-assigned chairs deselectable. Buyer-selected chairs stay selected/disabled in mixed bookings, and backend checks also protect them. Edit does not load upgrade prices, create an upgrade entry or change an outstanding balance; individual saved price snapshots follow replacements. Assign Missing Seats remains its separate append-only path. No production backend change was needed to restore Edit Seats.

Removed the one-chair limitation from Upgrade Seat. **Seats to upgrade** is a multiselect defaulting to all eligible staff-assigned chairs, with **Select All Eligible Seats** and an exact matching replacement count. A five-ticket/five-staff-chair booking can upgrade all five in one save, or staff can choose a smaller subset. Source/replacement pairs follow selection order and are displayed with per-chair differences and one combined amount. Changing the source selection clears draft replacements; incomplete, duplicate or invalid quotes disable saving. History keys include revision and source ID so all rows in a batch render.

The existing upgrade endpoint now accepts `changes: [{ fromSeatId, toSeatId }]`, with single-pair request compatibility retained. Its protected transaction validates every source/replacement and the original full chair set, sums the quote, applies aggregate ticket/capacity deltas, and saves every chair/ownership/price/history entry together. Duplicate sources/targets, protected buyer chairs, an unavailable chair, insufficient whole-batch capacity, stale state or an invalid combined amount reject without releasing any original. Each batch advances the upgrade revision once and adds one ledger entry per pair. Resolve Payment confirms the combined pending amount internally. Original invoice/paid amount, overall ticket and orchestra/performer quantities and unaffected redemptions remain preserved. No email, resend, new invoice or Paper.id call is introduced.

Updated the domain glossary, decision plan, both ticketing guides, architecture and the owner walkthrough to describe both buttons and multi-chair saves. Verification: **249 frontend tests passed across 20 suites**; **630 of 631 full offline backend checks passed**. The sole failure is still the unchanged orchestra-assignment-email wording expectation (`will be sent by email` versus `are sent via email`) at `audit/orchestra-free-seating.audit.cjs:214`. The focused seat suite passes **all 60 checks**, including five-seat success and one-step outside-payment resolution, a single unavailable destination rolling back all five, a tier with room for four but not five rejecting, duplicates/incorrect combined totals rejecting, protected buyer chairs remaining untouched, and same-tier Edit preserving an unresolved upgrade ledger/capacity. Existing checkout, original callbacks, missing-seat assignment, orchestra assignment/redemption and no-email/no-Paper.id regressions passed in the full run.

Self-review passed for standards/spec/hygiene and every assignment/edit/upgrade render/save branch. Changed source/test lint has zero errors and three existing warnings; backend syntax and all repository whitespace checks pass. The removed singular source-selection state and old internal upgrade source/target references were swept with no stale usages. No frontend dev server is running. Browser rendering and real Firestore contention remain owner acceptance; no browser, start/build, production data change, provider/email action, deployment, commit or push was performed. All work remains uncommitted and unrelated changes are preserved.

## 2026-11-09 — Full-screen seat layout and expanded upgrade regression audit

**Seat Occupancy → View Layout** now fills the viewport using a dedicated modal class, `width: 100vw`, zero outer margins/top offset and a viewport-height flex content shell with `100vh` fallback/`100dvh`. The header/close control stays outside the scrolling modal body. Removed only the old 70vh nested content limit; horizontal tier-map scrolling, availability, assignment list, search, export controls and block/release handlers retain their existing paths. The separate 640px block and 720px release dialogs keep their sizes and guards. Updated both ticketing guides, architecture and the [manual walkthrough](SEAT_OCCUPANCY_LAYOUT_WALKTHROUGH.md#full-screen-layout-modal).

At the owner’s request, audited the previous internal seat-upgrade change against checkout, original paid callbacks, capacity/seat assignment, blocking/release, payment recovery, orchestra attendance and redemption. Added actual-source cross-flow checks proving an upgraded booking retains orchestra/performer quantities and assignments, exposes its new performance-tier quantities to redemption, keeps those allowances after outside-payment resolution, prevents checkout overselling the destination tier and permits a supported winner checkout to reserve the released source chair. The existing no-email/no-Paper.id controller/repository regression remains passing. Source review confirms ticket/capacity consumers sum tier quantities, including multiple saved unit-price lines for one tier. No additional production behavior change was needed by this audit.

Verification: **243 frontend tests passed across 20 suites**. The complete offline backend audit passed **625 of 626 checks**; the only failure remains the unchanged orchestra-assignment-email wording expectation at `audit/orchestra-free-seating.audit.cjs:214` (`will be sent by email` versus `are sent via email`). An initial full run could not load the attendance suite without `xlsx`; installed the existing backend lockfile with `npm ci --ignore-scripts --no-audit --no-fund`, then reran successfully apart from that known wording failure. Backend package/lockfile declarations remain unchanged. No new regression was identified in the exercised flows. JSX/CSS parsing confirms viewport sizing, scrolling, the original close handler/save guards and untouched nested dialog widths. Seat Occupancy lint has **zero errors and one existing fetchData dependency warning**; its existing paginated loops were allowed by the lint invocation. Whitespace checks pass across the root/frontend/backend repositories.

Standards/spec/hygiene/conditional-path self-review passed. No variables/functions/imports were removed; the old 70vh wrapper constraint was swept and has no remaining reference in the page. Both loading/loaded branches use the full-screen shell, new styles are scoped, and data/backend behavior is unchanged by the modal adjustment. Browser rendering and real Firestore contention remain owner verification; no browser, start/build, live data/provider/email action, deployment, commit or push was performed. All changes remain uncommitted and unrelated work is preserved.

## 2026-11-09 — Internal staff seat upgrades, mixed-booking edits and outside payment confirmation

Replaced **Edit Seats** with **Upgrade Seat** in Public Customers. Staff choose one recorded staff-assigned chair and an available same-tier/higher-tier replacement in the booking’s existing competition session. Buyer-selected chairs remain protected in mixed purchases, so two tickets with one paid seat-selection add-on no longer exclude the second staff-assigned chair. Partial assignments retain Assign Missing Seats. Unknown historical staff provenance is not guessed.

Higher-tier moves preview and server-verify the current destination venue price minus the saved source ticket unit price; same-tier moves are free. The protected transaction checks original chair snapshots, physical aliases/canonical ownership, valid prices, all held tier capacity, blocks, reservation/counter consistency and existing performance redemption counts before any writes. It atomically moves the chair, ticket quantity and capacity between tiers and retains original invoice/payment totals, overall ticket count, orchestra/performer/Masterclass allowances and unrelated claims. Individual seat price snapshots support later moves and additional missing-seat assignment.

Added a warning icon, outstanding amount and **Resolve Payment** confirmation. Multiple upgrades accumulate into the balance. The reviewed balance/revision must match before pending entries are marked paid outside the system, with admin identity/time and retained chair/tier/amount history. Per the owner’s explicit follow-up, **this flow is entirely internal: no email, no resend step, no new invoice and no Paper.id lookup/create/cancel request**. The UI success/help text states this. Existing general resend controls remain independent. Pending upgrade balances track collection and do not downgrade the original paid booking or block admission.

Added three existing-whitelist-protected admin routes and verified API acknowledgements. Updated the domain glossary, [implementation decisions](PUBLIC_CUSTOMERS_SEAT_UPGRADE_PLAN.md), both ticketing guides, architecture and the [owner walkthrough](PUBLIC_CUSTOMERS_SEAT_ASSIGNMENT_WALKTHROUGH.md#upgrade-seat-and-resolve-outside-payment). No new collection, migration, rules/index or dependency declaration. Frontend/backend must be released together and the backend restarted normally.

Verification: **70 frontend tests passed across five suites**. The six-file offline backend regression run passed **213 of 214 checks**, including the upgrade/mixed-booking scenarios, combined balances, stale quotes/revisions, serialized last-slot contention, later chair assignment, duplicate original payment callbacks, and an actual-controller/repository check proving options/upgrade/resolve send no email or contact Paper.id. The sole failure is the pre-existing orchestra-assignment-email wording expectation at `audit/orchestra-free-seating.audit.cjs:214` (`will be sent by email` versus `are sent via email`); the email implementation/test were not changed. Two older documentation-test fixtures were corrected to provide the seat-request guard and venue-image bindings already used by the page. Changed frontend source/test lint has **zero errors** and three existing warnings (fetchCustomers effect dependency, unused patchRequest, duplicate payment key); backend syntax and all three repository whitespace checks pass. The existing default Firestore instance was inspected read-only as Standard edition. Missing frontend dependencies were installed with Yarn’s frozen lockfile and scripts disabled; package/lockfile declarations are unchanged.

Standards/spec/hygiene/conditional-path self-review passed: new declarations/imports are defined and used, both assignment/change branches remain consistent, obsolete current-chair preselection identifiers have no remaining references, and the backend completes all reads before writes. No frontend dev server is running. Browser layout, actual Firestore contention and deployed behavior remain owner acceptance. No browser, start/build command, production write, email, Paper.id request, deployment, commit or push occurred; existing unrelated changes remain preserved and all work is uncommitted.

## 2026-11-09 — Simplify exported images to Taken and Available

Replaced the amber reservation sidebar/symbols/status explanations with one compact **Taken / Available** header summary per tier in both single-session and bulk images. The owner explicitly chose **all unavailable capacity**, including holds and blocked seats, as Taken: `taken = total - available`. The existing verified sale availability remains authoritative; no payment status is broken out in the summary. Over-capacity sessions show Taken equal to the physical tier total and Available zero. The original three-item legend, map colours, venue/session/snapshot metadata and bulk buyer/block-note details remain. The map uses its normal width and a 22-unit taller header; no extra Firestore read or backend/data mutation is introduced.

Removed the obsolete unassigned-reservation helper, amber constants, sidebar renderer and conditional legend/sidebar branches. Added a strict total/available validation helper so missing or invalid values stop export rather than manufacture a count. Both ticketing guides, architecture, SVG contract and [current walkthrough](SEAT_OCCUPANCY_LAYOUT_WALKTHROUGH.md#simple-taken-and-available-summary) describe the clarified semantics; old amber sections are marked superseded.

Verification: **38 snapshot/bulk tests passed**, covering totals including holds/blocks, empty/sold-out/over-capacity tiers, invalid totals, removal of panels/status explanations, original map dimensions/colours and retained bulk details. Static lint on all three edited source/test files has zero errors/warnings; whitespace checks pass. Standards/spec/hygiene/conditional-path self-review passed. Removed identifiers were swept across affected files/utilities with no stale references; new helper/imports/variables are defined and used, and the old sidebar/legend conditional was removed completely. Browser appearance remains owner manual acceptance. No browser, start/build, repository dependency change, live data/provider/email action, deployment, commit or push; changes remain uncommitted and unrelated work is preserved.

## 2026-11-09 — Correct misleading reserved-capacity text in exported images

Changed the shared single-session/bulk PNG renderer's amber count to **N reserved slots**, subtitle to **No numbered chair recorded**, and legend to **Reserved capacity**. Added **Includes unpaid / unresolved holds.** and **Not a paid-seat assignment count.** so the exported capacity deficit cannot be mistaken for the paid-only assignment list. Cards are 28 layout units taller to fit both notes and preserve spacing. The existing booked/held-minus-occupied calculation, sale availability, chair colours and all booking/payment/assignment behavior remain unchanged.

Updated both ticketing guides, architecture, SVG contract and [manual walkthrough](SEAT_OCCUPANCY_LAYOUT_WALKTHROUGH.md#reserved-capacity-label-correction). **33 existing snapshot/bulk tests passed** with updated assertions covering new wording, absence of old labels, symbol/count preservation, note containment and panel stacking/no-panel branches. Static lint on the three edited source/test files has zero errors or warnings; repository whitespace checks pass. Self-review passed for standards, requested wording correction, defined/used variables, label references and all panel/legend conditional branches. No identifiers were removed. No frontend dev server was running. Test tooling dependencies were added with Yarn only in the existing isolated `/tmp` harness; repository dependencies/lockfiles were unchanged. No browser, start/build, database/provider action, backend change, deployment, commit or push. Re-download PNGs/ZIPs after the frontend update; saved images retain their original text. Browser appearance remains owner manual acceptance; changes remain uncommitted.

## 2026-11-08 — Reconcile seat-assignment list with exported amber counts

Investigated the reported mismatch using the actual frontend calculation functions and read-only production data for all eight APCS2026 generated competition sessions. At **22:50 WIB**, **0 paid tickets** required seats: 189 paid bookings/343 tickets had saved assigned counts matching their currently occupied chairs. The export nevertheless produced **30** amber symbols because it subtracts occupied chairs from all retained capacity, not paid bookings alone. Reconciled 24 failed-checkout tickets awaiting cancellation, one pending ticket without a chair and five additional retained counter slots consistent with unresolved expired reservations. No paid saved-seat count mismatch was found. The image label is broader than the table's actionable paid-only list; unresolved capacity is not automatically safe to release.

A minimal harness running the actual functions reproduced `table: 2` versus `image: 4` for three paid tickets/one chair plus two pending tickets, with an equality assertion failing as expected. Production session/status/counter arithmetic reconciles to 30; an aggregate counter alone cannot definitively attribute each of the five retained slots to a specific expired booking. Updated both ticketing guides and saved [the dated audit with session totals and limits](audits/SEAT_ASSIGNMENT_COUNT_RECONCILIATION_2026-11-08.md). No application code or database data changed. Standards/scope/arithmetic/self-review passed; no browser, start/build, dependency installation, provider call, email, deployment, commit or push. Existing uncommitted work is preserved.

## 2026-11-08 — List paid bookings needing seats inside each session layout

Added **People needing seat assignment** to **Seat Occupancy → View Layout**, below ticket availability. The paginated list shows buyer, saved registrant, Booking ID, purchased competition tickets, assigned count and outstanding count, plus total qualifying bookings/seats. It includes paid (`PAID`/`paid`) fully unassigned and partially assigned competition bookings for the exact open event/venue/date/session. Fully assigned, unpaid/terminal/archived, documentation-only, Masterclass-only and free-seating/orchestra records are excluded. Missing quantities follow Public Customers' saved selected-seat-ID count, not an inferred physical ownership audit. Staff continue through **Public Customers → Assign Missing Seats**, then refresh the layout.

The layout now server-reads its session bookings in pages of 200 and reuses them for linked-chair buyer names and legacy absent-counter capacity fallback. Only unmatched occupied-chair booking references need separate document reads. Seats also use server reads. Event/session/close/refresh guards reset/discard stale results. A failed booking query shows an unavailable warning rather than an empty work list; independent counter/map reads remain usable. No Firestore writes, new collection/schema/index/rule, backend/API, email or package change. Updated architecture, both ticketing guides and [owner walkthrough](SEAT_OCCUPANCY_LAYOUT_WALKTHROUGH.md#people-needing-seat-assignment).

Verification: **34 focused tests passed** across the assignment-list and existing capacity suites, covering paid variants, scope isolation, partial/full/overassignment, mixed Masterclass tickets, add-on independence, identity fallbacks and immutability. Changed-source static lint has zero errors and the existing `fetchData` effect-dependency warning only; constant-loop checking was configured to permit the existing paginated `while (true)`. A separately attempted bulk-export suite could not load because temporary tooling lacks `jszip`; no bulk regression result is claimed. No dependency install was performed. Both repository whitespace checks pass. Standards/spec/hygiene/conditional-path self-review passed: moved declarations have one valid definition, all new imports/state are declared and used, resets cover event/open/close paths, and successful-empty versus failed-list branches are distinct. No frontend dev server was running; rendered UI/live Firestore acceptance remains manual. No browser, start/build, production write, deployment, commit or push occurred. Changes remain uncommitted; existing unrelated work is preserved.

## 2026-11-08 — Redeem orchestra tickets and performer places before session assignment

Made session assignment optional for paid version-2 performance-linked orchestra tickets and shared performer places, because staff may arrange the orchestra session outside APCS. The allowance/review displays **Session not recorded (optional)** until a valid covering assignment exists. The backend keeps purchased orchestra quantities per booking and derives the once-per-event/registration performer allowance from paid winner snapshots using an exact group-scoped query inside the claim transaction. A public-only/unpaid winner group cannot gain performer places from assignment metadata.

Preserved partial redemption, payment validation, revision conflicts, over-redemption protection, audited undo and durable retries. A first session assignment preserves sessionless claims/history and retries; previously assigned session moves still require correcting active claims. Direct orchestra/imported bookings and historical complimentary tickets keep their session checks. Redemption writes only its existing collection; checkout, invoices, payment confirmation, numbered-seat assignment, capacity, scoring and emails keep their paths. No schema migration, new collection/rules/index or dependency change. Updated domain terms, architecture, both ticketing guides, existing prefill/session regression expectations and [manual walkthrough](TICKET_REDEMPTION.md#optional-orchestra-session--8-november-2026). Release both apps and restart the backend normally.

Verification on 8 November: **42/42 targeted backend checks** and **32/32 focused Node-only frontend tests passed**. The full offline backend audit run passed **606/607**; the sole failure is the pre-existing orchestra-email wording assertion (`will be sent by email` versus `are sent via email`) in unchanged HEAD files. Focused frontend ESLint has zero errors/warnings; backend syntax, whitespace, declaration/reference and conditional-branch self-review pass. Frontend dependencies were absent, so frontend tests/lint used existing temporary tooling under `/tmp/apcs-orchestra-import-checks`, without changing manifests or lockfiles. No frontend dev server was running. Browser/live Firestore contention, deployment and mailbox verification remain owner acceptance. No browser, start/build, production write, email/provider action, deployment, commit or push was performed.

## 2026-11-07 — Buyers and blocked-seat notes in bulk session images

**Seat Occupancy → Download All Session Images** now appends a readable seat details table to each PNG: tier/chair, status and current buyer for booked/reserved/locked seats, or the saved blocking reason for blocked seats. Full names and notes wrap without truncation, XML characters are escaped, alias rows are deduplicated and the image height includes all rows. Available chairs are excluded; missing buyers/notes have explicit fallbacks. The original map, capacity cards, legend and single-image format remain intact.

The export resolves only distinct current occupied-seat booking references per session using server reads and the existing layout identity checks; missing bookings retain the current-holder fallback. Failed name reads stop the full batch without an incomplete ZIP. No new collection/schema, backend, dependency, data mutation, booking/payment/capacity or email change. Updated architecture, both ticketing guides and the [manual walkthrough](SEAT_OCCUPANCY_LAYOUT_WALKTHROUGH.md#buyer-names-and-block-notes-in-bulk-images).

Verification: **33 focused tests passed** across snapshot and bulk-export suites. Changed-file lint reports zero errors and one existing hook-dependency warning. Standards/spec/hygiene/conditional-path self-review passed; all new imports/variables are declared and used, and no declarations were removed. No frontend dev server was running. Browser and actual PNG/download/live Firestore verification remain manual. No start/build, commit or push was performed; changes remain uncommitted.

## 2026-11-07 — Edit staff-assigned seats in Public Customers

Follow-up process-isolation review (7 November): re-read the transaction write set and existing payment fulfillment, expiry selection, missing-seat assignment and redemption consumers. Added four production-flow regression checks: edit → assign missing seats → edit again; checkout claims the released chair while refusing the booked replacement; a duplicate paid callback retains the edited chairs without any booking mutation; and redemption retains the exact allowance/remaining/issued counts while displaying the new labels. All **59 checks** in the reassignment plus existing redemption suites pass. Only offline test coverage was extended; no production implementation changes or live actions were required. Browser rendering and real Firestore contention remain outside this verification. Test syntax and whitespace checks pass; no declarations were removed.

Added **Edit Seats** beside the existing missing-seat action for paid numbered competition bookings that already have seats and **no seat-selection add-on**, following the owner's clarified scope. Both current `seat_selection_performer` and legacy `seat_selection` exclude the entire booking, including mixed buyer-selected/staff-filled purchases. Existing chairs start selected; staff deselect and replace chairs within the same session and assigned count per tier. Partial bookings keep their missing quantity and separate **Assign Missing Seats** action. The shared map, venue image and tier labels remain in use. Map-load invalidation handles close/event switches; the save ref and disabled picker/dialog/event controls guard duplicate or changing submissions.

Added the existing-whitelist-protected `POST /api/v1/apcs/public-ticket/admin/reassign-seats`, authenticated client acknowledgement checks, awaited controller and standard Promise-returning `TicketSeatAdminRepository.reassignPaidBookingSeats`. One Admin SDK transaction validates the original selection snapshot, fresh paid/no-seat-selection-add-on eligibility, configured competition session/layout, purchased and assigned tier quantities, physical uniqueness, chair/alias availability and canonical ownership before any writes. It atomically releases removed chairs/aliases and their ownership, books replacements and updates selected IDs/labels/physical keys with additive `publicBookings.seatChanges[]` staff/time/before-and-after audit. Retained chairs and non-performance ownership keys are preserved. Conflicts and failed transactions leave original seats intact. An unchanged request is a no-op. No new collection/rules/index/migration, capacity reservation/counter change, payment/provider action, ticket price/quantity change, orchestra/Masterclass allocation, redemption mutation or automatic email is introduced. Staff explicitly use **Resend Email** after review; previous email flags/content are historical.

Updated the domain glossary, architecture, both ticketing guides and [manual acceptance walkthrough](PUBLIC_CUSTOMERS_SEAT_ASSIGNMENT_WALKTHROUGH.md#edit-staff-assigned-seats). Verification: **94 focused checks passed** — 32 new backend reassignment/controller/authorization checks, 20 existing seat-blocking regressions, 33 new frontend eligibility/submit/API checks and 9 existing seat-blocking API regressions. Coverage includes both add-on IDs, partial/retained assignments, same-tier counts, stale selections, foreign/blocked/held/missing/layout-mismatched chairs, duplicate physical aliases, ownership conflicts, atomic rollback, serialized competing requests, authenticated request bodies and uncertain acknowledgements. Fixtures assert reads precede writes and use no network credentials. These checks do not prove live Firestore contention, rendered UI or actual mailbox delivery.

Changed-source static lint reports zero errors and only existing warnings (`fetchCustomers` hook dependency, API `patchRequest`, controller `next`, route `BookingController`). Frontend dependencies are absent, so tests/lint reused temporary tooling outside the repository without package/lockfile changes. Backend syntax and all three repositories' whitespace checks pass. Self-review passed for standards, clarified scope, declared/used state/imports, reference hygiene and all assignment/edit/free-seating/paid/unpaid rendering paths; no declarations were removed. No frontend dev server was running. No browser, start/build, production database write, email/provider call, deployment, commit or push occurred. Release both apps and restart the backend normally before use; changes remain uncommitted and unrelated existing work is preserved.

## 2026-11-05 — Import fully paid outside orchestra purchases

Added **Import Orchestra Excel** to Public Customers with a downloadable Excel template, first-worksheet parsing, paginated preview, row errors, explicit spreadsheet-session 1/2 mapping to the configured orchestra venue/date/time, paid-purchase confirmation and a saved/skipped result. It accepts the owner's seven columns plus **Total Paid**, the actual discounted total per row in IDR. Text-cell WhatsApp numbers retain leading zeros; only Presto/Allegro and whole ticket quantities are accepted. Files are limited to 2 MB/100 data rows. Invalid data blocks submission, and the preview/mapping freeze after submission for same-input retries. Existing rows gain an **Imported orchestra** type label.

Added the whitelist-protected `POST /api/v1/apcs/public-ticket/admin/import-orchestra` endpoint and a standard awaited Promise repository. One transaction rechecks event/session/category configuration and the preview timetable snapshot, then writes ordinary version-2 paid direct-orchestra free-seating bookings and existing session/tier capacity counters. Actual totals, existing admin notes, contacts, created/paid timestamps and importing-staff audit are saved. Existing checkout counter keys/bootstrap helpers are reused; orchestra retains its current staff-managed count policy. No new collection, migration, rules/index, Paper.id call, numbered-seat write, complimentary/performer allowance, orchestra assignment, redemption claim or automatic email is introduced. Existing confirmation and D-day Ticket Redemption consume the imported bookings directly.

Deterministic imported-booking identities prevent repeated uploads, concurrent identical requests and lost-response retries from reserving the same imported purchase twice. Same-file duplicates reject; changed payment/note values for an existing identity conflict without overwriting. Mixed new/repeated batches reserve only new rows. Identity/quantity changes can represent another booking, so this does not reconcile arbitrary spreadsheet edits or existing online orders. Staff must review saved bookings before changing an uncertain import. Updated the glossary, architecture, both ticketing guides and [format/operation/manual acceptance walkthrough](ORCHESTRA_CUSTOMER_IMPORT.md).

Verification: **91 targeted tests passed**: 13 new offline backend import tests, 22 new frontend parser/API tests, 33 existing pending-contact regressions and 23 existing ticket-redemption regressions. New coverage checks paid free-seating entitlement, actual amount/contact/note audit, atomic rollback, counter bootstrap/update/overflow validation, same-input and concurrent retries, mixed repeated/new rows, normalization, rejected duplicates/invalid values, stale timetable and transaction-retry revalidation, protected route wiring, authenticated API calls and uncertain/incomplete acknowledgements. Actual `.xlsx` and `.xls` serialization/parsing round trips both preserve the Text phone and discounted total. Backend syntax/whitespace checks pass. Static lint/self-review found no new errors or warnings; the existing Public Customers missing `fetchCustomers` hook dependency warning and API `patchRequest` unused declaration are unchanged from HEAD. No identifiers were removed; new imports/state/helpers are declared and used, and conditional paths were reviewed. No frontend dev server was running. Project dependencies were absent, so frontend tests/lint used temporary tooling outside the repository; package manifests/lockfiles were not changed.

Rendered UI, live Firestore behavior/contention, actual mailbox delivery and deployment remain manual acceptance. No browser, start/build, production database write, provider/email action, deployment, commit or push occurred. Release frontend/backend together and restart the backend normally before use; all changes remain uncommitted and unrelated existing work is preserved.

## 2026-11-04 — Test print and select CSV labels

Added **Test Print** to each complete CSV preview row; it sends that row through the existing USB printer path and keeps the preview and selections intact. No rows are selected on import. Staff can select individual complete rows across pages and print only those selected; the preview shows the selected count. A test label is printed again if its row remains selected for the batch. Incomplete rows remain blocked. Updated the architecture and [manual walkthrough](USB_LABEL_CSV_WALKTHROUGH.md).

Verification: source and conditional-path review covered one-row test, selected-only batch, empty selection, incomplete rows, printing lock, and success/failure state. Physical USB and browser acceptance remain with the owner.

## 2026-11-04 — Import USB shipping labels from CSV

Registrant Dashboard → **Print Label (USB)** now offers **Import CSV Labels**. The local preview accepts Name, Phone, Address, City and Zipcode headers, selects complete records by default, identifies missing fields and blocks incomplete records. Staff can select labels across pages and print through the existing USB printer path. CSV values remain text, quoted fields are supported, and the imported data is not saved to Firestore. Fix incomplete rows in the CSV and import again. See [manual walkthrough](USB_LABEL_CSV_WALKTHROUGH.md).

Verification: the supplied 124-record CSV parsed with 123 complete records and one missing phone; focused checks covered quoted commas/newlines, escaped quotes, leading zeros, field mapping and invalid headers/quoting. Standards, request, references and conditional paths were reviewed. Browser and physical printer verification remain with the owner; frontend dependencies were unavailable for a full compile.

## 2026-10-26 — Plain backgrounds for reservation image panels

Removed the diagonal hatch behind reservation-panel text in single-session and bulk PNGs. The cards now use a solid pale-amber background, with dark text, the existing amber symbols/borders and a solid amber legend key. Counts, numbered-chair status, dimensions and assignments keep their existing behavior. Updated the architecture, ticketing guides, SVG contract and manual walkthrough to describe the plain panels.

Verification: all **41 focused snapshot/bulk/capacity checks pass**, including the updated assertion for the solid panel fill and absence of a hatch pattern. Changed-file lint and whitespace checks pass. The running frontend compiler has warnings without errors and no diagnostics for the edited utilities. Standards/spec/hygiene/conditional-path self-review passed: the removed pattern constant has zero remaining references, the new background constant is defined/used, and panels with/without unassigned demand retain consistent rendering branches. Browser appearance remains owner verification; re-download an image or ZIP and confirm there are no diagonal lines behind the text. No browser, start/build, dependency install, database write, deployment, commit or push; unrelated work is preserved.

## 2026-10-26 — Show the venue image above Public Customers seat assignment

Added the booking venue's uploaded **Venue Map** above the numbered-seat picker in **Public Customers → Assign Missing Seats**, using the same `events.venues[].imageUrl` source as the public ticket page. The full image preserves its aspect ratio and scales up to 700 px wide. Missing image configuration omits the image section. The transient image map reuses the existing selected-event document read, resets on event changes, follows its stale-load guard and renders only for a booking in that selected event. No extra read, user step, live-status overlay, backend/API/schema change or assignment/payment/seat/capacity/email behavior change. Updated architecture, both ticketing guides and the [manual walkthrough](PUBLIC_CUSTOMERS_SEAT_ASSIGNMENT_WALKTHROUGH.md#venue-reference-image-above-the-picker).

Verification: changed-file lint has zero errors and the existing fetchCustomers effect-dependency warning. The already-running frontend compiler reports warnings with no errors; the edited page has only that same existing warning. Whitespace and standards/spec/hygiene/conditional-branch review passed: new state and derived image value are declared/used, booking/event guards cover the image branch, missing images leave the picker intact, and no identifiers were removed. This reversible presentation addition was checked through source review/lint/compiler diagnostics; no new tests or browser were run. Rendered layout and normal test-booking saving remain owner manual acceptance. No start/build, install, live database write, email/provider action, deployment, commit or push; unrelated changes are preserved.

## 2026-10-26 — Amber image markers for tickets awaiting seat assignment

Added amber hatched tier cards beside the numbered map in both **Download image** and every bulk ZIP PNG. Each card displays one unnumbered amber chair symbol per booked/held ticket still awaiting a chair, the booked/held total, already assigned customer-chair count and actual tickets available for sale. For the owner's example, **18 Allegro booked/held − 3 assigned = 15 amber symbols awaiting assignment**, with **63 tickets available for sale**. The original numbered chairs retain their status colours; no arbitrary seat is assigned or marked amber. Cards appear only for positive awaiting demand, align beside their tier where seat-number coordinates are available, stack without overlap and extend PNG bounds when needed. The legend adds **Awaiting assignment**; no-demand images retain their prior dimensions and legend.

The shared renderer derives the count from existing `capacityRows.reserved` minus distinct `booked`/`reserved`/`locked` chair labels in that tier. Blocked chairs do not satisfy customer demand, duplicate aliases are counted once and sold-out-tier greying does not manufacture assignments. Missing/invalid booked/held quantities stop image creation rather than hiding demand. Both single and bulk paths already provide the necessary fields; no new data entry, query, API/backend, dependency, collection/schema/index/rule, inventory/payment/assignment/email change. Updated architecture, both ticketing guides, SVG contract and the [owner walkthrough](SEAT_OCCUPANCY_LAYOUT_WALKTHROUGH.md#amber-reservations-awaiting-seat-assignment).

Verification: **41/41 tests passed** (20 snapshot, 8 bulk, 13 capacity), including the exact 18/3/15/63 scenario, non-mutating chair colours, blocked-chair exclusion, alias deduplication, empty-card omission, sold-out behavior, stacked panel geometry/bounds, invalid quantities and amber content reaching the bulk PNG renderer. Changed-file ESLint and whitespace checks pass. The already-running frontend compiler reports warnings with no errors and no diagnostics for the edited utilities. Standards/spec/hygiene/conditional-branch self-review passed: new constants/helpers/locals/exports are declared and used; zero-demand, positive-demand and invalid-demand branches remain consistent; no identifiers were removed. Existing CRA/Browserslist and Jest delayed-exit warnings remain, with successful command exits. PNG browser rendering/download remains owner acceptance; no browser was launched. No start/build, dependency install, live database write, provider/email call, deployment, commit or push; unrelated configuration changes are preserved.

## 2026-10-26 — Download all session seat map images in one ZIP

Added **Download All Session Images** above the Seat Occupancy overview table. It exports every generated competition session for the selected event across all table pages as one PNG per session in an event-named ZIP. Each session reads fresh server seats/capacity separately, reusing the existing SVG snapshot/PNG logic and fetching each venue's drawing once per batch. Images retain availability/greying rules, display time and WIB snapshot labels; unique ordinal filename prefixes prevent collisions. Ungenerated sessions are skipped. Preparation is sequential with progress, duplicate-click protection and cancellation; event changes/unmount discard late results. A failed session is identified and no partial ZIP is saved. Overview Refresh is disabled during preparation. No dialog/buyer lookup is needed.

Reused installed JSZip/FileSaver and the existing admin seat-map endpoint; no new dependency, backend/API, schema/collection, index/rule, data mutation, email or booking/payment/seat-assignment behavior change. Each PNG is a per-session snapshot, not a simultaneous inventory audit. Updated architecture, both ticketing guides and the [owner walkthrough](SEAT_OCCUPANCY_LAYOUT_WALKTHROUGH.md#download-all-session-images).

Verification: **32/32 focused checks passed** (7 bulk, 12 snapshot, 13 capacity). They check ZIP contents beyond one table page, ungenerated exclusions, collision-safe names, SVG caching versus independent inventory, sold-out greying, failure identity/no partial return, missing-map validation, cancellation and immutability. Batch tests substitute PNG rendering and database/API inputs; no local browser was launched. Changed-file lint has zero errors and the existing Seat Occupancy fetchData effect-dependency warning. The already-running compiler reports warnings without errors. Standards/spec/hygiene/conditional-path self-review passed: all new state/refs/helpers/imports are declared/used; success/error/cancel/event/unmount paths discard stale output and reset current-job progress; no identifiers were removed. Existing CRA/Browserslist and Jest delayed-exit warnings remain; commands exited successfully. No start/build, dependency install, live database write, provider/email call, deployment, commit or push. Real browser rendering/download and deployed access remain owner manual acceptance; unrelated work is preserved.

## 2026-10-26 — Send the rundown to any email with a general greeting

Added **Send to Any Email** inside the existing **Email Assigned Registrants** modal supplied by `AdminContent.js`. Staff enter one recipient address and review a general **Hello,** email preview plus the existing approved PDF before confirming. The address is used once and is not saved as a contact. Existing bulk and selected-row resend greetings stay personalized.

The new staff-protected `sendToAddress` endpoint reuses single-send validation, transactional UUID reservation, outcome recording and a three-minute per-destination cooldown. It requires enabled client delivery, the approved exact PDF revision, its durable approved dummy receipt and no unfinished bulk campaign, while allowing a tested version before a bulk campaign exists. General audit records use `kind: general` and a destination hash in the existing `resends` subcollection; no raw entered address, new collection, rules/index or migration. Parent counts, saved recipients, original deliveries, registrations, assignments and ticketing data remain unchanged. Updated architecture and the [manual walkthrough](GROUP_ANNOUNCEMENT_EMAIL_WALKTHROUGH.md#send-to-any-email-with-a-general-greeting). Backend release/restart is required before or together with the frontend.

Verification: **59 backend offline audits and 29 frontend callback/API tests passed**, including general greeting/preview, exact attachment, no registrant selection, validation, approval/runtime gates, active campaigns, concurrent/replayed requests, cooldown, uncertain/rejected delivery and preserved bulk state. Changed-file ESLint, backend syntax and scoped whitespace checks pass. Standards/spec/hygiene/conditional-path self-review passed: shared single-send wrappers remain defined, all new state/callbacks are declared and used, and loading/error/close/completion paths are consistent. The existing frontend compiler reports no errors and no warnings in edited files; unrelated existing warnings remain. A whole-frontend whitespace scan also found an unrelated concurrent edit in `ModalEvent.js`, left untouched. Browser appearance and real inbox delivery remain owner acceptance. No browser/start/build, real email, live data write, deployment/restart, commit or push was performed; unrelated changes were preserved.

## 2026-10-26 — Diagnose failed Paper.id checkout for two public orchestra attempts

Production-log follow-up: reproduced the exact same-key `Previous checkout attempt is failed` rejection using the actual repository and offline fixture. The frontend preserves/reuses its key after terminal errors, so repeated same-tab submission can remain tied to the failed booking. Supplied logs also show Paper.id customer-phone validation HTTP 400 errors and seat-read requests missing venue/session. They lack booking IDs/timestamps; the phone errors cannot be attributed to this buyer, whose saved phone maps to digits under current code. Her three saved ECONNRESET failures remain independently confirmed. Recorded the recovery gap and evidence limits in the audit report; no application or live-state change.

Follow-up at 14:57–14:58 UTC: a third matching attempt, `avEeiOzIjiPVyQt3eFeo`, also failed after approximately 121 seconds with the same connection reset and no saved invoice. The hosted API independently confirms failed status. The actual checkout API wrapper reproduced the second screenshot's generic message for browser timeout and gateway-without-message responses, while preserving a backend JSON error message (three offline assertions passed). Its 90-second client timeout can precede the 121-second backend failure. Exact network cause and client transport response remain unverified; a new browser has not resolved the incident. No application or live-state changes were made. See the report's follow-up section.

Read-only production inspection of `1WTxXajgCFOz1DJoM9CJ` found `paymentStatus: failed`, no saved invoice ID/link, and `Failed to initiate upload: read ECONNRESET`. A bounded exact-email query found an earlier matching purchase, `S7JgyQ45PMtyUQzprOv3`, with the same failure. Both three-Presto purchases failed after about 121 seconds and retain their reservations with provider outcome unknown. No payment receipt was found for the supplied booking. Traced the screenshot to the pending same-key HTTP 202 response and the email badge to one-shot pending data; neither proves an issued invoice. Current source displays NOT APPLICABLE for a failed booking's paid-confirmation email. No application or live-state changes were made. Both attempts need provider reconciliation before intentional release/retry. Five existing checkout-failure checks and three focused unknown-outcome repository checks passed; the older frontend response probe was blocked by an existing missing Babel file. [Evidence, timeline and verification limits](audits/PAPER_CHECKOUT_CONNECTION_RESET_2026-10-26.md).

## 2026-10-26 — Pre-push backend tests run each runner on its own files

The `pre-push` hook failed in `apcs_service`: Jest 30 collects `.test.cjs` files, so the three `node:test` script tests (two from `add orchestra session`, one from the seat map work) were reported as "must contain at least one test", with open-handle warnings. `apcs_service/package.json` now excludes `scripts/` from Jest, and `npm test` also runs `npm run test:scripts` (`node --test scripts/*.test.cjs`), so script tests stay in the push gate. Verification: the full hook exits 0 with backend Jest **4 suites / 40 tests**, script tests **14/14**, and frontend **33 suites / 460 tests**. No test was changed or skipped. Documented in [TESTING.md](TESTING.md#pre-push-unit-tests).

## 2026-10-26 — Download a session seat map image from Seat Occupancy

Added **Download image** to **Seat Occupancy → View Layout**. It saves a PNG of the venue's uploaded SVG with this session's unavailable seats greyed (booked, reserved, locked, blocked, or tier with zero tickets left), plus venue/date/time, tickets left, snapshot time and a legend. New admin-only endpoint `GET /venue-settings/:eventId/:venueId/seat-map` returns the SVG because Firebase Storage blocks browser reads (no CORS headers; checked for www.apcsmusic.com, apcsmusic.com and localhost:3000). New [seat map SVG contract](SEAT_MAP_SVG_CONTRACT.md) and `scripts/normalize_seat_map_svg.js` to add seat IDs to designer files. Prepared Behring (76 seats) and Titan (187 seats) files in `docs/seat-maps/`; the owner uploads them in Venue Settings. Owner correction: Behring's 15 seats drawn grey are a team blocking decision and stay grey. The script now only adds `id` attributes (both files are identical to the live files apart from ids) and lists drawn-grey seats; all 15 are blocked in all five Behring competition sessions. Checked that replacing a venue image during live, published sales changes only that venue's `label`/`imageUrl` (image-only save path confirmed with the live seat rows in a temporary form test), and no checkout, payment, email, seat, capacity, assignment or schedule data.

Verification: frontend full suite **33 suites / 460 tests passed** (12 new snapshot tests, 1 new API test); backend jest **40 passed** including 6 new `VenueSeatMapService` tests; `node --test scripts/*.test.cjs` **14 passed** including 6 new normalization tests (after the owner correction that keeps drawn-grey seats). The Jest "must contain at least one test" report for these script files is resolved in the pre-push entry above. The real download path fetched both live SVGs. With live seat data of 14 Nov sessions, the Titan image greyed exactly the 23 booked seats and the Behring image the 24 taken chairs plus all Allegro chairs when Allegro was set to 0; rendered images checked visually. A mutation removing the sold-out rule failed its test. Changed-file ESLint: zero errors; three existing warnings (SeatOccupancy `fetchData` dependency, `apis/index.js` unused `patchRequest` and duplicate `payment` key). The PNG step uses canvas and was not run in a browser; the owner verifies it with the [walkthrough](SEAT_OCCUPANCY_LAYOUT_WALKTHROUGH.md#download-image). No start/build, dependency install, upload, data write, deployment or commit.


Added **Actual ticket availability** above the map in **Seat Occupancy → View Layout**, showing total slots, booked/held tickets, blocked slots and actually available slots for Presto and Allegro in the selected venue/date/time. Buyers without the seat-selection add-on or assigned chairs remain counted. Zero capacity shows **Fully booked / unavailable**; excess demand is flagged for review. The explicit **Refresh layout & availability** action reloads the snapshot, and existing block/unblock reloads refresh it automatically.

The frontend reads the current event/venue configuration and exact existing checkout capacity counter from the server. It subtracts saved reservations and operational blocks from configured tier capacity, preserving retained reservations regardless of missing chairs or local expiry. Only an absent counter invokes the existing exact session-scoped legacy booking bootstrap predicate, in server-read pages of 200. Read/configuration/count errors show an unavailable warning rather than a misleading sale count. Existing request guards discard stale responses after closing or switching event/session. No backend, schema/collection, rules/index, payment, seat ownership, assignment, cancellation, email or orchestra behavior changes. Updated architecture, both ticketing guides and the [owner walkthrough](SEAT_OCCUPANCY_LAYOUT_WALKTHROUGH.md#actual-ticket-availability).

Verification after resuming from the owner's PC crash: **13/13 focused capacity tests passed**; changed-file ESLint has **zero errors and one pre-existing Seat Occupancy fetchData hook-dependency warning**. Tests cover unselected tickets, authoritative retained counters, legacy payment/cleanup states, expired local holds, blocked slots, current configuration, oversubscription, invalid numbers, immutability and session identity. Jest exited successfully after its delayed-exit warning; tooling also reports the existing CRA Babel dependency/Browserslist warnings. Whitespace and standards/spec/hygiene/conditional-branch self-review passed: all new state/helpers/imports are defined and used, no identifier was removed, reset guards cover open/close/event/refresh, and success/error/loading branches remain consistent. No running frontend dev server was found after the crash, so no runtime compiler status is claimed. Rendered UI and live Firestore access remain owner manual acceptance. No browser, start/build, dependency install, live database write, provider/email action, deployment, commit or push was performed; unrelated work is preserved.

## 2026-10-25 — Pending-only buyer contact corrections

Added **Edit Buyer Contact** to pending ticket bookings in `PublicCustomersList.js`, prefilled with buyer name, email and phone. The protected backend endpoint validates a strict field whitelist, rereads the event/pending status transactionally and rejects competing contact edits. It updates only existing `buyerName`, `userName` (the compatibility alias), `userEmail` and `userPhone`. Identical pending retries acknowledge the saved correction without another write. UI/API acknowledgements are checked, duplicate saves are synchronously guarded, save errors preserve drafts, save blocks dismissal/field edits/event switching, and a successful save refreshes the booking list. Documentation-only customers retain their separate editor.

The owner explicitly confirmed APCS-booking-only scope: existing Paper.id invoice contacts are unchanged; future APCS emails use corrected booking details. Saving sends no email and changes no payment/delivery flag, invoice ID, checkout key/fingerprint, session, ticket/add-on/price, assigned seat, physical ownership, capacity, orchestra assignment, redemption or registrant/announcement contact. Updated the glossary, architecture, both ticketing guides and [owner walkthrough](PUBLIC_CUSTOMERS_BUYER_CONTACT_WALKTHROUGH.md). No collection, field, rule, index or migration was added. Backend release/restart is required before or with the frontend.

Verification: **155 offline booking/contact/payment/seat regression checks**, **39 existing authentication/alternate-email checks**, and **12 frontend API checks passed**. Tests cover pending-only enforcement, invalid data, field injection, stale edits, transaction retry after payment, failed commits, legacy aliases, identical retries, preserved checkout idempotency/invoice, corrected confirmation input, original-chair payment fulfillment, subsequent paid-only numbered seat assignment, fresh authentication and mismatched/lost acknowledgements. These use substituted database/provider/mail, not live services. Changed-file ESLint reports zero errors and three pre-existing warnings (Public Customers hook dependency, API unused patchRequest and duplicate payment key); backend syntax and whitespace checks passed. Standards/spec/hygiene/conditional-path self-review passed: all new state/helpers/imports are declared and used, no identifiers were removed, and pending/non-pending/documentation/loading/error branches are consistent. No running frontend dev server was found. Browser layout, deployed behavior, real contention/payment and inbox acceptance remain manual. No browser/start/build, live database write, provider/email call, backend restart, deployment, dependency install, commit or push was performed; unrelated work is preserved.


## 2026-10-25 — Filter buyers needing seat assignment

Public Customers now offers **All Seat Assignments → Needs seat assignment** beside the payment filter. It shows paid (`PAID`/`paid`) bookings with missing numbered seats, using the same `getMissingSeatCount` rule as the existing badge. Partially assigned purchases remain visible; free-seating, Masterclass-only and documentation-only purchases are excluded. Search and payment filters combine with this filter before pagination, so Pending or Expired produces no matches while Needs seat assignment is selected. Changing the filter resets to page one; switching events resets all filters; Refresh retains them. The gold missing-seat booking count remains event-wide. Filtering uses already-loaded rows and changes no Firestore queries, stored data, assignment API, payments, seat ownership or email behavior. Choose All Seat Assignments to restore the unfiltered seat view. See [manual checks](PUBLIC_CUSTOMERS_SEAT_ASSIGNMENT_WALKTHROUGH.md#filter-buyers-needing-seat-assignment).

Verification: changed-file ESLint reports zero errors and one existing fetchCustomers hook-dependency warning. Standards/spec/hygiene/conditional-path source review passed: new state is declared and used, both filter options and pagination/event reset paths are consistent; no identifiers were removed. No running frontend dev server was found. UI acceptance remains manual; no browser, start/build, commit or push was used.

## 2026-10-24 — Hide teacher names on public booking cards

Removed the teacher-name row from performance cards in `PublicTicketBookingPage.js`, for both winner and public performance selection. Existing teacher-name search remains available. The selected registration, assigned session and checkout payload are unchanged; no backend or database change is required. Static JSX parsing and standards/spec/hygiene/conditional-branch review passed; no variables/imports were removed or added. Owner acceptance: open both buyer modes, confirm cards omit the teacher row, then select a performance and confirm its venue/session still appear. Browser verification remains manual.

## 2026-10-22 — Search group announcement recipients by email

Extended the existing modal search to match saved recipient email as well as performer name. The input now reads **Search by registrant name or email** and supports case-insensitive partial/full addresses, domains and combined name/email terms. Filtering uses already-loaded rows; pagination reset, counts, clear/reset behavior, individual resend identity and full-roster bulk delivery remain unchanged. No new backend/database request or data mutation. Updated architecture and the existing owner walkthrough. All 23 existing frontend callback/API checks and changed-file lint pass. The running compiler has no errors or warnings for the edited file; unrelated existing warnings remain. Standards/spec/hygiene/conditional-path self-review passed; all filter values/imports remain declared and no identifier was removed. Rendered UI remains owner verification. No browser, real email, prohibited start/build, commit or push.

## 2026-10-21 — Send an individual rundown once to a different email

Made **Email** editable in the selected-recipient resend dialog, prefilled with the saved campaign address. Staff can replace it and send one personalized rundown/PDF to that address without changing registration contacts, campaign snapshots/history, ticket buyer emails or bulk counts. Cancel/success clears the input; validation and send errors retain it. Backend validation accepts one plain mailbox, uses the destination only in memory and echoes it for exact frontend acknowledgement. Only a SHA-256 destination fingerprint is added to the existing attempt receipt to keep retries bound to the requested destination; the typed address is not stored in Firestore. Existing cooldown and no-auto-retry behavior remain.

An explicit preview capability disables the new resend against an older backend that would ignore the address field. Normal backend release/restart and recipient refresh are required. **52 backend audits and 23 frontend checks pass (75 total)**, including original-address compatibility, one-time destination scope/non-persistence, invalid addresses/headers/lists, immutable original records, retry destination binding, old receipt compatibility, provider acknowledgement mismatch, cancellation/draft reset and old-backend gating. Changed-file lint, backend syntax and whitespace checks pass. The running frontend compiler reports no errors and no warnings for edited files; unrelated existing warnings remain. Standards/spec/hygiene/conditional-path review passed: new state/helpers/fields are defined/used, the controlled child modal guards all error/loading/close paths, the existing bulk confirmation still uses its modal instance, and no removed declaration remains referenced. Updated architecture, both ticketing guides and the [owner walkthrough](GROUP_ANNOUNCEMENT_EMAIL_WALKTHROUGH.md#send-once-to-a-different-email-address). No browser, actual email, live database write, prohibited start/build, backend restart, deployment, commit or push; unrelated work is preserved.

## 2026-10-21 — Search recipient names in the group email modal

Added a clearable **Search by registrant name** field above the group announcement recipient table. It filters the already-loaded performer-name greetings locally, ignores capitalization and surrounding whitespace, and requires every typed word to appear in the row's combined name. This finds individual performers within an ensemble's combined contact row. A matching/total email-row count and explicit no-match message clarify results. Search changes and recipient refresh reset pagination to page one; refresh preserves the query, while closing/reopening or switching events clears it.

Filtering is display-only. Individual resend still uses the exact selected saved key/address, while bulk sending still uses the complete reviewed recipient snapshot and fingerprint. The bulk confirmation now explicitly includes recipients hidden by search. No new API/database request, backend/schema or email-content change. Existing frontend callback/API checks and changed-file lint pass; running compiler status and standards/spec/hygiene/conditional-path review were checked. No identifier was removed; new state/derived values/imports are defined and used. Manual UI acceptance is in the [group email walkthrough](GROUP_ANNOUNCEMENT_EMAIL_WALKTHROUGH.md#search-for-a-registrant). No browser, real email, prohibited start/build, commit or push.

## 2026-10-21 — Resend the rundown to one selected recipient

Added **Resend Email** to each recipient row in the group announcement modal embedded by `AdminContent.js`. The confirmation identifies the saved registration, performer(s), email and PDF and sends only that row. It becomes available after the same-version saved campaign completes, retaining approved-PDF/dummy/runtime gates. The existing bulk action and its counts/snapshot are preserved. The authenticated backend resolves the address from saved chunks, reserves an idempotent request before SMTP and enforces a three-minute same-recipient cooldown across staff sessions. Rejected/uncertain sends never auto-retry; interrupted attempts require a provider check.

Verification: **47 backend audits and 20 frontend callback/API checks pass (67 total)**, including one-recipient scope, immutable bulk state, forged-address rejection, incomplete campaign/version/dummy/runtime guards, duplicate requests across restarts, cross-staff cooldown, independent rows, SMTP ambiguity and persistence failures. Changed-file frontend lint, backend syntax and whitespace checks pass. The running frontend compiler has no errors and existing warnings outside the edited files. Standards/spec/hygiene/conditional-branch self-review passed: all new state/helpers/imports are declared and used, busy controls cover resend/loading/close/dummy/bulk paths, and no identifier was removed. Updated architecture, both ticketing guides and the [owner walkthrough](GROUP_ANNOUNCEMENT_EMAIL_WALKTHROUGH.md#individual-resend-after-the-campaign-finishes). Frontend/backend release and normal backend restart are needed; rendered UI and actual provider/inbox acceptance remain owner checks. No local browser, prohibited start/build, dependency install, live email/database write, backend restart, deployment, commit or push; unrelated work is preserved.

## 2026-10-19 — Enable assigned-registrant bulk email worker

Enabled the ignored local backend worker flag and restarted the existing port-8080 backend with its inherited environment and production database target preserved. Verified the exact current email/PDF already had a saved dummy approval and no runnable campaigns existed. Applied only the missing live campaign deny/fallback exclusion to the existing deployed rules; the new release was verified. Published membership, attendance review, exact-version dummy and final manual confirmation remain enforced. No campaign or email was triggered. Post-restart read-only preview confirmed `bulkEnabled: true`, 254 email recipients, zero contact issues, and 250 registrations (249 attending, one not attending). The owner was alerted to review the included non-attending registration before confirming; attendance remains informational. The full check took 47 seconds and the unauthenticated endpoint correctly returned 401. All 40 backend audits pass. See [activation and rollback](GROUP_ANNOUNCEMENT_EMAIL_WALKTHROUGH.md#19-october-2026--backend-worker-enabled). No application identifiers/imports/conditional branches were changed; standards, scope and hygiene review passed. No prohibited start/build, browser, commit or push.

## 2026-10-19 — Attendance summary before sending group emails

- Added a first-banner **Total not attending** count with Attending, Not imported, Unavailable and total registrations in the assigned-group email modal. It uses strict top-level `willAttend` values and counts each registration/ensemble once regardless of contact count or duplicate group membership. Unknown and missing data stay distinct from an explicit non-attendance confirmation. Invalid/incomplete summaries reject the preview instead of silently showing zero.
- Fresh previews reuse the existing exact grouped-registration reads. Saved campaigns keep their frozen recipients and read unique saved registrations in batches of six only for current attendance on opening/recipient refresh; progress-only polling adds no registration reads. This is informational: no attendance filter/new send restriction, recipient/hash/content-revision change, registration/group write, campaign snapshot mutation or worker change. No schema/rules/index/migration is added.
- Verification: **40/40 backend and 16/16 frontend tests passed (56 total)**. Coverage includes registration-level counting, true/false/unknown/missing/source-event flags, live refresh with unchanged recipient hashes, saved snapshot preservation and no preview writes, actual banner text and fail-closed preview validation. Changed-file lint, backend syntax and whitespace checks pass. The running compiler reports no errors and one existing Public Customers hook-dependency warning. Standards/spec/hygiene/conditional-path self-review passed: every new helper/local/import is declared and used, no symbol was removed, and all preview/loading/error/saved-campaign branches keep summary data defined or hide it until validated. Updated architecture, both ticketing guides and the owner walkthrough. Release frontend/backend together and restart backend normally. No browser/start/build, real email, live database write, deployment, commit or push; unrelated work is preserved.

## 2026-10-19 — Bold rundown date, venue and team closing

- Bolded `14–15 November 2026`, `Titan Center, Bintaro` and the closing `APCS Team` in the shared rundown HTML. “at” and “Best regards,” stay regular, and the team remains on the next line. Existing bold performer greeting and HTML escaping remain intact. Plain-text wording, PDF, branding and recipient/queue logic are unchanged. The new content revision requires another dummy test after backend release/restart.
- Updated the existing exact-copy audit assertions and owner walkthrough. **36 focused backend checks**, syntax and whitespace checks passed. Standards/spec/hygiene/conditional-path self-review passed: the new local HTML variable is declared/used, no declarations were removed, and existing assertions verify escaped names, unchanged plaintext and the exact unbolded “at” separator. No real email, browser/start/build, database mutation, deployment, commit or push; unrelated work is preserved.

## 2026-10-19 — Preserve other expired reservations during late-payment recovery

- Diagnosed `hxfzh9Cxa459dFIDACI1` read-only and reproduced the exact capacity-counter error twice against copied records. Its one unselected Allegro ticket needs capacity. Ordinary session demand was 25, while another expired purchase still retained two original active canonical chair owners, explaining the saved counter of 27. The recovery calculation omitted that other expired hold.
- Added recovery-only verification of other expired reservations against their complete ticket quantity, exact capacity pool, distinct original selected chairs/physical keys, matching active canonical ownership and original session/layout/tier. Verified holds contribute to the protected baseline; other bookings, seats, owners and cancellation/payment state are never written. Released/reassigned ownership is not counted twice. Partial/malformed/unproven holds, unrelated drift, chair/block conflicts and overcapacity continue to reject atomically. Extra ownership reads are bounded to 400 keys, with bounded original-chair reads inside the existing transaction. Shared checkout/cancellation logic and frontend/schema/index/rules are unchanged.
- Added **18 regression checks**, including the cases that failed before the fix: **67/67 focused checks pass**. The full offline audit has **496 passes and 1 existing unrelated orchestra email-wording failure (497 total)**. A fresh 20:21:31 WIB read-only production snapshot replayed through the real corrected repository produces Allegro 27 → 28 / Presto 11 unchanged, preserves all other records and accepts duplicate recovery without another write. Syntax/whitespace and standards/spec/hygiene/conditional-path self-review pass. Updated architecture, both ticketing guides and the [staff walkthrough](LATE_PAYMENT_RECOVERY_WALKTHROUGH.md). The normal backend release/restart is required before staff retries after checking the unrefunded production payment. No production payment/inventory change, provider call, email, browser, prohibited start/build, dependency install, commit or push; unrelated work is preserved.

## 2026-10-19 — Bold performer name in rundown email greeting

- The shared rundown message now renders **Dear [Performer Name],** with only the performer name bold in HTML, including Alex Example in the preview/dummy and actual recipient names in bulk. Names remain escaped; plaintext wording, subject, APCS branding, PDF, recipient rules and queue controls are unchanged. The formatting changes the version hash, so a fresh dummy is required after backend release/restart.
- Updated the existing offline assertions for bold Alex Example and escaped names, and the owner walkthrough. All **36 focused backend checks passed**, along with syntax/whitespace checks. Standards/spec/hygiene/conditional-path self-review passed; no declarations/imports were added or removed, and both the HTML greeting and unchanged plaintext path remain consistent. No browser/start/build, real email, database mutation, deployment, commit or push.

## 2026-10-19 — Replace group email attachment with supplied 2026 rundown

- Bundled the owner's exact `RUNDOWN APCS THE SOUND OF ASIA 2026 - FINALE ORCHESTRA.pdf` (19 pages / 750,873 bytes) and configured its approved filename/SHA-256 `96876fa74d534f37bdd83b2dd511acf7e54378c37928dc8182e3eaec99ccbefa`. Preview download, fixed-address dummy and future bulk now share those exact bytes. The former 2025 file remains preserved as a blocked-for-client fallback; existing email copy/APCS branding, recipients, queue and worker flags are unchanged.
- Read all pages for date/event references and visually checked pages 1–2. The main schedule identifies 14–15 November 2026; awarding headers still say **15 November 2025** on pages 2, 4, 5, 7, 8, 10, 12 and 14. Reported this concrete supplied-PDF issue to the owner and preserved the file unchanged. No PDF content was edited.
- Verification: **36/36 focused backend offline checks passed**, including actual attachment filename/byte equality, new revision requiring a fresh dummy despite an old-version receipt/client flags, and continued rejection of the old 2025 bytes for client approval. Standards/spec/hygiene/conditional-path self-review passed; backend syntax, exact source/bundle/config checksums and whitespace checks passed. No variables/imports were removed or introduced outside the audited test bindings, and the existing sender paths resolve the configured file without UI branch changes. Updated architecture, both ticketing guides and the dedicated email walkthrough. No frontend code, schema, rules, indexes or migration change; no browser/start/build, real mail, live database write, worker activation, deployment, commit or push. Backend release/restart and a fresh owner dummy review are required before any manual bulk start. Existing unrelated changes are preserved.

## 2026-10-19 — Recover verified late payments on expired competition bookings

- Added **Reconcile Payment** below eligible expired Paper.id receipt-review notices in Public Customers. The modal displays saved buyer/booking/invoice/amount/session/original seats, requires explicit dashboard verification of full unrefunded payment, accepts an optional review note, and disables duplicate submission/dismissal/event switching while saving. Errors retain the review. Successful recovery refreshes the list; Expired-filter rows move to Paid. Order Details displays verifier, invoice and note.
- Added token/whitelist-protected `POST /public-ticket/admin/reconcile-expired-payment` and a Promise-returning repository. One transaction checks unchanged request identity/amount/seats, the matching saved paid receipt, session/layout/tier, every physical alias/owner, other active-booking references, capacity and operational blocks. It marks the booking PAID, chairs/owners booked, capacity counted once and receipt processed/admin_reconciled, with staff/time/note and capacity-before/after audit in existing booking/receipt documents. Historical cancellation metadata remains. Owner selected **stop for staff review** on occupied/blocked original chairs; replacements/forced takeover are excluded. Initial support is version-2 numbered competition Paper.id bookings, without legacy quota/Masterclass/direct-orchestra recovery.
- Capacity supports both fully released reservations and leftover counted holds; the saved total must match other active demand or that demand plus the target. Unknown drift, missing counter, conflicting chairs, mismatched physical blocks or exhausted layout capacity aborts all writes. Duplicate/lost-response retries perform no further inventory change or email. Only the first transition attempts the existing confirmation; failed email leaves payment committed for staff Resend. Uncertain acknowledgement/delivery and process interruption need staff review. Normal admission/orchestra readers use the restored paid entitlement; original quantities, prices, contacts, schedule/assignments and redemption claims remain unchanged.
- A targeted **read-only production** inspection of the reported booking/session confirmed 13 other active Presto tickets and 15 Allegro tickets, with existing reserved counts Presto 16 / Allegro 15. The synthetic three-chair regression therefore verifies keeping Presto at 16 when restoring A5–A7, rather than incrementing it again. No production booking/seat/receipt/capacity was mutated and no provider/email action was performed.
- Verification: **49/49 focused source-executing recovery checks + 22/22 existing frontend Public Customers tests passed (71 total)**. Full backend audit: **478 passed, 1 failed (479 total)**; the sole failure is the existing orchestra-email wording mismatch (`will be sent by email` versus `are sent via email`) in `orchestra-free-seating.audit.cjs`, outside this change. Coverage includes production-shaped partial expiry, full release, original-seat conflicts, mismatched/stale identity/receipt/currency/amount, capacity drift/ceiling, preserved other bookings/blocks, duplicates/callback replay, standard admission allowance, email failures and actual API/UI submission handlers. Syntax/whitespace checks pass. Changed-file lint has zero errors and the three existing fetch-hook/unused-helper/duplicate-key warnings; the running frontend compiler reports warnings only, with no errors.
- The frontend compiler reported warnings/no errors through its development-server WebSocket after the UI changes. The final recheck found port 3000 no longer reachable, so no later compiler status is claimed; the agent did not stop or restart the frontend.
- Standards/spec/hygiene/conditional-path self-review passed: repository errors are awaited/caught, all reads precede writes, external email follows the transaction, new imports/state/helpers are declared and referenced, and documentation/ticket/paid/expired branches remain consistent. No identifiers were removed. Updated CONTEXT glossary, architecture/schema, both ticketing guides and [staff walkthrough](LATE_PAYMENT_RECOVERY_WALKTHROUGH.md). Coordinated frontend/backend release and backend restart are still required; implementation does not execute recovery or diagnose/fix the underlying production cancellation discrepancy. Real contention, hosted permissions/indexes, owner browser checks and inbox delivery remain acceptance work. No browser, prohibited start/build, dependency install, deployment, commit or push. Existing unrelated working changes remain intact and uncommitted.

## 2026-10-19 — Customer time revisions preserve the locked competition schedule

- Added **Add Time Revision / Edit Time Revision** beside the original assigned-time pill in `SessionAssignmentManager`, embedded by AdminContent. Published/ready competition groups accept a separate customer-facing time range, with a visible Customer time tag and Clear Revision. The owner chose booking-page and future/resend-email updates only; saving sends no email. Original group/session controls remain locked. Unsaved ordering/busy operations disable edits; conflicts/network failure retain the draft, and saving prevents event switching/dismissal.
- Added a fresh-token, whitelist-protected `/competition-planning/:eventId/display-time` endpoint. Its transaction checks current published plan/slot/timetable/ordered assignments and a separate display revision, then writes only optional `events.competitionTimeDisplay`. Both checked-in rules protect this field. No schedule revision, groups, assignments, booking/payment, seat ownership, capacity, orchestra allocation or redemption changes; no new collection/index/migration.
- Public performance cards/session labels/review use revised text while canonical session state, seat requests, checkout and retry fingerprints keep the original. Confirmation/resend/alternate-address, manual instructions and hold emails resolve current copy from the booking's own event, preserving saved venue names and existing quantities. Existing emails, provider invoices, generic campaigns/PDFs and independent orchestra times retain their existing content.
- Updated the domain glossary, architecture, both ticketing guides and [owner walkthrough](COMPETITION_DISPLAY_TIME_WALKTHROUGH.md). **30/30 new backend checks and 52/52 frontend tests pass**; the 146-check backend regression selection has 145 passes and the existing unrelated orchestra wording assertion failure. Lint has zero errors and three existing warnings; backend syntax/whitespace checks pass. The running compiler reports warnings only, and its served bundle includes the new feature. Standards/spec/hygiene/conditional-path self-review passed. Browser rendering, deployed rules and inbox delivery remain owner acceptance. No prohibited start/build, browser, production write, live send, commit or push.

## 2026-10-18 — Durable Finale Orchestra bulk campaigns after versioned dummy approval

- Owner clarified **enable bulk after a successful dummy test**, while the supplied 2025 PDF remains **dummy testing only**. Implemented a version-bound backend dummy receipt and a separately configured client PDF with exact SHA-256 approval. The known 2025 bytes cannot be approved even under another filename. The checked-in client config is still empty, and no worker/environment was activated. A dummy with the current file cannot unlock client delivery; a final approved file needs its own successful dummy.
- Added the backend-only `groupAnnouncementCampaigns` collection: event pointer, versioned campaign/receipt, immutable chunks of 100 recipients and per-recipient attempt results. Starting commits the snapshot atomically and returns 202 before SMTP. Stable event/version IDs reuse the same campaign on double click, another browser or lost-response retry. A different version cannot overlap unfinished work. Fresh roster fingerprints/complete contacts gate new campaigns; queued snapshots remain unchanged by later registration/group edits.
- Added an explicitly enabled worker with startup/recovery scanning, local overlap guard, transactional recipient leases, fenced result writes and a durable pacing gap. Browser closure, network loss and normal inactivity logout do not cancel saved work. Pending recipients resume after server restart. Expired/incomplete sends become uncertain and are never automatically retried; late old results cannot overwrite recovery. Changed/missing content pauses delivery until exact-version restoration and explicit resume. No failed/uncertain resend UI is included.
- Added authenticated status/202-start endpoints, background progress and recent-issue display, safe polling cleanup/error handling and latest-progress recovery even when current PDF preview fails. Normal login expiration remains intact. The UI unlocks only after an approved exact-version dummy, configured worker, valid recipients and explicit final confirmation. Emulator bulk is always disabled. Updated both Firestore rules sources to deny client campaign access, including exclusion from the broad staff fallback. No composite index or existing-data migration is needed; registration/event/booking/payment/seat/assignment/capacity/redemption data is untouched.
- Verification: **36/36 backend offline audits and 14/14 frontend API/actual callback-effect tests passed (50 total)**. Covers same-version dummy/client-PDF gates, fixed test mailbox, atomic snapshots, duplicate/lost-ack starts, worker concurrency, restart and persistence-failure recovery, late-result fencing, pacing, artifact-change pause/resume, runtime/emulator guards, rule exclusions, real page start/dummy/status callbacks, polling cleanup and login/network errors. Changed-file frontend lint is clean. Running compiler reports no errors and the same eight existing unused-variable warnings. Backend syntax and root/frontend/backend plus new-file whitespace checks pass; targeted CRLF-only whitespace on the two new startup lines was corrected without normalizing unrelated code. Standards/spec/hygiene/conditional-path self-review passed: all imports/state/handlers are declared and used, removed references remain absent, guarded campaign acknowledgements cannot crash conditional branches, SMTP is outside transactions, and existing ticketing writes are untouched. Updated architecture/schema, both ticketing guides and the complete release/recovery walkthrough. No browser, start/build, real email, live database mutation, dependency installation, deployment, commit or push. Existing unrelated working changes are preserved. Release backend/frontend/protected rules together; provide the final client PDF and configure the intended worker before actual client acceptance.

## 2026-10-18 — Exact Finale Orchestra copy and fixed owner dummy

- Replaced placeholder email text with the owner's exact subject/body, retaining shared APCS header/footer. Scoped this APCS2026 template to APCS2026. Replaced the arbitrary test-address input with **Send Dummy to renaldolouis555@gmail.com**; the backend ignores any supplied alternate recipient and uses fictional Alex Example without reading registrant contacts.
- Bundled the exact named `Program Notes - Fixed.pdf` from the parent APCS folder, with matching SHA-256. Inspected its 14 pages and rendered its cover: it is the **1–2 November 2025 / Jakarta Intercultural School** program, conflicting with the supplied **14–15 November 2026 / Titan Center** email. The modal marks it test-only. Client bulk remains disabled on frontend/backend; no real mail was sent.
- Traced session expiration to the existing 60-minute inactivity timer and HTTP-401 redirect. These security controls are unchanged. A durable server-side campaign has been recommended for independent progress/recovery; owner design/activation clarification remains pending, so no queue/worker/collection/rules change or claim of logout-safe bulk delivery is made yet.
- Verification: **14/14 backend offline audits and 4/4 frontend API tests** passed. Changed-file lint reports zero errors/warnings; the running frontend compiler reports no errors and the same eight existing unused-variable warnings outside the new component. Backend syntax and root/frontend/backend whitespace checks pass. Standards/spec/hygiene/conditional-path self-review passed. Updated architecture, both ticketing guides and the dedicated walkthrough. Removed `draftMessage`, `testEmail` and `setTestEmail` have no stale code/test references. No browser, start/build, real email, deployment, commit, push or database mutation.

## 2026-10-18 — Assigned-group announcement draft, preview and test

- Added **Email Assigned Registrants** to AdminContent's embedded assignment toolbar, using the board's selected event. The dark modal shows published competition contacts, contact issues, APCS-branded placeholder congratulations copy and one downloadable placeholder PDF. Tests use Alex Example and only the staff-entered address. The owner explicitly chose published competition groups only and bulk disabled while marketing prepares final copy/PDF.
- Added authenticated/whitelist-protected preview/test routes and a server-side 409 block on bulk `/send`. Preview reads existing event/public assignment keys and exact assigned registration documents in batches of six, with current performer contacts and explicit guest provenance. Same-address performers combine within a registration; different registrations remain separate. No database writes/new collections/schema/index/rule changes or booking, seat, payment, assignment, capacity or admission changes. Final bulk execution/confirmation/delivery tracking awaits approved content and further implementation.
- Verification: **13/13 backend offline audits and 4/4 frontend API tests** passed. Frontend lint reports zero errors and eight existing unused-variable warnings; the running frontend compiler independently reports the same warnings and no errors. Jest's open-handle diagnostic identifies the existing `@babel/plugin-proposal-private-property-in-object` warning timer; the diagnostic rerun passes with forced exit. The one-page placeholder PDF was rendered and visually inspected. Standards/spec/hygiene/conditional-path self-review passed: all new imports/state/helpers are declared and used, no identifiers were removed, saved membership is authoritative, and test/bulk paths cannot use real recipients automatically. Updated architecture, both ticketing guides and [manual walkthrough](GROUP_ANNOUNCEMENT_EMAIL_WALKTHROUGH.md).
- No browser, prohibited start/build, real email, live database mutation, deployment, commit or push. Release frontend/backend together and restart the backend through the owner's normal workflow. UI and inbox acceptance remain manual. Existing unrelated changes are preserved.

## 2026-10-18 — Paid documentation-only customers in Public Customers

- Added **Add Documentation Customer** for a required name and optional multiline note. The owner selected **already paid only**, so rows always show **PAID**, **Documentation only**, **No seat**, and email **NOT APPLICABLE**. **Edit Customer** corrects name/note; payment cannot be changed. Entries join the selected event's name/payment filters and pagination. Amount is **Recorded offline** because no amount is collected.
- Added the separate `documentationCustomers` collection and frontend service. Event-scoped reads use pages of 200 under existing checked-in whitelist permissions. Transactions check event existence, immutable event/type/paid/no-seat markers and the expected revision. A create form retains its auto-ID across failed acknowledgements; identical retries reuse the saved record. Saving blocks repeated submission, dismissal and event switching. Errors retain drafts, late loads are ignored, and documentation-read failure warns while ticket bookings remain available. Stored fields include name/note, event, fixed markers, revision, staff UIDs and server timestamps.
- Traced protected seat assignment, orchestra grouping/headcounts, redemption, planning active-booking checks, sweepers/payment recovery and Seat Occupancy to their existing booking/receipt collections. No documentation record enters `publicBookings`, registrations/session assignments, inventory, ownership, capacity, checkout keys, claims, receipts or redemptions. The missing-seat badge still uses ticket state only. Documentation rows have separate edit/details branches and no booking settlement, cancellation/deletion, seat or email action. Equal document IDs across the two sources have distinct table keys. No ticket/backend/payment logic or access rule changed.
- Verification: **67/67 frontend tests passed** across documentation write isolation, actual page handlers/renderers, email status, checkout and redemption. The **11 page tests passed again** after a test-only lint naming correction. Four existing offline backend audit suites (`public-ticket`, `ticketing-followup`, `ticket-redemption`, `competition-planning`) passed. Five changed/new JS/JSX files parse; whitespace checks pass. Final ESLint has zero errors and the existing page fetch-hook warning. Removed `orderBy` and renamed test-variable references have no stale usages. The existing port-3000 compiler reported **warnings, no errors** through a read-only development-server WebSocket connection. CRA dependency/outdated Browserslist and Jest delayed-exit notices remain toolchain diagnostics; test processes exited successfully.
- Standards/spec/hygiene/conditional-path self-review passed: imports/state/handlers are declared, both record types' branches are consistent, transactions are isolated and failure/stale-load paths are covered. Updated the glossary, architecture/schema, both ticketing guides and [owner walkthrough](DOCUMENTATION_CUSTOMERS_WALKTHROUGH.md). Frontend release is sufficient for this feature; no new backend endpoint/restart, rule change, migration or index definition. Browser UX, deployed permissions, real persistence and live contention remain owner acceptance. No production/database mutation, provider/email request, browser, prohibited start/build, dependency installation, commit or push. Existing unrelated work is preserved and changes remain uncommitted.

## 2026-10-18 — Published reorder: ticketing regression follow-up

- Traced discovery and checkout to registration identity plus the unchanged venue/date/session key; checkout rechecks the same membership inside its reservation transaction. Sale gating uses schedule status, which reorder preserves. Orchestra allocations and redemption use their existing registration/booking/allowance identities rather than performance position.
- Added four integrated offline tests using the real planning, checkout, payment, orchestra and redemption repositories in one isolated fixture: winner/public-competition × Paper.id/manual payment. All pass through pending-booking reorder, unchanged discovery, idempotent replay, payment/seat fulfillment, orchestra allocation, admission claims, another reorder after redemption, excess-claim rejection and subsequent checkout. Exact-record comparisons protect all booking/inventory/claim records during reorder.
- Full suite: **363 passed, 1 failed (364 total)**. Sole failure is the pre-existing unchanged orchestra-email wording assertion (`will be sent by email` versus `are sent via email`); its test and service are unchanged from backend HEAD. No implementation/safety assertion was altered. No new production-code changes, live DB/provider/email/browser calls, startup/build, deployment, commit or push. Source tracing plus offline regression found no reorder-related ticketing regression; deployed/UI/concurrency acceptance remains with the owner. Evidence is in [the updated walkthrough](PUBLISHED_GROUP_ORDER_WALKTHROUGH.md#18-october-2026--ticketing-regression-follow-up).

## 2026-10-18 — Public Customers payment status filter

- Added **All Payment Statuses, Expired, Pending and Paid** beside search in `PublicCustomersList.js`. Paid matches both `PAID` and `paid`; search/status combine before pagination. Status changes reset page 1, event changes reset both filters/page, and empty results explain the filters. The seat-assignment badge remains event-wide. All statuses retains failed bookings; the existing archived-test exclusion remains.
- Reuses existing selected-event data entirely in memory; no new backend/Firestore operation, schema/index/rule, customer input or payment/seat/action changes. Updated both ticketing guides, including owner browser walkthrough.
- Verification: focused ESLint and whitespace checks passed with zero errors and two pre-existing component warnings (unused `orderBy`, fetch-effect dependency). The running frontend compiler reports warnings only, with no compile errors; additional existing warnings concern API helpers/duplicate key and the assignment manager. Standards/spec/hygiene/conditional-path self-review passed: filter state/setter are defined and used, combined filtering precedes table pagination, empty/nonempty paths are consistent and no identifiers were removed. Browser acceptance remains with the owner. No browser, start/build, deployment, commit or push; existing unrelated edits are preserved and changes remain uncommitted.

## 2026-10-18 — Reorder performers inside published competition groups

- Enabled dragging existing registrant cards inside their own published/ready performance group, with **Save Order**, Discard and existing unsaved-event-change protection. Published membership, cross-group movement, pool additions, removal/swaps, group settings and attendance edits stay locked. Saving disables dragging/event changes/discard; unsaved ordering blocks seat generation/readiness operations.
- Added fresh-token, whitelist-protected `POST /competition-planning/:eventId/reorder`. A single revision-checked transaction validates exact same-group membership, original published projection, linked slot and public timetable, then synchronizes ordered group IDs and published assignment arrays. Entry metadata and unrelated groups remain intact; schedule lifecycle/timestamps, ticket/seat/payment/capacity/redemption/orchestra/email records do not change. No schema/rules/index/migration change. Existing draft replacement still rejects published edits.
- Verification: **42 backend planning checks + 9 actual frontend-callback/DnD checks + 22 frontend Jest checks passed (73 total)**. Covers published/ready schedules with paid inventory, metadata preservation, stale revisions, invalid membership/scope/projection, atomic rejection, same-group hover, save/network failures, and protected API/export/group regressions. Backend syntax and whitespace checks passed. ESLint: zero errors, three pre-existing warnings (`patchRequest`, duplicate `payment`, unused `handleAutoAssign`). Standards/spec/hygiene/conditional-branch self-review passed; moved declarations have one definition and every new capability/import/handler is declared. No removed symbols or stale references. No frontend port-3000 listener or attached app terminal was available after the crash, so no live compiler result is claimed.
- Updated architecture and both ticketing guides plus [owner acceptance walkthrough](PUBLISHED_GROUP_ORDER_WALKTHROUGH.md). Frontend/backend must be released together and backend restarted normally. No browser, start/build, deployment, live database mutation, email, commit or push. Existing unrelated working changes are preserved.

## 2026-10-18 — Paid booking confirmation to another email

- Added **Send to Another Email** alongside Public Customers' existing Resend button, with a modal showing buyer/booking/saved address and one recipient input. It sends the existing confirmation for paid bookings, including bookings already marked SENT. Cancel/event changes clear the draft; failures retain it, and submission disables repeated sending, dismissal and event switching.
- Added the fresh-token API wrapper and whitelist-protected `POST /public-ticket/admin/send-email-to-address`. Backend validates one plain mailbox, rereads the exact booking and requires confirmed payment. It changes only the in-memory recipient passed to the existing email sender: no buyer/registrant/contact, `emailSent`, payment, inventory or assignment write. No schema, collection, rule, index or migration. The existing Resend path already sends regardless of `emailSent`; its behavior is preserved. Alternate recipients/history are not persisted. Lost responses prompt a delivery check before retrying.
- Verification: **35/35 focused offline checks passed**, covering original/alternate recipients, paid states, single-address/header validation, unchanged booking fields, real admin middleware, fresh-token API, response validation, network/SMTP failures, the real sender's recipient/template inputs and modal submission/error behavior. Full audit run: **312 passed, 2 failed (314 total)**. The unrelated failures are the unchanged orchestra-email assertion expecting `will be sent by email` while current copy says `are sent via email`, and the attendance audit's missing `xlsx` dependency. Their test/service files are unchanged from backend HEAD. No unrelated fix was applied. Backend syntax, full frontend JS/JSX parsing and root/frontend/backend whitespace checks passed.
- Standards/spec/hygiene/conditional-path self-review passed; all new state/helpers/import references are declared and no variable/function was removed. Frontend/backend dependencies are absent and no frontend port-3000 listener is running, so project ESLint/Jest/compiler output was unavailable. Updated architecture and both ticketing guides with the endpoint, resend semantics, release/restart requirement and owner browser/inbox walkthrough. No live mail, database mutation, browser, start/build, deployment, commit or push. Unrelated existing edits are preserved.

## 2026-10-17 — Free-text buyer booking notes

- Added a Note column with **Add Note / Edit Note** and a multiline **Save Note** dialog to Public Customers. Staff can save up to 2,000 characters, Cancel a draft, or clear/save to remove the note. Each booking keeps its own note and shows it directly in the list.
- Reused the existing selected-event read and whitelisted Firebase transaction pattern. Only optional `publicBookings.adminNote` is updated/deleted. Missing/deleted bookings and stale note edits reject safely; failures retain the draft, and saving disables event changes/modal dismissal. No new API, collection, index, rule, migration, customer step, payment, seat or email change.
- Updated architecture and both ticketing guides, including a manual walkthrough. Full-file JSX parsing and **7 offline save-handler checks** passed: exact-field save, empty-note deletion, concurrent edit, missing booking, event mismatch, permission failure and length guard. Checks also preserve other buyers' notes and payment/seat fields. Standards/spec/hygiene/conditional-path self-review and `git diff --check` passed; no variables/functions were removed. Frontend dependencies are absent and no port-3000 listener is running; project lint/test/compiler output is unavailable. Browser/live persistence checks remain with the owner. No app start/build, deployment, commit or push.

## 2026-10-15 — Field-team Excel export of session assignment groups

- The Admin Page assignment board's existing **Export** button now produces a D-day workbook: **Summary** (schedule status/revision, export time and each performance group's venue, date, time, registrant and teacher counts by event, category breakdown, video total versus session length, overrun and unknown durations, plus orchestra attendance groups with planned sessions); **All Performances** (one filterable row per registrant with group, venue, date, time and order); one printable sheet per performance group; and **Orchestra Attendance** when attendance groups exist.
- Registrant columns match the board and Overview: performer/ensemble name, type, ensemble members, event, venue attendance, award, teacher, repertoire, competition category, age category, video duration, city and email. All members export regardless of on-screen search/attendance filters. Unsaved board changes are flagged in the file and a warning toast; the file name includes export date/time. Builder lives in `apcs_web/src/utils/sessionAssignmentExport.js`; no Firestore read, schema, API or rule change.
- Verification: **8/8** new unit tests pass (sheet set, row content/order, group totals, orchestra linkage, unsaved/legacy states, xlsx round-trip, file names). Focused ESLint: 0 errors, 1 pre-existing `handleAutoAssign` warning. No browser, start/build, deployment, commit or push. Owner check: open Admin Page → APCS2026 → **Export**, confirm groups/times/order match the board, then print one group sheet (landscape, header repeats).

## 2026-10-15 — Opening nationality choice for public ticket payment

- Replaced the Step 4 international-payment checkbox with a required **What is your nationality?** modal offering **Indonesian** and **International**. The choice reuses `manualPayment`: Indonesian follows Paper.id with the existing 30-minute window; International receives existing PayNow/bank-transfer instructions and has no automatic expiry. Pending manual inventory stays held until protected staff payment confirmation/cancellation.
- Preserved the choice across buyer/performance/session/cart changes, added a visible **Change** action and review payment-method row, and guarded submission until a choice is made. A fresh visit/refresh prompts again. No nationality database field, new API, backend/payment/seat-expiry change or email-template change is needed. Existing uncertain-checkout keys/fingerprints remain in place.
- Verification: **19/19 focused frontend checkout/API tests passed**, including international mode after performance reselection, required-choice guarding and existing payment/conflict/recovery paths. Focused ESLint and frontend whitespace checks passed; existing toolchain notices remain. Standards/spec/hygiene/conditional-path self-review passed, with no stale `setManualPayment` usages. No listener was found on frontend port 3000, and no app terminal was attached for compiler output.
- Updated both ticketing guides and architecture, including the owner walkthrough for both options, corrections, refresh and all buyer paths. Changes remain uncommitted. No browser, live database/provider/email action, app start/build, restart, deployment, commit or push was performed. Frontend release and owner visual/live acceptance remain open.

## 2026-10-14 — Actionable final-checkout seat conflicts

- Replaced generic production responses for selected competition seats that become locked/booked/reserved/blocked, lose canonical ownership, or conflict with an occupied physical alias. The existing transaction now produces operational **409 / `SEAT_UNAVAILABLE`** with the seat label and guidance to return to seat selection and choose another chair. Exhausted tier capacity returns **409 / `TICKET_CAPACITY_UNAVAILABLE`** with quantity/category guidance. Unexpected internal errors remain generic.
- The current frontend already displays the backend message, so no UI state, navigation or production frontend code was changed. Back still reloads availability at Select Tickets; buyer/cart details and saved attempts are preserved. Replacing a seat uses the existing changed-cart key logic. Validation conditions/order, database writes, ownership/capacity safeguards, both payment modes, provider cancellation and email fulfillment are unchanged.
- Verification: the new offline production-serialization tests reproduced the generic 500 before repair; **294/294 backend offline audits** and **18/18 frontend checkout-handler/API tests** now pass. Checks cover unchanged records/no invoice or timer on rejected conflicts, manual mode, ownership/aliases, capacity, retained buyer state and normal payment after reselection. Updated one existing alias assertion from old wording to the explicit conflict code. Backend syntax, focused frontend lint and changed-file whitespace checks pass. The running frontend compiler reports existing warnings and no errors.
- Standards/spec/hygiene/conditional-path self-review passed: new helper/imports are declared and used, no identifiers were removed, all conflict branches share the safe response, and awaited transaction rejection still settles through the existing callback once. Updated architecture and both ticketing guides, including the manual acceptance walkthrough. Changes remain uncommitted and unrelated work is preserved. No browser, live database/provider/email action, process restart, deployment, prohibited start/build, commit or push was performed. Release/reload the backend normally to apply the new response; owner browser/live acceptance remains open.

## 2026-10-14 — WIB labels on checkout review and payment-confirmed email

- Added **WIB** to Step 4 Review & Pay's Session row and the payment-confirmed email's Session row, plus its optional saved orchestra-assignment time. All buyer paths share the review row. Existing session data, checkout payload/idempotency fingerprint, HTML escaping, conditional branches and payment/assignment behavior are preserved; no schema or Firestore logic changes.
- Verification: offline real-template checks and **26/26 existing orchestra audits** passed, plus focused frontend lint, backend syntax and changed-line whitespace checks respecting the template's existing CRLF line endings. The running frontend compiler reports warnings with no errors. Standards/spec/hygiene self-review confirmed defined variables and all payment-email/review branches; no identifiers were removed. Both ticketing guides include manual browser/inbox acceptance and release guidance.
- Changes remain uncommitted and unrelated edits are preserved. No browser, live email/database/provider action, prohibited start/build, process restart, deployment, commit or push was performed. Release frontend/backend and restart the backend normally for future email generation.

## 2026-10-14 — Full English payment deadline in seat-held email

- Changed `sendPublicSeatHoldEmail` deadline locale from `id-ID` to `en-GB` and explicitly retained a 24-hour clock in `Asia/Jakarta`. The owner's example now reads **Complete your payment before 14 October 2026 at 23:24 WIB (UTC+7).** Existing `lockExpiresAt`, template emphasis, recipient/payment link and payment/cancellation rules are unchanged.
- Verification: offline execution of the actual sender with a stubbed mail transport and real HTML template covers the owner's timestamp and Jakarta midnight rollover; backend syntax passed. Standards/spec/hygiene self-review confirmed all declarations, unchanged template branches and no removed identifiers. Both ticketing guides include manual inbox acceptance and backend restart/release guidance.
- Changes remain uncommitted; unrelated work is preserved. No live email, database/provider action, browser, prohibited start/build command, process restart, deployment, commit or push. Future generated emails use the new copy after the backend loads the changed source; previously sent emails remain unchanged.

## 2026-10-14 — Latest production Firestore refresh at 17:23 CEST

- Repeated the owner-requested production-to-emulator copy using the existing guarded exporter/importer: **7,557 documents**, including **8 nested**, across **18 roots / 19 collection paths**. Production was read only; snapshot traversal began at 17:23 CEST (15:23 UTC).
- Preserved both the running recovery-loaded database via a successful native export and the saved startup directory via a checksum-verified copy. Imported into an empty loopback emulator, verified every path/encoded field and absence of extras, completed a clean export/shutdown, installed the everyday startup copy and repeated full verification after restart at 17:30 CEST. Both checks passed.
- Emulator remains on **127.0.0.1:8081** with export-on-exit enabled. API was not started. Snapshot and recoverable backups are private and Git-ignored; paths and operational details are in [Local Firestore development](LOCAL_FIRESTORE.md). No schema/application changes, browser checks, production writes, external provider/email actions, dependencies, commits or pushes. Standards/spec/hygiene review passed for the local refresh and verification; unrelated work is preserved.

## 2026-10-14 — Session-specific operational seat blocking

- The owner chose blocks for the selected competition session only. Added **Seat Occupancy → View Layout → click available chair → reason → Block seat** and a purple-chair **Unblock seat** review. The overview reports Blocked separately, with saved reasons in tooltips. Booked/reserved chairs stay disabled and locked-chair clicks retain the existing whole-booking cancellation review. English copy and Black/Gold modal styling follow current conventions.
- Added a fresh-token, whitelisted backend endpoint. Its transaction validates current session/layout, physical aliases, canonical ownership, expected block revision and tier capacity before writing. Each physical block reduces tickets for sale even without seat selection, protecting paid tickets, pending Paper.id/manual demand and unresolved failed checkouts awaiting assignment. Missing capacity counters bootstrap using checkout's existing active-booking rules; mismatched block counters reject for reconciliation. Unblock retains the latest removed reason/actor/time and advances revisions.
- Checkout, protected staff assignment and legacy confirmation reject blocked chairs/aliases. Provider-confirmed cancellation releases customer demand while retaining operational capacity blocks. Regeneration preserves active blocks and available-chair revision/removal history, preventing old dialogs from matching a new block after regeneration. Public seat-list responses omit current/previous staff block metadata. No live seat, booking or event records were changed; no new collection/index/rules change, migration or orchestra capacity ceiling was introduced.
- Verification: **285/285 offline backend audits and 28/28 focused frontend tests passed**, including 20 new seat-blocking backend checks and 12 new API/picker tests. Backend syntax and documentation whitespace checks pass. Changed-file ESLint has zero errors and three existing warnings (Seat Occupancy fetch hook, unused API helper and duplicate API key). No frontend server was listening on port 3000 during checks. Standards/spec/hygiene/conditional-path self-review confirmed all new imports/state/handlers, each available/blocked/locked/booked/reserved branch, error refresh, active-event invalidation, ownership/capacity preservation and zero stale `canClickLockedSeat`, `retainsCapacity` or `activeSessionBookings` references in their affected files.
- Updated the domain glossary, architecture, both ticketing guides and [owner walkthrough](SEAT_BLOCKING_WALKTHROUGH.md). Release frontend/backend together and restart the backend normally. Tests use substituted database/provider/email dependencies and a simulated DOM; browser UX, live transaction contention/index availability and deployed behavior remain for owner acceptance. No browser, prohibited start/build, dependency installation, production mutation, payment/email send, deployment, commit or push was performed. Unrelated changes are preserved.

## 2026-10-14 — Venue layout saves unlocked until numbered seats exist

- Owner selected locking only when actual numbered seats exist for the venue, independent of publication. Existing venue edits now route through a whitelisted authenticated layout endpoint; the event transaction validates row/capacity/tier input, checks expected metadata/layout against the latest venue, and rejects layout changes if the venue has any seat record (including available inventory).
- Saves merge only the selected venue's label/image/layout, preserving ID, timetable, extra fields, other venues and planning state/revision. Name/image-only edits remain available after generation. Existing add/delete paths and Firestore rules are unchanged; this enables existing-venue editing only.
- Generation rechecks the event layout/timetable inside each chunk and writes the unchanged venue snapshot to serialize with concurrent layout saves. Completion flags remain after all chunks succeed; no partial generation is presented as complete. Locked/booked/owned seat safeguards remain intact.
- Verification: **265/265 offline backend audits and 9/9 focused frontend API tests passed**. Syntax checks and scoped diff whitespace checks passed; frontend ESLint has zero errors/two existing API-file warnings. No frontend listener was found on port 3000 and no app terminal is attached; no server/build/browser was launched. Self-review checked standards, scope, preservation, declarations, branch consistency and references (no symbol removed). Emulator/live concurrency and hosted UI acceptance remain unverified. Both ticketing guides and architecture updated; owner steps are in [Venue layout saving walkthrough](VENUE_LAYOUT_SAVING_WALKTHROUGH.md).
- Frontend and backend must both include the changes through the normal release process; no production data/rules, commit or push was performed.

## 2026-10-14 — Independent orchestra sessions and two obsolete production definitions removed

- The owner authorized independent orchestra date/time entry and removal of the two empty old definitions, and chose rejection of overlaps with both timed competition drafts and published sessions. Added the domain glossary term, existing-venue/date/time pickers and safe edit/request conversion without changing the persisted ID/date/time contract. No competition times, physical seats, admission allowances or bookings are created by configuration.
- Backend save now validates calendar/time inputs and transactionally checks same-venue/day overlaps with orchestra, historical Masterclass, published competition/assignments and private timed drafts. Adjacent sessions and different venues/dates remain allowed. Quota edits preserve attendance/legacy metadata; moves/deletion retain payment/counter protection and additionally check saved assignment/legacy inventory references. Planned links must be cleared before deletion or venue/date changes. Checkout, settlement/recovery, assignment/email and redemption implementations are unchanged.
- Live scoped preflight found zero dependencies for Titan IDs `0goivmll` (15 November 15:30–17:30) and `9tixhoss` (19:30–21:30). Saved a mode-0600 Git-ignored typed backup, removed exactly these two array definitions with synchronized revision **169 → 170**, and verified unchanged read records/fields/update timestamps. All eight real draft sessions, eight groups and four archived booking tombstones were preserved. No document was deleted; production now has no orchestra definitions and the emulator remains its earlier snapshot.
- Follow-up read-only production checks accepted the new guard-query combinations without index errors. One archived-test booking intentionally retains the first old session's historical ID; it is preserved as a callback tombstone, not an active dependency. Saved assignments, numbered inventory and planned links for both old IDs were absent.
- Verification: **254/254 backend offline audits, 34/34 focused frontend tests and 3/3 production-cleanup safeguards passed**. New repository regressions create a real-definition-shaped independent session, exercise direct/winner payment paths, optional planned defaults, full/idempotent assignment, direct/group/performance/shared-performer redemption, unchanged numbered capacity and protected removal. Changed-file ESLint/syntax and whitespace checks pass; the existing frontend compiler reports `ok`. Frontend tests used Watchman disabled after a sandbox socket error. Standards/spec/hygiene/conditional-path self-review confirmed only defined imports/variables, no stale `selectedVenue`/`venueId`/date-watch usages, exact serialization and all guarded paths.
- Updated both ticketing guides, architecture and the [owner walkthrough/backup record](ORCHESTRA_INDEPENDENT_SCHEDULING_WALKTHROUGH.md). Source remains local and uncommitted; frontend/backend must be released together and the backend restarted normally. No browser, prohibited start/build, dependency installation, payment/email, deployment, commit or push was performed. Live readback proves cleanup; substituted-service tests do not certify production feature/browser/provider/inbox behavior. Unrelated changes are preserved.

## 2026-10-14 — Obsolete production Behring session cleanup

- The owner requested removal of only the obsolete Seat Occupancy entry. Live production inspection confirmed `apcs-profile` / APCS2026 / Behring Theatre (`Venue_lnssq2n1`) / `2026-11-14` / `08:00-09:00`, with draft schedule/plan revision 168. Scoped preflight found no target seat, published assignment, capacity/ownership, retained booking or special-session dependency. Four archived reset bookings were retained.
- Added a narrowly hardcoded production maintenance script with read-only default, matching dry-run fingerprint, owner-only typed backup, transaction recheck, no document delete operation and exact structural/timestamp readback. Applied the owner-authorized cleanup: only the target timetable time was removed, with synchronized revision bookkeeping **168 → 169**. All eight real draft sessions, eight groups, two Titan orchestra sessions, four archived bookings, venue metadata/layouts, prices and other read records are unchanged. The event remains draft; the local emulator was untouched.
- Traced the orchestra form and backend: both currently require date/time in `events.venues[].sessions`; private Performer Sessions drafts are unavailable until publication, and published assigned competition times cannot become orchestra sessions. Documented this dependency without changing the orchestra UI/business rules or adding dummy sessions.
- Verification: **5/5 targeted cleanup safeguard tests passed**, backend script syntax passed, the private gzip backup was parsed/checksummed and confirmed mode `0600`/Git-ignored, and live post-write verification passed. Standards/spec/hygiene/conditional-path self-review confirmed the fixed target, defined variables, immutable exact-time removal, guarded negative cases and only two document update operations. No frontend source changed or browser verification was performed. Both ticketing guides, architecture and the [cleanup audit/owner walkthrough](audits/PRODUCTION_OBSOLETE_BEHRING_SESSION_CLEANUP_2026-10-14.md) are updated. Changes remain uncommitted; unrelated work is preserved.

## 2026-10-14 — Production Firestore copied to the local emulator

- Read production `apcs-profile` into a private snapshot starting at 14:56 WIB: **7,556 documents**, including **7,548 top-level and 8 nested**, across 17 root collections/18 traversed collection paths. Imported only into an empty emulator on `127.0.0.1:8081`; production was read only.
- Preserved the previous saved database with SHA-256 verification of all five files. Compared every imported path and encoded field, confirmed no extra records, completed a successful native shutdown export, replaced the everyday startup export with the verified copy, and repeated the full comparison after restart at 15:02 WIB. Both comparisons passed. The emulator remains running with export-on-exit; API/frontend servers were not started.
- Used installed Node 20.19.5 for Firebase CLI 13.29.1 after its Node 25.8.2 startup failed in `buffer-equal-constant-time`. No dependency/global-tool changes. [Snapshot, rollback paths, evidence and runtime guidance](LOCAL_FIRESTORE.md#2026-10-14--production-snapshot-refreshed-and-restart-verified) are documented alongside both ticketing guides.
- Self-review: existing guarded export/import flow and architecture respected; source snapshot and backup integrity, full field/path equivalence, restart persistence, private ignored data paths and documentation consistency verified. No application code/schema changes or removed identifiers/conditional branches; no browser, prohibited start/build, provider action, email, production write, commit or push. Unrelated work preserved. This refresh replaces active local-only test/planning data with production snapshot values; prior local state remains in backups. Auth, payment/email and Storage/S3 data were not copied.

## 2026-10-14 — Buyer names and name search in Seat Occupancy layouts

- Added buyer-name captions below occupied/locked seats and separate Buyer/Registrant fields in tooltips. Layout opening reads each distinct currently linked public booking once, validates event/venue/session scope and retains legacy holder metadata when the document is absent/unreadable. Missing buyers are labeled **Buyer not recorded**. Available seats and stale saved booking seat arrays never identify an owner; partial booking-read failures warn staff while preserving inventory display.
- Added a clearable session-local buyer/registrant search with case/whitespace-normalized all-word matching, a matching-seat table, gold outlines and dimmed nonmatches. Full rows/tiers/aisles and status colors remain. Optional shared-picker captions use consistent cell widths and horizontal scrolling; existing customer/assignment views and the earlier Public Customers tier-header option remain intact. Session/dialog/event changes reset search and discard stale asynchronous layout results. Locked-seat buttons retain the existing protected booking review/release flow.
- Verification: changed-file ESLint has zero errors/one existing Seat Occupancy `fetchData` hook warning; frontend/document whitespace checks pass. The running compiler reports warnings and no errors via its local status socket. Standards/spec/hygiene self-review covers buyer/registrant precedence, matched/missing/legacy/cross-scope bookings, available/booked/reserved/locked seats, no-match/clear branches, aisle placeholders, races, captions/default picker branches and every new declaration/import. Removed `tooltipText` has zero references in Seat Occupancy. The existing event-wide lookup builder/search and seat-button action/disable rules are preserved.
- Updated architecture for the new explicit linked-booking read flow, both ticketing guides and the [owner walkthrough](SEAT_OCCUPANCY_LAYOUT_WALKTHROUGH.md). No schema, backend, payment, assignment, admission or email changes; no browser, database/provider writes, dependency install, prohibited start/build, process restart, deployment, commit or push. Changes remain uncommitted and unrelated work is preserved. Browser/rendered-layout/live-read acceptance remains with the owner.

## 2026-10-14 — Presto and Allegro sections in Public Customers seat assignment

- Added saved-tier section headers, gold Presto/blue Allegro available seats and tier names in each seat tooltip in **Assign Missing Seats**. Existing Lento inventory is labeled purple if present. One stage, current row/tier order and venue aisles remain; labels use existing seat `areaType`, with no guessed row ranges or extra reads.
- Added an optional row-header renderer to the shared picker, used only by Public Customers. Selected/unavailable seat states, purchased quantities, total selection limits, the protected assignment payload and backend validation remain intact. No database/schema, backend, payment, email or dependency changes.
- Verification: changed-file ESLint has zero errors/two existing Public Customers warnings (`orderBy`, fetch hook dependency). The existing frontend compiler reports warnings with no errors through its local status socket. Standards/spec/hygiene self-review covered section boundaries, aisle placeholders, defined helpers/props, every status/selection branch and unchanged other callers; no declarations were removed. Browser acceptance is documented in the [owner walkthrough](PUBLIC_CUSTOMERS_SEAT_ASSIGNMENT_WALKTHROUGH.md).
- Updated both ticketing guides and their staff assignment instructions. Changes remain uncommitted and unrelated work is preserved; no browser, prohibited start/build command, app restart, deployment, database/provider write, email send, commit or push was performed.

## 2026-10-14 — Unique teacher totals in group summaries

- Added **Total teachers** directly below **Total registrants** in the shared Admin Page group summary, covering performance-group headers, both Overview tabs and orchestra attendance groups. Counts use already loaded `teacherName`, deduplicating trimmed names case-insensitively and omitting blank/non-string names and missing-registration placeholders. Each event shows its unique teachers; the group total counts a teacher shared across events only once.
- Counts follow complete local membership through edits/discard/save/reload and stay independent of search/category/attendance filters. No database reads/writes, schema, backend inputs, assignment payloads or ticketing rules changed. Updated architecture and the [manual acceptance walkthrough](SESSION_GROUP_SUMMARY_WALKTHROUGH.md).
- Verification: changed-file ESLint has zero errors/warnings, and frontend/document whitespace checks passed. Standards/spec/hygiene self-review covered both summary branches, defined imports/fields, zero/blank/missing teachers, repeat names, cross-event uniqueness and all three complete-membership render paths; no declarations were removed. The existing frontend compiler reports warnings only in unchanged files, with no compile errors. Browser layout remains for owner verification. Changes are uncommitted; unrelated work is preserved.

## 2026-10-14 — Orchestra attendance planning prefills paid assignment

- The owner chose **preselect the session; staff confirm with Assign & email**. Attendance group editing now offers an optional exact orchestra session from the matching venue/date in Orchestra Settings, saves/reloads it with the existing draft revision guard, and shows its planned time in the group and roster. Older groups remain valid without a link, omitted values preserve a saved link at the same venue/date, and explicit null clears it. The domain glossary and architecture document the additive `orchestraSessionId` field; no collection, index or migration is introduced.
- Paid Orchestra Assignments receives a read-only saved-plan suggestion and resolves its dropdown/button/request consistently: local staff selection, then existing confirmed paid assignment, then planned session. Suggestions are labeled awaiting confirmation; missing/deleted/mismatched/ambiguous plans retain manual selection. Planning does not write paid assignment/headcounts, email buyers, grant admission or unlock redemption. Existing checkout, paid/performer counts, notification and redemption logic, independent performance membership, legacy guards and published planning locks remain intact.
- Verification: **246/246 backend offline audits and 8/8 focused frontend tests passed**, including unpaid planning persistence, both save paths, atomic invalid-link rejection, compatibility/clearing, dual membership/publication locks, read-only paid suggestions, manual/confirmed precedence, later-purchase preservation and redemption requiring confirmation. Targeted frontend ESLint has zero errors and one existing `handleAutoAssign` warning; backend syntax and changed-file whitespace checks passed. The running frontend compiler reports warnings with no errors. Standards/spec/hygiene and all conditional branches were reviewed; no stale choice-expression references remain. An existing whitespace finding in unrelated email-template work was preserved.
- Updated both ticketing guides, architecture and the [owner acceptance walkthrough](ORCHESTRA_ATTENDANCE_WALKTHROUGH.md#optional-session-prefill--14-october-2026). Source-only changes remain uncommitted. No customer database write, live email/payment, browser launch, process restart, production deployment, dependency installation, commit or push was performed; unrelated edits are preserved.

## 2026-10-13 — Orchestra & Awarding confirmation email format

- Updated the separate assignment notification to the owner's subject **APCS Orchestra & Awarding Session Confirmation** and requested body: booking ID, winning performer, bold session labels, English long date, en dash time, complimentary PRESTO/ALLEGRO quantities, counter redemption, category-based first-come seating, sparkle closing and **APCS Music Team**. Retained the standard APCS logo/footer and escaped dynamic values; removed internal assignment references/group-count explanations from this notification.
- The owner confirmed this event has no LENTO. Each email shows the individual booking's saved category counts (both current categories, including zero), without adding other bookings or the shared performer allowance. Other saved categories remain visible for different/historical events. The performer-redemption sentence appears only for a group with a shared performer allowance. Payment-confirmation blocks, totals, assignment/redemption/payment rules and email tracking retain their existing behavior.
- Verification: **26/26 offline orchestra audits** passed, including actual sender subject/recipient, per-booking counts, duplicate category aggregation, zero category, public-only performer omission, escaped buyer text, formatted session, removed internal copy and standard header/footer. Backend syntax and standards/spec/hygiene/conditional-branch self-review passed. Both ticketing guides and architecture describe the format and owner inbox acceptance. No live email, customer database change, browser, process restart, deployment, commit or push was performed; changes remain uncommitted. Restart/release the backend normally to load the new template.

## 2026-10-13 — Production Firestore rules compared and merged candidate verified

- Compared the owner's supplied production rules with `apcs_web/firestore.rules` and traced checkout/payment/Admin SDK, planning, staff login/user management, older direct Mark Paid/deletion, orchestra and redemption access paths. Saved a [complete copyable candidate](FIRESTORE_PRODUCTION_MERGED_2026-10-13.rules) preserving original production matches/public reads and compatible staff/jury permissions.
- Replaced the candidate's blanket whitelist fallback with the six local protected collection exclusions. Added event/planning/assignment, payment-receipt, redemption state/history/replay and scoring email delivery boundaries. Did not import the unsafe local anonymous `users` writes. Kept existing whitelisted booking/inventory/user access because current frontend operations still need it; documented that full paid-record hardening requires a separate backend migration.
- The candidate compiled in a disposable `demo-apcs-rules-merge` Firestore emulator on port 8197 and passed **247 synthetic permission checks** for public/query access, protected create/update/delete denial, backend bypass, staff CRUD compatibility, planned/legacy event/assignment branches and jury category/score ownership. The emulator was stopped. [Probe and results](FIRESTORE_PRODUCTION_RULES_REVIEW_2026-10-13.md#evidence-and-owner-acceptance) and a structured security assessment are saved. Self-review passed for original-permission preservation, overlapping grants, declared helpers, conditional branches and whitespace/syntax consistency.
- Updated architecture, both ticketing guides and the production rollout review. No active local rules/application source, existing customer emulator, production database/rules, payment/provider/email, app process, dependency, browser, build/start command, commit or push was changed/performed. Production publication and owner acceptance remain pending; the active local rules still have their separate anonymous-user-write issue.

## 2026-10-13 — Public Customers missing-seat badges

- Added gold **Needs seat assignment (N)** badges directly in booking rows and an event-wide affected-booking count above the table, independent of search/pagination. Only paid bookings with missing numbered performance seats are flagged; free seating and Masterclass quantities are excluded.
- Shared the existing missing-seat calculation between the badges, expanded assignment action and picker quantity. Kept saved seat-label rendering and the protected assignment API unchanged; no database/schema, payment, inventory, email or dependency changes.
- Self-review passed for standards/spec, all paid/unpaid/free-seating branches, defined variables/imports and removal of all `perfTickets`/`assignedCount` references. Targeted ESLint has zero errors and two pre-existing warnings (unused `orderBy`, fetch hook dependency); the existing frontend dev server reports compilation with warnings and no errors through its status WebSocket. No browser/start/build/commit/push was used. Owner acceptance steps are recorded in both ticketing guides; unrelated work is preserved.

## 2026-10-13 — Ticket Redemption purchase/feature isolation verified and traffic separated

- The owner requested assurance that redemption cannot disrupt buying or other features. A source comparison confirms twelve unchanged checkout/payment/seat/email/job modules, unchanged pre-existing frontend API methods and route registrations, and unchanged existing collection permissions. Claims write only protected redemption state/history/replay records; existing purchase retry storage is preserved.
- Added five paired production-code purchase regressions for winner/public performance/direct orchestra, selected/unselected seats, Paper.id/manual settlement and retries. Business records, prices, invoices, paid fulfillment, confirmation dispatch and timers match controls before/after claims, with no redemption collection access by checkout/payments. Separate checks preserve staff seat assignment and same-session assignment updates after later purchases.
- Found and repaired a concrete traffic interaction: staff requests shared the original 100/minute/IP global API bucket. Added a separate redemption limiter before authorization and restricted the global skip to its three registered POST paths. Actual synthetic HTTP checks verify independent staff/buyer budgets and continued unauthorized-request limiting; customer/other endpoint limits are unchanged.
- **234/234 backend audits**, **311/311 frontend tests across 19 suites** with explicit Node-only Firebase/file shims, **3/3 HTTP isolation checks** and **4/4 source comparisons** pass. The unshimmed Node run's three utility-suite failures came from absent browser/File APIs; production utility/Firebase code and Jest defaults were preserved. No browser was used. The feature's earlier seven real Firestore checks remain applicable; the follow-up changes middleware rather than transactions.
- Documented the intentional remaining behavior change: active orchestra/performer claims block moving/removing their assignment until corrected; performance-only claims, new purchases, same-session updates and seat assignment remain available. Updated architecture, both ticketing guides and the [walkthrough](TICKET_REDEMPTION.md); recorded [full evidence](audits/TICKET_REDEMPTION_ISOLATION_REVIEW_2026-10-13.md). Self-review/syntax/whitespace checks passed. No customer data, live provider/email, browser, deployment, dependency, app restart, commit or push; unrelated work remains intact. Restart the backend normally to load the traffic repair.

## 2026-10-13 — Separate event-day Ticket Redemption page

- Added **Ticketing System → Ticket Redemption**, separate from Public Customers. Staff explicitly search/load selected-event bookings or find an exact Booking ID, confirm the saved buyer/session, and partially redeem ticket quantities with claimed/total flags. Performance and orchestra allowances remain independent; direct public orchestra purchases retain their categories and free seating. Performance-linked benefits require a saved covering orchestra assignment. The owner confirmed tracking performer places once per group; the shared allowance is accessible through covered paid bookings without duplicating the performer bonus per purchase.
- Added Firebase-token/whitelist-protected list/detail/claim endpoints and the new backend-written `ticketRedemptions` states, audit history and durable replay keys. Transactions recheck payment, session, entitlement, revision, quantities and paid winner performer entitlement before writing. Stale concurrent requests, excess quantities and unsupported claims reject atomically. Exact-key retries do not redeem twice; retries of corrected claims cannot authorize handover. Staff-scoped tab storage retains uncertain operations, including incomplete acknowledgements/server errors and authentication/rate-limited retry failures.
- Added audited **Undo claim** with a required reason and exactly-once restoration. Orchestra assignment transactions now block session moves/removal of redeemed entitlements until active claims are undone; same-session updates preserve existing redemption. Payment status, seats, inventory, capacity, attendance confirmations, scoring and email state are untouched. Historical tickets retain original quantities/session; no migration or Masterclass redemption is introduced.
- Verification: **225/225 offline backend audits**, **26/26 focused frontend tests** using actual API/handler code in Node and **7/7 isolated real-Firestore checks** for concurrency, replay, shared counts, corrections, reassignment and deployed-to-emulator rules. Changed-file lint has zero errors/two existing shared-API warnings; backend syntax, whitespace/declaration/removed-reference checks and standards/spec/hygiene self-review passed. The existing frontend compiler reports warnings with no errors. The disposable emulator was stopped; exact evidence is recorded in the [staff walkthrough](TICKET_REDEMPTION.md). Owner browser acceptance remains pending.
- Updated architecture, both ticketing guides, domain glossary and [operations/owner acceptance](TICKET_REDEMPTION.md). Deploy the changed protected Firestore rules and release/restart the backend with the frontend before production use. No customer records, payments/invoices, emails, active local customer emulator, app process restart, production deployment, dependencies, prohibited start/build command, browser, commit or push was changed/performed. Changes remain uncommitted and unrelated work is preserved.

## 2026-10-13 — Refresh/reselection checkout recovery repaired

- The owner requested repair of the refresh case identified in the idempotency review. Cart UI resets now retain the saved uncertain checkout attempt/key. Reselecting the performance and rebuilding the same details reuses its original key; changed cart fingerprints still produce a new key, and validated success clears the completed attempt for later intentional purchases.
- Added five actual-handler regressions: timeout/network recovery with fresh component state/shared storage, performance reselection, changed ticket quantity, HTTP 202 preparation then completion, and a subsequent purchase after recovery. Tests first reproduced deletion of the saved attempt and now pass. All **39/39 focused frontend checks** pass; changed-file ESLint has zero errors/warnings. The frontend toolchain emits its existing dependency/open-handle notices.
- The actual page/API/repository offline probe now records **one key, booking, substituted invoice call and tier reservation** for refresh recovery, compared with the original two. Preserved pre-repair evidence and added [new results and owner walkthrough](audits/PUBLIC_CHECKOUT_IDEMPOTENCY_REVIEW_2026-10-13.md#authorized-refresh-recovery-repair). The display-metadata fingerprint and sale-closure cases remain open; this does not claim complete idempotency certification.
- Updated both ticketing guides and architecture. Self-review covers declarations, all reset/submit/manual/paid branches, success cleanup and changed-cart behavior; no variable/import declarations were removed. No browser, backend/customer database/provider/email change, process restart, dependency install, start/build command, deployment, commit or push was performed. Changes remain uncommitted; owner browser verification is documented.

## 2026-10-13 — Checkout idempotency rechecked with recovery gaps reproduced

- Executed actual page/API/repository code with offline dependencies. Unchanged same-page retries use one key/booking/invoice/reservation; a changed cart under the same key is rejected.
- Two isolated port-8082 real-Firestore controls passed: ten concurrent same-key checkouts and another ten followed by replay each retained one booking/invoice/tier reservation. Paper.id/email/timers were substituted; customer data was not used. Emulator lock-timeout warnings converged without surfaced request errors. The temporary emulator was stopped.
- Reproduced remaining frontend recovery defects: reselection after page-state recreation removes the saved key; a display-only ticket-name change creates a new fingerprint/key. Each created two offline unselected reservations/invoice calls after an uncertain response. Current sale gates also block an existing checkout replay once sales close.
- Added the [idempotency review and executable evidence](audits/PUBLIC_CHECKOUT_IDEMPOTENCY_REVIEW_2026-10-13.md); its recovery-safety assertion remains red. Updated architecture and both ticketing guides to bound the earlier same-page retry guarantee. No application source, customer database/provider state, browser, start/build command, deployment, commit or push was changed/performed by this review. The earlier response-handling repair remains in place; the newly identified gaps are open.

## 2026-10-13 — Authorized repair of public checkout response handling

- Gave the public booking request a 90-second timeout and explicit transport-error rejection. Checkout validates the booking/link before navigation, displays recovery guidance for uncertain results and retains/reuses the same checkout key. Paid retries can reach payment status without reopening Paper.id; pending manual mode still uses its instructions page.
- Added a controller HTTP 202 path for a saved booking whose original invoice is still preparing. The retry returns the existing booking and message, retains inventory and sends no holding email without a valid link. An actual-controller regression failed before this repair and now proves one invoice, one complete holding email and preserved locked inventory.
- Clarified **APCS Email Status**: AWAITING PAYMENT, NOT APPLICABLE, and separate paid-confirmation SENT/FAILED/NOT SENT states. Missing confirmation-send results are no longer labeled failed; tooltips distinguish invoice/reservation emails. Existing manual payment-instruction labels are preserved.
- Verification: all **209/209 offline backend audits** and **34/34 focused frontend tests** pass. The original saved no-response timeout safety assertion is green. Tests cover missing/incomplete responses, timeout/network recovery, repeated key reuse, backend messages, invoice-in-progress responses, already-paid retries, manual checkout and email-status branches. ESLint has zero errors/four existing warnings; backend syntax/diff checks pass; the running frontend webpack compiler reports warnings without errors. No browser was used.
- Updated architecture, both ticketing guides, progress and the [original evidence report with repair/owner walkthrough](audits/PUBLIC_CHECKOUT_RESPONSE_DIAGNOSIS_2026-10-13.md#authorized-repair-after-the-owners-follow-up). Self-review passed for standards/spec, new declarations, all conditional branches and stale-reference hygiene. No live invoice, payment, email, database mutation, deployment, commit or push was performed. Changes remain uncommitted; the backend needs its normal restart to load the controller guard.

## 2026-10-13 — Public checkout response and email-status diagnosis recorded

- Preserved the owner's original APCS holding-email and Paper.id invoice-email screenshots, SHA-256 hashes, selected backend events, local record readback and supplied illustrative callbacks in the [diagnosis and evidence bundle](audits/PUBLIC_CHECKOUT_RESPONSE_DIAGNOSIS_2026-10-13.md). WhatsApp receipt remains owner-reported; the screenshots prove invoice/payment-request receipt, not payment.
- Reproduced the exact `res.data` destructuring error by executing the actual frontend API wrapper and checkout submit handler with a no-response transport timeout. Normal Paper.id/manual checkout and HTTP-error controls pass. The provider creation/save took about 53 seconds and the holding email about 58 seconds after booking creation, exceeding the 30-second frontend timeout; timeout is strongly supported without claiming a captured browser transport trace. A saved safety assertion remains intentionally red; application code was not repaired in this diagnostic check.
- Traced Email Status to the paid-confirmation `emailSent` flag, separately from invoice/holding-email delivery. Its missing/false cases share PENDING/FAILED; the checkout crash does not mark email failure. The exact booking has no paid receipt and later expired after service-confirmed provider cancellation, with F5/capacity released.
- Added eight actual-controller regressions for staging/production structures through both webhook routes, successful PAID/seat/receipt/confirmation outcomes, duplicate cross-route replay, and wrong totals despite matching `amount_due`. The focused suite passed **100/100 offline checks** with external services/Firestore substituted. Payload handling is verified; genuine provider delivery, production payment and callback authenticity are separate boundaries.
- Updated both ticketing guides. No application behavior, database/provider record or process was changed; no browser, start/build command, live callback replay, invoice/payment/email creation, deployment, commit or push was performed. Test/evidence changes remain uncommitted.

## 2026-10-12 — Missing Friday paid booking traced to local persistence failure

- Read-only investigation matched the supplied confirmation email to creation at 9 October 21:33 WIB and PAID transition at 21:36. The exact booking is absent locally and in production; the emulator retains only four old archived test bookings.
- Active native export files still date to 9 October 12:48. Saturday 10 October 10:05 shutdown attempted export-on-exit, then logged repeated `write EIO`; Monday startup imported that unchanged older export. This strongly supports lost unsaved emulator state; no newer production refresh or automatic paid-booking deletion was established.
- Current cleanup/expiry and UI deletion guards protect paid records. **23 focused offline audits passed**, plus two direct production-code checks for PAID/paid preservation after expiry and failure. The checked-in rules still allow privileged whitelisted direct booking deletion; deployed production rules were not verified. [Full investigation and evidence limits](audits/LOCAL_BOOKING_PERSISTENCE_2026-10-12.md).
- Follow-up disk check: current volume is 99% full with about 2.1 GiB available. EIO originates from the CLI console stdout writer, with SIGTERM/SIGHUP in the shutdown sequence; terminal/session interruption is more strongly supported than disk-full, but historical disk capacity and signal origin remain unknown.
- Documentation-only change; no app/data/provider mutation, export overwrite, process restart, browser use, prohibited start/build, commit or push. Self-review: source/readback/timeline consistent; no blanket production-safety claim.

## 2026-10-11 — Attendance chips and status filtering in session assignment

- Added green Attending, red Not attending and gray Not imported chips to unassigned/assigned performance cards, Overview registrants, orchestra roster rows and member selector choices/tags. Chips read existing `willAttend` for current registrations and hydrated APCS2025 guests, applying to the whole ensemble entry.
- Added a shared All attendance statuses / Attending / Not attending / Not imported filter across displayed registrant lists. It composes with existing searches/category filters, resets on event loading and clears pending swap selections. Group membership, event/category summaries, video totals, teacher listings and Save Changes payloads remain complete. Assigned views retain original full-group drag/order indices and show a separate filtered shown count. Editable orchestra selectors preserve every selected member regardless of filter.
- Verification: **7/7 Node-environment tests passed** across attendance logic and guest loading, including strict booleans, missing/invalid fields, cross-year/ensemble visibility, immutable membership and filtered drag-index preservation. Targeted ESLint: zero errors and one existing unused handleAutoAssign warning; targeted whitespace checks passed. Watchman was disabled for the test runner after its sandbox startup failed; no browser was launched. A frontend listener exists on port 3000, but no app terminal is attached and its compiler-status connection was unavailable, so live compile output is unverified.
- Self-review passed for standards/spec, all chip/render branches, declared state/imports, complete save data and selected-member preservation. Removed the unused Tag import from OrchestraAttendanceTable and verified zero remaining Tag references there. Updated architecture, business process, both ticketing guides, import documentation and [manual walkthrough](SESSION_ATTENDANCE_WALKTHROUGH.md). No database write, backend change, prohibited start/build command, commit or push; changes remain uncommitted.

## 2026-10-11 — Winner venue attendance confirmation import

- Added **Import Attendance** to Registrant Dashboard with CSV/XLSX/XLS preview, manual registration links, exclusions, duplicate-conflict resolution, explicit recheck/save and per-record failure details. The new attendance column distinguishes Attending, Not attending and Not imported.
- Added one optional top-level `Registrants2025.willAttend` boolean on matched whole registrations across APCS2025/APCS2026, including missing-event legacy guests. Exact solos/full ensemble rosters match all applicable records; individual members do not auto-match ensembles. Blank/unclear responses become false by the owner's rule. Unlisted records and all unrelated fields remain intact.
- Shared backend/CLI functions use authenticated whitelist-protected preview/apply endpoints, explicit paginated candidate loading, signed one-hour preview snapshots and single-field transactional chunks. Stale identities/attendance reject; safe retries count already-applied targets unchanged; partial failures preserve completed chunks. CLI requires a target, previews by default and applies only with --apply after a private backup.
- All **200/200 offline backend audits passed**, including **16 attendance-import tests** covering classification, real CSV/XLSX/XLS parsing, duplicate/full-roster matching, both years/legacy fields, manual links, partial failures, retries, stale/tampered/expired/shared-secret snapshots, concurrent edits and admin authorization. Backend syntax and targeted diff whitespace checks passed. Targeted frontend lint has zero errors; 26 existing dashboard/API warnings remain, with no warnings in the new component. Live Firestore/Auth and browser acceptance are separate; no local frontend listener was found.
- Updated architecture, business process, both ticketing guides, glossary and [import documentation/manual walkthrough](REGISTRANT_ATTENDANCE_IMPORT.md). No production import, browser, start/build command, commit or push. Self-review checks standards/spec, defined imports/state, conditional branches and unrelated-field preservation; no variables/functions were removed.

## 2026-10-10 — Group header counts by event and competition category

- Added a shared summary to performance-group headers, Session Overview columns and orchestra attendance group cells. Each shows APCS2025/APCS2026 totals and a category-by-event breakdown for every present category, with a complete Total registrants row. Empty groups retain zero event totals. Counts remain visible when groups are collapsed and in read-only mode.
- Derived counts from existing complete group assignments, independent of search/filter inputs. Ensembles count as one registration. Legacy missing eventId follows APCS2025; missing-document placeholders display Unknown event, and missing categories display Not set. Known labels preserve canonical competition-list names; category casing/whitespace are normalized. No Firestore queries, writes, schema, backend or membership-rule changes.
- Verification passed for mixed source events, Piano/Guzheng/other categories, ensemble counting, null/empty/absent eventId, missing categories/documents, zero groups, changed membership, immutable records, row/column reconciliation and rendered summary markup. Targeted ESLint: zero errors and one existing unused `handleAutoAssign` warning. Frontend and monorepo diff whitespace checks passed; no port-3000 frontend listener was found.
- Self-review passed for standards/spec, defined imports/helpers, all summary render paths, empty-state branches and hygiene; no variables/functions were removed. Updated architecture and [owner walkthrough](SESSION_GROUP_SUMMARY_WALKTHROUGH.md). Browser layout remains for manual verification. No browser, start/build command, database write, deployment, commit or push; changes remain uncommitted.

## 2026-10-10 — Play performance videos while assigning sessions

- Added visible **Play video** controls to unassigned and assigned performance cards and the registrant view of Session Overview in `SessionAssignmentManager`, embedded by `AdminContent.js`. A same-page modal identifies the performer, supports native controls and offers a new-tab fallback. Missing links disable playback; malformed links and media failures have English error messages. Viewing remains available in read-only sessions and for loaded guest registrations.
- Reused the Jury Dashboard CDN path with safe encoding for raw S3 filenames. Play clicks do not select swap candidates; dragging the play control is prevented. Closing the modal/event switching unmounts the player. No assignment, source registration, backend or database behavior changes.
- Verification: full JSX parsing, 13 URL/missing/malformed-link cases, button click/propagation, drag prevention and source-record preservation checks passed. Targeted ESLint: zero errors and the existing unused `handleAutoAssign` warning. Self-review passed for standards, requested scope, imports/declarations, both card render paths, Overview branches and hygiene; no variables/functions removed. Diff whitespace checks passed. No frontend listener was found on port 3000 during verification.
- Updated architecture and added [manual acceptance steps](SESSION_VIDEO_WALKTHROUGH.md). Browser layout, CDN delivery and actual media playback remain for owner verification. No browser, start/build command, database write, deployment, commit or push was performed; changes remain uncommitted.

## 2026-10-10 — Guest assignment preservation verified

- Rechecked the board drop/attendance handlers, full-board save, saved-ID hydration and publication. Assigning a guest changes destination group membership and plan/event revision intentionally. It never writes the source registration or historical result/ticket records. The complete draft is saved atomically with revision protection; duplicate membership within a purpose remains rejected.
- Added a production-repository preservation regression: invite a guest beside existing native members, retain another group's content, move the guest between performance groups, remove attendance independently, reject stale/duplicate saves without writes, and publish ordered native/guest IDs. Source registration/event/result/booking/seat/paid orchestra records and current registrations stay intact; draft slots and existing members are preserved.
- **184/184 offline backend checks passed.** Test syntax, reference/self-consistency review and diff whitespace checks passed. No additional application fix was needed. Updated both ticketing guides and the existing guest walkthrough with the intended write scope and evidence.
- This follow-up changed only regression coverage and documentation. No browser, live Firestore write, provider/email call, deployment, process restart, commit or push was performed. Browser/live acceptance remains with the owner.

## 2026-10-10 — Guest ticket-purchase parity verified

- Confirmed the owner's requirement: once an APCS2025 registrant has a published, ready APCS2026 performance, the source year must not change their purchase process or benefits. Award, roster, paid status, chosen products and event settings still determine the same existing rules.
- Traced PublicTicketBookingPage selection/payload, destination-event checkout, payment fulfillment and paid OrchestraAssignmentRepository grouping. Downstream fulfillment uses the APCS2026 booking event and original registration ID, rather than requiring the source record to be rewritten.
- Added a direct production-code parity regression covering **32 scenarios** across solo/ensemble, public/winner, Paper.id/manual settlement and four source-record forms. Matching prices, invoice items, seat locks/ownership, duplicate-seat rejection, paid/replayed settlement, orchestra counts, idempotent assignments, pending/assigned email details and unchanged source records all passed. A separate comparison confirms the same daily award restrictions and public-purchase availability for both source years.
- Full offline backend suite: **183/183 passed**. Test syntax and whitespace checks passed. Self-review confirmed tests use the actual manualPayment input and one seat-selection add-on per selected chair, preserve safety assertions and compare native/guest results under identical choices. No additional application logic change was needed in this follow-up.
- Updated both ticketing guides and the guest walkthrough with the parity contract and verification limits. No browser, real provider/email call, live database write, process restart, deployment, commit or push was performed; tests use in-memory dependencies.

## 2026-10-10 — APCS2025 guests in APCS2026 performance and attendance groups

- Added **Other Event Registrants** to the Admin Page's actual assignment component, with an APCS2025 source dropdown, explicit paginated loading, source-aware search/category filters and event labels. Missing/null/empty eventId means APCS2025; missing createdAt, video or duration does not exclude the source record. Empty/whitespace duration now displays Unknown.
- Original IDs can join one APCS2026 performance group plus one orchestra attendance group. Saved guests hydrate by ID on reload without loading the entire source list. Existing save/revision/discard and published read-only boundaries remain. Source records are never copied or edited; current-event totals and teacher statistics stay scoped to current-event registrations.
- Publication accepts the specific APCS2025-to-APCS2026 relationship and writes backend-derived sourceEventId on performance entries. Discovery and checkout verify that relationship; checkout rechecks actual source, performance membership, award and attendance-only exclusion in the inventory transaction. Historical achievement is a fallback only for APCS2025 records without finalAward. Missing award remains ineligible for ticketing. Attendance-only guests receive no competition purchase path or automatic admission; dual members keep their performance path.
- Seat Occupancy's explicit lookup hydrates assigned guest IDs so historical performer names remain searchable. Updated architecture, both ticketing guides, domain glossary, implementation plan and [manual acceptance walkthrough](GUEST_REGISTRANTS_WALKTHROUGH.md).
- Verification: **181/181 backend offline audit checks** and **8/8 focused frontend tests** passed, including incomplete records, pagination, unique-ID hydration, save/reload/publication, public/winner discovery and checkout, unsupported/deleted sources, attendance-only/missing-award rejection, and changed-source/membership transaction rejection. Backend syntax and frontend lint pass with zero errors; existing unused handleAutoAssign and Seat Occupancy fetchData dependency warnings remain. Jest was rerun with --watchman=false after Watchman attempted a sandbox-blocked LaunchAgents write; the completed test run exited successfully.
- Self-review passed for standards, confirmed scope, imports/definitions, conditional paths, assignment-key scopes and reference hygiene; git diff whitespace checks passed in both nested repositories and the monorepo. No frontend listener was present on port 3000. No browser, start/build command, live database mutation, external message/payment, process restart, commit or push was performed. UI/live Firestore/deployment acceptance remains with the owner; release frontend/backend together and use the normal backend restart workflow.

## 2026-10-09 — Booking navbar logo and confirmation copy

- Replaced the booking header's APCS 2026 text with `apc_logo.svg`, matching Home's actual shared navbar asset, and centered the proportionally sized logo beside the existing subtitle. Winner Review & Pay now reads **Free Seating · Redeem your orchestra ticket at the venue.**
- Updated the uncovered performance-linked orchestra confirmation block to the requested **Orchestra & Awarding Seating** heading, bold **Seating** label, venue redemption instruction and email announcement with bold **19 October 2026**. The shared confirmation template now highlights the original email-or-Booking-ID entry instruction in a pale-gold notice with gold border and bold **Important:** text. Covered assignment, direct orchestra and historical branches retain their existing details; staff assignment/delivery remains the existing workflow.
- Updated both ticketing guides, including the current confirmation/resend instructions and owner desktop/mobile/email walkthrough. No buyer inputs, checkout payload, Firestore flow, payment logic or email-send behavior changed.
- Verification: all 24 relevant offline orchestra/confirmation checks pass after updating the three obsolete pending-copy assertions. Actual generated-template checks confirm the highlighted instruction and exact bold heading, Seating label and date. Booking-page lint and JSX parsing plus backend syntax checks pass. The running frontend bundle contains the logo class and venue-redemption copy, with no module build error found. Browser and inbox appearance remain for owner review; no email was sent.
- Self-review passed for standards, requested copy/formatting, defined asset import, all email/UI conditional branches and stale-reference hygiene. Removed brand selectors and old copy have no remaining references in the affected files. Diff checks pass with CRLF-aware whitespace handling for the existing email-template file. Unrelated work remains preserved and all edits remain uncommitted; no browser, start/build command, process restart, database write, commit or push.

## 2026-10-09 — Booking-page award masking and eligibility tabs

- Sapphire entries now display Diamond with Diamond styling in selection cards and winner review. Actual saved awards and backend eligibility remain unchanged. Both Public Buyer and Registered Winner tabs now follow today's Jakarta schedule: Public-only/winner-only show one path, combined/disabled show both, and enabled schedules without an allowed path show sales closed.
- Settings loading/error states prevent purchase paths from appearing before eligibility is verified. The allowed default path uses the existing buyer-change reset, including cart/session/contact/idempotency choices and step zero. Discovery loads only the allowed active buyer path. No backend/schema, configuration or database writes; updated both ticketing guides with behavior and owner acceptance steps.
- Verification: actual helper assertions passed Public-only, each of four winner tiers, combined, disabled/missing settings, empty/no-date/missing-tier entries and duplicate-date union. Display-only Sapphire mapping passed with the source award unchanged and ordinary award controls. Both real JSX tab guards/award renderers and full JSX parsing passed. Targeted ESLint reported zero errors/warnings; running frontend bundle includes the new guards with no module build failure found. Diff consistency passed. No browser was used; owner UI/payment/provider acceptance remains separate.
- Self-review passed for standards/spec, declared imports/state/helpers, all conditional branches and removed-block reference sweep. Only the existing buyer-change handler sets buyer type; no stale `todayEntries` or raw displayed award references remain. No start/build, provider call, process restart, commit or push; changes remain uncommitted.

## 2026-10-09 — Ticket confirmation total spacing

- Added a nonbreaking space and 12px inline padding after **Total Paid** in `EmailTemplateService.publicBookingConfirmation` so the label and currency amount remain separated when flex layout is ignored. Preserved existing amount formatting, template branches and file line endings.
- Backend syntax and actual generated-template checks passed. Self-review passed for requested scope, declarations/references and conditional consistency; no variables/functions removed. Both ticketing guides updated. No live email, browser, provider call, database write, process restart, commit or push; inbox appearance remains for owner verification.

## 2026-10-09 — Public Customers reservation search

- Added a clearable search above the existing bookings table for reservation/buyer and saved performer/ensemble names, email, phone, booking ID and registration ID. Case-insensitive, whitespace-normalized word matching covers every loaded row before pagination; search resets to page one, and event changes clear search/page. No-match and empty-event messages are explicit.
- Filtering uses existing selected-event booking data with no added queries or writes. Original records still supply expanded details and booking/payment/email/assignment actions. Updated both ticketing guides with supported fields, snapshot boundaries and owner walkthrough.
- Actual matcher assertions and JSX parsing passed for current/legacy names, performer/ensemble names, email/phone/IDs, extra spaces/case, missing fields, clearing and unmatched input. Targeted ESLint: zero errors, two existing warnings (unused orderBy and fetchCustomers effect dependency). Running frontend bundle includes the new input with no module build failure found; browser verification remains with the owner. Diff consistency passed.
- Self-review passed for standards/spec, declarations/imports, controlled pagination, event resets and conditional/expanded-row consistency. No variables/functions removed; no stale references introduced. No browser, start/build, database mutation, provider call, commit or push; changes remain uncommitted.

## 2026-10-09 — Seat Occupancy event-day name lookup

- Added a paginated Registrant and Reservation Lookup below the occupancy overview. Search performer/ensemble member, public/winner buyer, registration contact/teacher or record ID to find competition venue/date/time, current numbered seats and status. Separate performer and booking rows preserve multiple buyers for a performer; pending/paid-unassigned states remain explicit. Legacy holders remain searchable and archived test/orchestra rows are excluded.
- Explicit Load/Refresh Lookup uses event/session-scoped reads in pages of 200; typing filters locally. Event changes clear results and invalidate pending requests; errors do not expose partial snapshots. No payment/seat mutations, new schema or backend changes. Updated architecture and both ticketing guides with the data path and manual acceptance steps.
- Verification: actual lookup-helper assertions passed for ensemble/buyer/teacher/legacy names, whitespace/case, current seat labels, pending locks, paid-unassigned and expired reservations, multiple matching rows, wrong venue/orchestra/archive exclusion, no matches, clearing and empty scopes. JSX parsing and targeted ESLint passed with zero errors and one existing fetchData hook-dependency warning. The existing localhost frontend bundle contains the new lookup with no module build failure found; browser acceptance remains with the owner.
- Self-review passed for project standards, requested lookup behavior, imports/declarations, unchanged existing branches, event invalidation and stale-reference hygiene. No variables/functions were removed. Changes remain uncommitted; no browser, start/build command, production write, provider call, commit or push.

## 2026-10-09 — Public Customers seat labels corrected

The main Seats column now reads `publicBookings.performanceSeatLabels`, matching the expanded Performance details. It previously split `selectedSeatIds` at the first underscore, which displayed the venue-ID prefix (`Venue`) instead of A9/E10. Checkout already saves canonical labels from the selected seat records; protected staff assignment appends the assigned labels to the same field. Seat IDs remain unchanged for ownership/assignment checks, and no new Firestore query, schema or migration is required. Missing/empty label arrays display `-` rather than an inferred seat.

Verification: the actual column renderer failed before the repair (`Venue, Venue`) and now passes A9/E10, E9/E8, empty and missing-label cases. JSX parsing and diff consistency pass; ESLint reports zero errors with two existing warnings (unused orderBy and the fetchCustomers hook dependency). The running localhost:3000 JavaScript bundle includes the corrected column with no module build failure found. Browser rendering was not verified; refresh Public Customers and compare the main Seats column to expanded Performance details. Self-review passed for the changed field, renderer and conditional branches. No payment logic, records, notifications or backend processes were changed.

## 2026-10-09 — Direct orchestra checkout uses its own timetable

Repaired both availability guards in `PublicTicketRepository.createPublicTicketBooking`. Before checkout and again inside its transaction, an orchestra purchase must match venue/date/time in `events.orchestraSessions` and reference an existing venue. It no longer requires the orchestra time in the competition `venues[].sessions` timetable. Competition purchases retain their timetable, publication/readiness, assignment, capacity and numbered-seat ownership checks. The transaction still rejects a removed/replaced orchestra session or deleted venue; unknown dates/times and competition-only slots cannot be purchased as orchestra tickets.

No schedule migration or new schema is needed. Keep orchestra times in `orchestraSessions`; do not copy them into competition sessions as a checkout workaround. Orchestra admission remains free seating with staff-managed capacity, existing reservation counters, and no numbered-seat selection or add-ons. Paid records, receipts and confirmation status use the existing public booking/payment flow.

The post-repair competition regression also passed all 12 copied Titan/Behring sessions × two tiers: each pair accepted one buyer, rejected the duplicate and confirmed the owned chair after payment. The admission-policy control passed separately. The prior 48-request burst timeout and callback/ngrok findings remain outside this repair. Self-review and backend/test syntax checks passed; changes remain uncommitted.

Verification: all 176 offline audit checks pass. A separate disposable Firestore emulator verified both 15:30–17:30 and 19:30–21:30 purchases, PAID transitions, processed receipts, one substituted confirmation per booking and zero numbered-chair locks. Provider/email services were substituted; this is not a new genuine Paper.id staging/browser result. The owner's database and API process were not changed. Restart the running backend through the owner's normal workflow to load the source repair. See [repair evidence and remaining limits](audits/TICKETING_ORCHESTRA_SEAT_DIAGNOSIS_2026-10-09.md#authorized-repair-and-regression-results).

## 2026-10-09 — Direct orchestra root cause and numbered-seat scope validation

Both current Titan orchestra slots fail directly at localhost:8080 with HTTP 500 before invoice/notification creation; ngrok is excluded. UI reads orchestraSessions, but repository guards at lines 293 and 512 require competition venues[].sessions. An isolated counterfactual confirms the wrong guard; no application/schema repair or timetable workaround was applied to the current database.

Current local inventory matches all 12 configured competition scopes (eight Behring × 80, four Titan × 187). Actual-repository tests in a separate emulator passed two-buyer locking and confirmation for all 24 session/tier combinations, with wrong-venue rejection and six concurrency controls. A 48-request burst hit transaction lock timeouts; peak-load reliability is not certified. No live emails/invoices in the isolated tests; direct requests used only the owner's test contact and created no booking. Temporary emulator stopped; owner's API left alone. See [diagnosis and evidence](audits/TICKETING_ORCHESTRA_SEAT_DIAGNOSIS_2026-10-09.md).

## 2026-10-09 — Callback retest: paid records and staff assignments verified

After the owner reconnected Paper.id staging, three synthetic competition invoices reached PAID through genuine automatic callbacks with matching amounts, processed receipts and test-only confirmation emails. Public Customers shows PAID/SENT; actual staff assignments persisted E10 and E9/E8, while selected A9 confirmed automatically. Seat Occupancy and Firestore agree: 80 total, 75 available, 1 locked, 4 booked. An unchanged genuine callback replayed through both routes produced no additional email or fulfillment. Original customer, seat, booking, assignment and event records are unchanged; local active event restored to APCS2026.

Full sales acceptance still fails: direct orchestra session validation rejects checkout; main-table seat labels show Venue; callback authenticity retains its earlier audit failure; the invoice paid during the outage remains pending/locked with no receipt. Browser payment success works through loopback; the restored ngrok API returns an HTML warning to browser requests and polling stays Waiting. Corrected two incomplete URL quotes in local frontend config; no ticketing business logic was repaired. The local API remains test-only with customer notification jobs disabled. Seven backend emails across both phases were SMTP-accepted only for the test mailbox; inbox/WhatsApp remain unverified. See [updated report and screenshots](audits/TICKETING_WEB_STAGING_TEST_2026-10-09.md).

## 2026-10-09 — Authorized browser and Paper.id staging ticket tests

Created a synthetic QA event in the local emulator and a private guarded launcher for the real API: jobs disabled, test-only recipients and callback/booking mutations, staging-only invoice host/contact. Verified browser selected-seat checkout, pending Public Customers record, 80/79/1/0 Seat Occupancy counts, duplicate-seat rejection, and real unselected public/winner invoices. Three backend holding emails were SMTP-accepted only for the approved mailbox.

Genuine staging simulation returned HTTP 200 and provider paid, but APCS remained pending/no receipt/no confirmation because the registered transient callback URL is down. A replacement ngrok tunnel was rejected by automatic approval review pending user approval. Reproduced direct-orchestra checkout rejection for buyer-visible configured sessions, wrong main-table seat label (Venue instead of A10), and the existing anonymous matching callback vulnerability. Offline audits: 170/170; separate real-emulator safety audit: 23/24, with the authenticity failure retained. Post-payment admin rendering/staff assignment and automatic delivery are blocked, not counted as passing.

Original baseline records verified unchanged: 1,392 registrants, 1,388 original seats, four original bookings and the original assignment. Application source and dependencies were not changed. Updated both ticketing guides and [durable test report](audits/TICKETING_WEB_STAGING_TEST_2026-10-09.md); private payment links/contact logs remain ignored. No real payment, production write, deployment, commit, push, start/build command or manual payment override was used. Restored local active event APCS2026 and stopped temporary API/relay/audit emulator; original frontend and port-8081 emulator remain running. The normal API was not restarted, to avoid customer notification jobs.

## 2026-10-09 — Removed obsolete local timetable conflict

- Owner authorized deletion of old data blocking publication. Removed only Behring's old November 14 08:00–09:00 event venue time; preserved Group 1's matching draft slot and all groups/links/members.
- Preflight: matching draft revisions 31, no published assignments, four archived test bookings and no active bookings, no event seats/capacity/ownership, no matching special session. Saved a private ignored backup, snapshot-checked the transaction and advanced event/plan revisions together to 32.
- Exact readback passed for the resulting event and preserved draft slots/groups/assignments. The initial JSON-string comparison flagged field ordering; order-independent structural assertions confirmed all expected fields. Real repository preview passed with `canPublish: true`, `errors: []`.
- Updated Local Firestore, architecture and both ticketing guides. Self-review: narrow authorized local mutation, existing schema/revision pattern, no application declarations/imports removed, no stale references introduced, unrelated work preserved. No browser, startup/build, provider calls, publication, production changes, commits or pushes. Owner should refresh the board and rerun preview; normal emulator shutdown export preserves local edits.

## 2026-10-09 — One-hour sample times for local performer sessions

- Updated the local seed script to fill new or reused untimed slots with one-hour ranges every two hours from 08:00, independently per venue/date. Existing timed sessions remain unchanged; same-venue/date overlap candidates are skipped. Linked group time caches update with the slot, following the repository's saveSlot behavior.
- Executed against the current local plan: 12 competition groups plus one attendance group; skipped attendance, filled 11 pending slots, created zero sessions, kept 12 total, and advanced revisions 28 → 29. Private backup and database readback passed; group membership/links were preserved.
- Syntax and focused assertions passed for spacing, date isolation, preservation of existing times, input immutability and rerun safety. Updated Local Firestore, architecture and both ticketing guides; reviewed imports, variables and preview/apply/error paths. No browser, production access, application startup/build, commits or pushes. Refresh both admin pages to see/select the sample times.


## 2026-10-09 — Simplified assigned registrants heading

- Removed the filtered/total count badge beside **Assigned Registrants** at the owner's request. The roster search, pagination, group registration counts and assignments retain their existing behavior.
- Verified JSX/import references and focused ESLint. `Tag` remains used for read-only attendee names; `visibleAttendees` and `attendees` remain used by roster filtering. Browser verification remains with the owner; no start/build, browser, database write, commit or push.

## 2026-10-09 — Orchestra assignment search and registration roster

- Clarified search placement: each group's attendee selector explicitly searches performer/ensemble and teacher names using the existing board matcher. Options show teacher/performance context; attendees assigned to another orchestra group stay visible but disabled, with that group's label.
- Added an **Assigned Registrants** roster below the group editors with performer, teacher, performance group and orchestra group/venue/date columns, matching/total count, clearable name/teacher search and 10-row pagination. It reflects current board membership in draft and published views. Search now filters roster rows instead of hiding group editors; full selection values and duplicate checks continue using all memberships.
- Updated both ticketing guides and manual acceptance steps. No new data fetch, schema or backend write behavior; save is still required to persist local assignments. Self-review and focused lint plus offline actual-component logic checks cover selector filtering/disabled duplicates, readable membership mapping, roster search and editable/read-only/empty paths. Browser acceptance remains with the owner; no start/build, browser, commit or push.

## 2026-10-09 — Search orchestra attendance by performer or teacher

- Added a clearable search beside the Orchestra Attendance heading, using the existing board matcher for case-insensitive, trimmed performer/ensemble and teacher names. It filters groups with matching assigned attendees in editable and published views. Existing repertoire/category matching from that shared matcher also applies.
- Filtering preserves complete row memberships, selector values and registration counts. Duplicate checks still consult all attendance groups. No matches show an explicit empty state; clearing restores all rows. Add group clears the search, and changing events resets it. The existing searchable attendee selector remains available for adding registrations.
- Updated both ticketing guides and the manual walkthrough. No new API/Firestore reads, schema, writes or ticketing behavior. Verification: focused ESLint, offline search-state checks and self-review of imports, full-membership handling and editable/read-only/empty branches; browser acceptance remains with the owner. No start/build, browser, commit or push.

## 2026-10-09 — Orchestra table styling aligned with performance panels

- Removed the attendance table's local dark/gold Ant Design theme. Its white background, light border, 12px corners, subtle shadow and dark heading now match the existing performance cards. It inherits the same Ant Design control styling as the rest of the page. Simplified the attendee placeholder and helper text.
- Owner explicitly approved consistent internal-use styling instead of APCS branding for this component. Assignment, publication and ticketing behavior are unchanged. Updated both ticketing guides and the manual walkthrough with the visual acceptance criteria.
- Verification: targeted ESLint and code review; import/reference sweep confirms no remaining `ConfigProvider` reference in `OrchestraAttendanceTable`. Editable/read-only and empty/table branches retain the same controls and handlers. Browser verification remains with the owner; no start/build, browser, database write, commit or push.

## 2026-10-09 — Independent orchestra attendance below performance sessions

- Added `OrchestraAttendanceTable` beneath Admin Page's performance board. Existing attendance groups load there with venue/date, member selector, registration count and edit/delete controls. The selector reuses loaded eligible registrations, including already assigned performers, and identifies their performance group/teacher. Existing stored members are retained. Published rows are read-only.
- Performance counts, the upper pool, drag/drop, swap, group ordering and Overview now refer to competition groups only. Attendance changes never remove a performance assignment. Both sections retain one revision-checked save, dirty tracking, discard and event-switch handling; Clear All explicitly affects both. Type conversion checks conflicts and resets swap selections; deleting a group removes only its own membership. Export keeps all groups on separate worksheets.
- Backend saveGroup/saveDraft/publication allow one group per purpose for each registration, while rejecting duplicate competition or duplicate attendance membership. Publication and readiness derive `attendanceOnlyRegistrantIds` as attendance members minus competition members. Dual members retain public/winner discovery and checkout based on their performance group; attendance-only members stay excluded. No new collections/fields, automatic free admission, paid-orchestra assignment, payment, email, migration or live database write.
- Updated the domain glossary, business process, architecture, both ticketing guides and [manual walkthrough](ORCHESTRA_ATTENDANCE_WALKTHROUGH.md). This supersedes the earlier all-attendance-members exclusion rule; existing published projections are not automatically rewritten. Frontend/backend must be updated together.
- Verification: 170/170 offline backend audits and 4/4 focused frontend state tests passed. Targeted frontend ESLint had zero errors and the pre-existing unused `handleAutoAssign` warning; backend syntax and whitespace checks passed. The initial Jest attempt hit sandboxed Watchman startup; `--watchman=false` completed successfully. Existing CRA/Browserslist dependency notices remain. No app terminal is attached for dev-server compile-log inspection.
- Self-review: project patterns, requested independent memberships, save/reload/publication/readiness and checkout exclusion are consistent. Removed `SessionDropZone.isAttendance` references were swept; imported group helpers and all conditional branches are defined. Browser/layout, real emulator/production transactions, deployment and provider delivery remain unverified; no start/build, browser, commit or push was used. Owner acceptance follows the linked walkthrough.

## 2026-10-09 — Seed local performer sessions for 12 saved groups

- Added `apcs_service/scripts/seed_local_performer_sessions.js`: read-only preview by default, explicit `--apply`, fixed local emulator/project guards, private ignored backup, matching unused-session reuse, attendance exclusion, null times for new sessions and atomic synchronized revision updates. No frontend or group membership changes.
- Executed against local APCS2026: confirmed 12 competition groups, added 11 slots alongside the existing one for 12 total, revisions 25 → 26. Readback verified sessions/revisions and unchanged groups. A second apply created zero sessions and wrote nothing. Script syntax and refusal without the local host passed; backup confirmed Git-ignored.
- Documented commands, transaction/data boundaries and manual assignment walkthrough in Local Firestore, architecture and both ticketing guides. Preserved the existing 08:00–09:00 session. Flagged group 5's September/November date mismatch and empty groups 7/12; did not infer final times from tentative group labels.
- Self-review: existing draft schema, defined imports/variables and preview/apply/error branches are consistent. No declarations were removed from application files. Production, browser, application startup/build, provider/email jobs, commits and pushes were not used. Owner should refresh both pages, set times and link/save groups manually, then follow publication/readiness separately. Preserve local edits with normal emulator export on shutdown.

## 2026-10-08 — Local Firestore startup guide and production build configuration

- Updated [Local Firestore development](LOCAL_FIRESTORE.md) with three separate terminals, absolute working-directory commands, explicit `--config firebase.json`, existing-data import/export, required backend emulator mode and normal shutdown order. Added port/listener and Google-login troubleshooting after the emulator was launched from the repository root on `8080` while the frontend targeted `8081`.
- Documented independent frontend API/Firestore and backend Firestore selection, inline local variables, production environment cleanup, production backend `NODE_ENV`, and the existing Firestore-only boundary for Auth, payment, storage and email/background jobs. Preserved the snapshot history and existing local data.
- Fixed both frontend Firebase Hosting workflow build steps to set `REACT_APP_ENV: production` and `REACT_APP_FIRESTORE_MODE: ''`. Their previous implicit API selection defaulted to localhost. Hosting previews also use the hosted API/live Firestore; CI Firebase key and deployment credentials remain required. No Firebase initializer, schema, collection, database flow or credentials were changed.
- Verification: **20 offline configuration checks passed**. The actual frontend/backend initialization source was evaluated with mocked Firebase SDKs across local, default and production modes, including invalid modes/hosts and production emulator rejection. Both workflow YAML files parsed; their effective build variables selected the actual hosted API config and initialized frontend Firebase without emulator redirection. Guide commands match the configured loopback port and existing import metadata. Scoped diff whitespace checks passed.
- Self-review: startup commands, port separation, existing documentation anchors and production/runtime versus build-time settings are consistent; no variables/imports/branches were removed from application code. Existing unrelated changes were preserved. No server/emulator start or restart, browser, production build/deployment, database/provider request, commit or push was performed for this update.

## 2026-10-08 — Teacher Award Stats Excel export

- Added **Export to Excel** beside the modal's teacher search and competition-category filter in `SessionAssignmentManager.js`, rendered through `AdminContent.js`.
- Exports all matching teachers across table pages, with the same Teacher, Total, Winners, Sapphire, Diamond, Gold, Silver, Fail and Other / no award columns and the Filtered total row. Includes event/category/search context, numeric counts, styled headers and frozen heading rows. Filename: `TEACHER_AWARD_STATS_<eventId>_<YYYY-MM-DD>.xlsx`.
- Uses existing loaded statistics and saved awards, with no new API calls, Firestore reads/writes, schema changes or score recalculation. Empty results disable export; generation shows loading and errors are caught. Existing unrelated board changes are preserved.
- Verification: targeted ESLint passed with 0 errors and the existing unused `handleAutoAssign` warning. An offline ExcelJS serialize/readback check exercised the actual export handler with 12 teachers and verified filter context, all nine columns, numeric totals, frozen headings, filter range, empty-result guard and error/loading cleanup. Diff whitespace checks passed. No browser, start/build, database access, commit or push. The running frontend compile log is not attached to this chat.
- Self-review: existing columns and filtered datasets reused; handler/state references and loading/error paths are consistent; no declarations/imports were removed, no stale references introduced, and unrelated board edits preserved. Browser layout/download acceptance remains with the owner.
- Manual walkthrough: open Admin Page → Teacher Award Stats; export unfiltered statistics and compare columns/totals. Choose a competition category and search a teacher, export again, and confirm both filters and the total match. For more than 10 teachers, confirm the file contains all pages; for no matches, confirm export is disabled. Open the downloaded file in Excel to check layout and numeric counts.


## 2026-10-08 — Frontend startup config typo

- Removed accidental `e3` text from the first line of `apcs_web/src/config/development.config.js`, resolving the reported `no-unused-expressions` and `no-undef` errors. Preserved the existing local API URL and unrelated working changes.
- Clarified [normal startup and database selection](LOCAL_FIRESTORE.md#normal-startup-and-database-selection): plain startup defaults to production Firestore when emulator variables are unset, while `REACT_APP_ENV` independently selects the local or hosted API.
- Verification: reproduced the exact two errors with targeted ESLint before the edit; the same lint command passed after the edit with one existing anonymous-default-export warning. Code review traced frontend SDK mode, API config selection, backend start script and Admin SDK mode guards. No database connection, browser, start/build command, commit or push was performed.
- Self-review: minimal source edit, no removed declarations/imports or conditional branches, no stale `e3` reference, and database/API mode behavior preserved. A frontend dev server is listening, but its compile log is not attached to this chat; owner confirmation of its recompilation remains pending.


## 2026-10-07 — Local Firestore refreshed from production

- Read-only production traversal exported **7,560 documents** across 18 collection paths; imported into local `127.0.0.1:8081` and verified every document path and encoded field, including 12 nested records. No extra local documents remained.
- Preserved both the running synthetic QA emulator and previous saved database under ignored `.local/firestore-refresh-20261007/`; saved the refreshed Firebase-native export as `.local/firestore-emulator/` for everyday startup. Private paths and runtime instructions: [Local Firestore](LOCAL_FIRESTORE.md#2026-10-07--production-snapshot-refreshed).
- Confirmed the existing API uses emulator mode, then paused it before import and left it paused. Its invoice/email background jobs are not isolated by a database copy, and its existing runtime predates the repair source changes. A current, appropriately isolated API runtime is still needed before ticketing simulation.
- No production writes, provider actions, emails, application-source edits, browser checks, builds, commits or pushes. This was a database refresh, not ticketing acceptance or deployment.
- Self-review: loopback-only import/clear, backups before replacement, exact snapshot verification, persistent export metadata, private Git-ignored files and consistent runtime boundaries across both ticketing guides checked. Existing unrelated source changes preserved.


## 2026-10-07 — Ticketing repair batch implemented (local and emulator evidence; not launch-ready)

- **Plan and decisions:** [repair plan](TICKETING_REPAIR_PLAN_2026-10-07.md). Owner answers: the performance quota is **informational, for orchestra sessions only**; attendance groups carry **venue and date only**. Classification is draft-only and grants no admission. Legacy migration is excluded.
- **Implemented repairs:**
  - (1) Durable `ticketPaymentReceipts` written before fulfillment by both Paper.id callback routes. HTTP 500 when no receipt can be stored. A startup and 2-minute recovery job replays receipts; confirmation is sent once.
  - (2) Early callbacks are replayed after checkout saves the invoice.
  - (3) Lost or failed invoice outcomes recover only through Paper.id's authenticated invoice-detail API (number, paid status and total must match). Inventory stays held until then; mismatches and cancelled bookings become `needs_review`, shown on Public Customers.
  - (4) Seat generation moved to protected backend transactions that preserve locked, booked and canonically owned chairs.
  - (5) Paid unselected-seat assignment moved to one protected Admin SDK transaction with alias, ownership, tier and quantity checks; `physicalSeatKeys` stay aligned.
  - (6) Admin Page **Orchestra attendance** groups persist through save and reload, are excluded from publication, seat generation and readiness, and are published as `attendanceOnlyRegistrantIds`, which discovery hides and checkout rejects. Direct orchestra checkout is unchanged.
  - (7) Orchestra direct sales, assignment and settings no longer use competition-layout ceilings or reject by quota. Headcounts stay exact; competition capacity is unchanged.
- **Files:**
  - Backend: new `PublicTicketPaymentReceiptRepository`, `PublicTicketPaymentService`, `PublicTicketPaymentRecoveryJob` and `TicketSeatAdminRepository`. Edited `PublicTicketRepository`, `PaperRepository` (`getInvoice`), both callback controllers, `OrchestraAssignmentRepository`, `CompetitionPlanningRepository`, `PaymentRoute` and `index.js`.
  - Frontend: `SessionAssignmentManager`, `SeatEvent`, `PublicCustomersList`, `PerformerSessionsSettings`, `OrchestraSettings`, `OrchestraAssignments`, `apis/index.js`, `firestore.rules`.
- **Verification:**
  - Offline audits: **168 pass / 0 fail**. That is 153 existing checks, with five orchestra assertions and the browser staff-assignment test explicitly revised for the new policy and backend path, plus 15 new regressions. Mutation checks confirmed the new tests fail when key guards are removed.
  - Backend Jest: 34/34. Frontend lint (scratch ESLint, recommended React/hooks rules): the same 12 pre-existing problems as HEAD, none new.
  - Emulator integration (8082, guarded empty demo project), two runs: **23 pass / 1 fail**. The remaining failure is the deferred unsigned-callback finding. Results are in [ticketing-emulator-results-2026-10-07-repair.json](audits/ticketing-emulator-results-2026-10-07-repair.json); the historical 13/7 file is unchanged.
  - Historical probes ([diagnostics](audits/ticketing-readiness-probes-2026-10-07.cjs), unchanged): 5 still reproduce — stale price/eligibility and overlapping retry (deferred), legacy capacity (excluded), and the intended strict rejection of an unverified direct fulfillment. The other 6 no longer execute against the changed modules or policy.
- **Not verified:** browser UI (owner walkthrough: [TICKETING_REPAIR_WALKTHROUGH_2026-10-07.md](TICKETING_REPAIR_WALKTHROUGH_2026-10-07.md)), deployed rules/indexes, production, live Paper.id outage recovery and load. The running API was not restarted. No staging purchase, production write, build, start, commit or push.
- **Deferred:** callback authenticity, global-settings route, rate limiting, slow-checkout recovery, stale price/eligibility reads, provider URL handling, legacy paid capacity, client-side Paper.id Mark Paid, production opening configuration. If a lost invoice response never receives a callback, it still needs manual reconciliation (Paper.id offers no invoice-number search).
- **Self-review:**
  - Standards: callback-repository rule respected (new modules are promise-based; no throws inside `executeDatabaseOperation` callbacks). English-only copy. Mixed CRLF line endings restored.
  - Spec: the seven items match the plan.
  - Hygiene: no stale imports or references (removed `capacityIdFor`, unused Firestore imports and the now-unused `PublicTicketService.handlePublicTicketWebhookPaid` wrapper; the pre-existing `orderBy` warning remains).
  - Conditional branches: attendance/competition branches in the modal, header and generation reviewed.

## 2026-10-07 — Final agent prompt and handoff package completed

- Added the durable [copyable implementation prompt](TICKETING_REPAIR_PROMPT_2026-10-07.md) and linked it from the [detailed handoff](TICKETING_REPAIR_HANDOFF_2026-10-07.md). It includes all five original selected repairs, classify/hide-only orchestra groups, no competition-derived orchestra capacity ceiling, separate quota semantics, legacy exclusion and preserved deferred findings.
- Consolidated existing source/evidence/test references and explicit emulator/staging, private-contact, nested repository and manual UI boundaries. Rechecked listener presence for API/ngrok/QA Firestore; diagnostic port 8082 remains stopped. No test, application repair or provider/data mutation was performed for this documentation task.
- Self-review checked final scope against owner decisions, evidence versus changed policy, links/source paths, secret redaction and whitespace. Historical 13-pass/7-fail emulator evidence remains unchanged. Future implementation and production acceptance remain outstanding.

## 2026-10-07 — Owner selected staff-managed orchestra capacity

- Owner chose no system orchestra admission ceiling as the simpler policy for flexible seating. Added consistent removal of competition-derived orchestra total/tier ceilings to the next chat's scope; retain competition capacity, payment/quantity/idempotency validation and accurate headcounts.
- Recorded that the separate performance-linked quota (earlier proposed as 9999) needs explicit guard-versus-informational treatment in the implementation plan. No independent capacity field or pre-payment admission-reservation redesign is requested. Updated handoff, prompt, both guides, architecture, audit scope cross-reference and glossary. This is an accepted operational responsibility, not a proven physical-admission guarantee.
- Documentation only: no application code/configuration/provider/data mutations; whitespace, scope consistency and saved evidence checked. Original emulator results remain unchanged.

## 2026-10-07 — Orchestra capacity domain clarification recorded

- Owner clarified that the numbered competition layout is not the orchestra admission ceiling; orchestra seating can be expanded for its separate session. Rechecked coupling in orchestra settings, group assignment and direct public checkout, including tier limits still derived from competition seat rows.
- Recorded independent editable orchestra capacity as the recommended policy, with staff-managed admission as an alternative awaiting the owner's answer. Neither option was implemented or treated as a guaranteed fulfillment fix. Updated handoff, both ticketing guides and architecture; original audit evidence remains unchanged. Documentation-only verification; no application/data/provider action.

## 2026-10-07 — Repair handoff and owner scope clarified

- Created [the implementation-chat handoff](TICKETING_REPAIR_HANDOFF_2026-10-07.md) with the selected five payment/generation/staff repairs, saved test evidence, source anchors, local environment/authorization boundaries, deferred risks and verification expectations. Existing audit findings remain historical and unrepaired.
- Recorded the new Admin Page **Orchestra attendance** group feature: hide its members from ticketable performance choices, preserve public direct orchestra purchases without name selection, and enforce backend as well as UI consistency. Owner clarified **classify and hide only; admission is handled separately**. This does not reserve attendance or resolve the original paid-quota guarantee.
- Excluded legacy capacity migration at the owner's request. Traced current group hydration/save/publication/discovery/checkout and documented missing classification support; no application code, schema, database records or provider state changed. Updated both ticketing guides, architecture, glossary and current audit cross-reference.
- Self-review: selected versus deferred scope, new feature versus existing behavior, evidence links, nested repository changes, secret-free handoff and manual browser constraints checked. No application test rerun was needed for these documentation-only changes; existing 13-pass/7-fail safety baseline is preserved.


## 2026-10-07 — Ticketing audit extended with real emulator and Paper.id staging

- Verified the running API's emulator mode and ngrok target; discovered Firestore port 8081 was offline. Inspected the saved historical snapshot separately, then used clean QA databases to avoid copied-customer cancellation/reminder side effects. The first contaminated imported-data test run was discarded.
- Added a guarded [real integration audit](../apcs_service/audit/ticketing-emulator.integration.cjs), [isolated emulator config](../firebase.ticketing-audit.json), [20-case results](audits/ticketing-emulator-results-2026-10-07.json) and [reproduction guide](audits/TICKETING_EMULATOR_AUDIT.md). Final results: **13 pass, 7 fail**, explicitly retaining release blockers. Exact-version Web SDK was installed only in a temporary directory; app dependencies/lockfiles were untouched.
- Public competition, winner and direct orchestra purchases created staging invoices and settled through Paper.id's documented simulator. Three genuine ngrok callbacks returned 200; local bookings/receipts persisted PAID and independent provider reads showed paid. Owner confirmed both invoice and APCS confirmation email arrival. No real payment or production write was made.
- Reproduced 45.489/30.759-second checkouts against a 30-second frontend timeout; shared-IP polling returned 99 successes and 11 rate-limit rejections. Missing-token staff settlement returned 401. Preserved existing frontend work, including its `e3` startup issue and incomplete dependencies.
- Saved 16 local QA documents privately; original saved export unchanged. Port-8082 diagnostics stopped; port-8081 QA emulator, user API and ngrok retained for review. Updated both ticketing guides, architecture and [launch report](TICKETING_READINESS_AUDIT_2026-10-07.md). Self-review: guarded local targeting, external-call substitution, separate staging authorization, source/result consistency and preserved unrelated changes. No application repair, browser, app start/build, deployment, commit or push. Launch remains blocked.

## 2026-10-07 — Initial read-only ticketing audit completed; launch blockers remain

- Audited public/registrant entry, assignment data, checkout/idempotency, invoice creation, both payment callbacks, cancellation/sweeper, staff seat assignment, seat regeneration, legacy reservations and post-payment orchestra fulfillment. [Detailed findings and acceptance checklist](TICKETING_READINESS_AUDIT_2026-10-07.md).
- Production GET checks confirmed APCS2026 draft revision 25, zero public/winner discovery entries, enabled eligibility with only the October 3 date, and orchestra options absent from their venue-time projection. This is current configuration evidence; no deployed commit or payment ledger was verified.
- Existing offline suite: 153 passed, 0 failed. Added a source-executing, in-memory [diagnostic artifact](audits/ticketing-readiness-probes-2026-10-07.cjs) with 11 observations, including failed/early callback acknowledgement, ambiguous invoice-payment recovery rejection, missing callback authentication, stale regeneration overwriting a lock, legacy capacity bypass and paid orchestra assignment rejection. Successful diagnostic execution confirms observations, not safety.
- Updated both primary ticketing documents. Application code, schema, database/provider state and email delivery were not changed. No browser/start/build/deploy/commit/push actions. Self-review checked source evidence, observation-versus-inference boundaries, fictional probe contacts and preservation of existing changes. Launch remains blocked pending repairs and independent provider/database/UI acceptance.

## 2026-10-05 — White background for public venue maps

- PublicTicketBookingPage renders the venue floor-plan image on white with a light border, making dark labels in transparent SVGs readable. Surrounding ticketing panels retain their dark theme; booking logic is unchanged.
- Verification: code self-review and ESLint. Manual walkthrough: select a competition session with a venue map and confirm its row labels are readable against white on desktop and mobile.


## 2026-10-05 — Venue image save correction

- Venue Settings image/name-only edits now call `POST /venue-settings/:eventId/:venueId/metadata` with a current Firebase ID token. Whitelist authentication is required. This avoids the browser Firestore rule that protects the whole `venues` array for planning events.
- The backend transaction reads the latest event and changes only the selected venue's label and HTTPS image URL. Sessions, seat configuration, extra venue fields, other venues and schedule state are preserved. Stale label/image edits are rejected with a refresh message.
- Upload completion is required before saving; download-URL errors are caught and specific save failures are displayed. SVG files continue through the existing Firebase Storage upload path; no Storage permissions were changed.
- Scope: image/name-only edits to existing venues. Adding/deleting venues or changing seat capacity retains the existing protected flow; this endpoint does not bypass those safeguards.
- Offline verification: metadata transaction regression tests and frontend lint. Manual acceptance: edit Behring, upload `Behring-01.svg`, wait for upload success, save, then reopen and confirm the new image and unchanged seat rows/sessions. Frontend and backend must both include this change. Browser, deployed Storage rules and production acceptance remain unverified.


## 2026-10-04 — Local duplicate venue-time cleanup

- At the owner's request, removed only Behring Theatre (`Venue_lnssq2n1`) / `2026-11-14` / `08:00-09:00` from the local emulator's `events/APCS2026.venues[].sessions`. The identical linked draft slot remains intact. No production data was changed.
- Draft-mode Performer Sessions displays plan `draftSlots`, while publication also validates existing event venue times. An older entry in that separate projection can therefore block a draft without appearing as a second row. Do not ignore this guard globally; investigate the specific stored entry before cleanup.
- Saved the previous venue configuration to `/private/tmp/apcs2026-duplicate-venue-time-backup-20261004.json`. Transaction checked the draft state and unchanged venue configuration before deletion. Readback confirmed removal and unchanged draft slots; the actual publication preview at revision 51 returned `canPublish: true` with no errors. The schedule was not published.

## 2026-10-04 — Visible group assigned times

- Admin Page group headers show a dedicated gold **Assigned time: HH:mm-HH:mm** badge below the heading, including collapsed groups whose videos fit within the session. Groups without a time show **Time not assigned**. Video totals and overrun warnings remain separate.
- The badge uses the board's existing `session.time`, resolved from the linked planning slot (or the legacy event timeslot). It reflects current board edits; use Save to persist them. No new data reads, writes or schema changes. Headers and video metadata wrap when space is limited.
- Verification: focused ESLint passed with zero errors and one existing unused `handleAutoAssign` warning. Self-review confirmed the assigned and pending branches use the existing time prop, the new icon is imported, and no variables were removed. Diff whitespace check passed; browser appearance remains for owner verification.
- Manual walkthrough: check the saved second group shows **Assigned time: 09:00-10:00** without an overrun warning; check the first and third retain their time badges and overrun warnings; check a group without a final time shows **Time not assigned**. Edit its linked session, keep it on the board, save and reopen to confirm the badge reflects the saved time.

This document tracks features and changes made to the APCS project over time.

## 2026-10-04 — Performer session usage markers

- Performer Sessions shows a gold **Used in Admin Page** marker with the linked group label for draft and published planning sessions. A linked draft counts as used even before performers are assigned. Legacy sessions show the saved registration count; empty assignments are **Unused**. Seat generation remains a separate status.
- Usage comes from the existing event planning state or the event-scoped assignment API used by AdminContent's SessionAssignmentManager. Unsaved Admin Page edits are reflected after saving and reopening Performer Sessions. Failed reads show **Usage unavailable**, rather than incorrectly marking sessions unused. No schema or write-path changes.
- Manual walkthrough: save a linked group on Admin Page, reopen Performer Sessions and check its gold marker and label; check an unlinked draft shows Unused. For published sessions verify both usage and seat-generation labels. For legacy events save an assignment and verify its registration count. Browser verification remains with the owner.

- Verification: focused ESLint passed with zero errors or lint warnings; JSX branches, declared state/helper references and usage keys passed self-review. `git diff --check` passed. No browser was launched.

## 2026-10-04 — Local Firestore startup documentation

- Clarified that everyday development starts the emulator with saved-data import and export-on-exit, followed by the API and web app in separate terminals. Loading is part of emulator startup; production snapshots do not need to be copied again each session.
- Documented normal shutdown persistence, reuse of an already-running emulator, explicit local API selection, and production environment defaults.
- Verification: reviewed commands against the existing Firebase configuration and frontend/backend mode guards; documentation self-review and diff whitespace checks passed. No application or browser was launched.

## 2026-10-02 — APCS2026 all-winners email campaign

- Added **Send to All Winners** to the Scoring Recap header, enabled only for the selected APCS2026 event. It gathers finalized, synced winners across competition categories, independent of category/table filters.
- Added paginated event-scoped registration reads and score reads bounded to linked IDs. The combined preview shows competition category, uses one shared PDF, and refreshes eligibility/sync checks before sending.
- Reused per-performer delivery history, personalized messages, test sending and Sapphire-as-Diamond wording. No email was sent during implementation. Keep the modal/page open until sending finishes.
- Verification: 15 focused frontend tests passed, ESLint reported zero errors and one existing ScoringRecap unused-variable warning, and diff/self-review checks passed. Live data and browser/inbox acceptance remain unverified.

## 2026-10-02 — Shared ensemble result PDFs

- For ensemble registrations, both comment-sheet and certificate PDFs may list complete performer names separated by `&`. For example, `NATANIA JANICE & GRACE FRANEL CHAO.pdf` matches either full name, ignoring whitespace, case and Unicode composition. Each performer receives the shared PDFs separately. Folder matching, Send One and backend validation use this rule. Partial names and multiple matching files remain blocked; solo filenames must match the whole performer name.
- Reused existing PerformanceCategory; delivery identity and recipient snapshot are unchanged.

## 2026-10-02 — Whitespace-insensitive result PDF matching

- Comment-sheet and certificate filenames now match performer names ignoring all whitespace, case and Unicode composition, consistently in folder matching, Send One validation and backend checks.
- Names/files that become duplicates after normalization still block automatic matching. Original displayed names and filenames are preserved.

## 2026-10-02 — Non-qualifier preview age categories

- Added the registrant's assigned age category to each performer row in the non-qualifier email modal and the Send One confirmation, helping staff distinguish duplicate names when selecting certificates.
- Reused Scoring Recap's category labels and loaded registration data, including specific ensemble age categories; missing values show Unassigned. No additional database reads or changes to PDF matching or delivery identity.

## 2026-10-02 — Justified result emails and real winner PDF simulation

- Applied inline justified alignment to both winner and non-qualifier email bodies and their paragraphs, preserving existing bold emphasis.
- The winner test already accepts the selected shared guidelines PDF. Prepared a local test email simulation with the supplied `WINNER ANNOUNCEMENT.pdf`; no SMTP send is required for local review.

## 2026-10-02 — Winner email attendance and guidelines emphasis

- Bolded “confirm your attendance” and “all important event guidelines and performance information” in winner result emails, including test invitations.
- Extended existing email audit assertions and reviewed the template branches for consistency. Manual inbox review requires a backend restart and a newly sent test email.

## 2026-10-02 — Non-qualifier email attachment text alignment

- Applied inline justified alignment to the bold E-certificate and E-comment sheets sentence in non-qualifier result emails sent from Scoring Recap, including test emails.
- Updated the existing email audit assertion. Manual inbox review remains the visual acceptance step; restart the backend before sending a new test email.

## 2026-10-02 — Sapphire invitation wording held for separate announcement

- Winner invitations now display **DIAMOND WINNER** for recipients whose saved result is Sapphire, in both HTML and plain text. The test invitation uses the same display rule. Silver, Gold and Diamond invitation wording is unchanged.
- Sapphire remains eligible for the winner campaign, and the preview and backend delivery record retain the actual saved award for staff tracking. This email does not reveal the Sapphire tier; the admin team will announce it separately.
- Focused backend audits and source self-review cover the displayed wording, absence of Sapphire in the email, preserved saved award and existing winner eligibility. No browser, live email, deployment, start/build command, commit or push was performed.

## 2026-10-02 — Registrant Dashboard award filter

- Added a clearable award selector for Gold, Diamond, Silver, Fail and Sapphire. It matches saved `finalAward` values regardless of casing or surrounding whitespace and combines with existing filters before pagination, totals and filtered export selection. Changing or clearing it resets pagination to page 1; missing awards are not treated as Fail.
- Added a hover hint explaining that Sync Awards refreshes saved awards after scoring changes. No additional Firestore reads or writes are needed.
- Manual walkthrough: select each award and compare rows with saved results after Sync Awards; combine an award with event/category/search filters; change the award from a later page and confirm page 1; clear it and confirm the remaining filters still apply; check that filtered export includes only matching registrations, and an empty match shows zero rows.
- Verification: source self-review covers state wiring, filter dependencies, all five options, clearing, and pagination/export consistency. No identifiers or rendering branches were removed. Documentation whitespace checks passed. Targeted ESLint could not run because this checkout has no installed ESLint executable/frontend dependencies. Browser acceptance remains with the owner; no browser, start/build command, commit or push.

## 2026-10-01 — Optional local Firestore and production snapshot

- Added explicit Firestore-only emulator switches for the React client and Express API, using port 8081 because the API uses 8080. Both applications retain production Firestore unless explicitly switched; local mode fails if the emulator is unavailable.
- Added a read-only production snapshot exporter and emulator-only importer for top-level and nested Firestore documents. Snapshots stay in ignored, owner-only `apcs_service/.local/firestore-snapshots/` and contain real production data. Auth, S3, Paper.id and email configurations are unchanged.
- Documented setup, refresh, persistence and cost in [Local Firestore development](LOCAL_FIRESTORE.md). The 1 October production copy contained 7,171 documents: 7,159 top-level and 12 nested. The local emulator counts matched all 16 production top-level collections, and its data was exported privately for reuse.
- Verification: backend emulator connection and restart persistence checked against local counts; frontend Firebase initialization passed focused ESLint; script syntax and changed-file whitespace checks passed. No browser, app start/build command, production write, commit or push. Self-review found consistent mode guards, no removed identifiers or stale references, and no UI branch changes.

## 2026-10-01 — Competition-only Seat Occupancy

- Removed legacy numbered orchestra rows from Seat Occupancy. Its table and subtitle now describe competition seats only; Orchestra Settings and Orchestra Assignments remain the headcount views for free-seating orchestra attendance.
- Preserved orchestra sessions, historical seats and booking data. Historical orchestra locked-seat rows no longer expose Seat Occupancy's release entry point, so older bookings that need reconciliation require a separate controlled review.
- Verification: source self-review and changed-code consistency checks; browser acceptance remains with the owner. No live Firestore writes, browser, start/build command, commit or push.

## 2026-10-01 — E-certificate and comment sheet in fail result emails

- Non-qualifier batch preparation now selects separate E-certificate and comment-sheet PDF folders. Each folder matches exact performer-name PDF basenames; both files are required before a batch send. Sending one performer requires choosing both PDFs on that row.
- The backend validates both PDFs and names before reserving a delivery, sends two distinct attachments, and records the E-certificate filename/hash alongside the existing comment-sheet fields. The authenticated request limit is 12 MB to allow two PDFs of up to 4 MB each. Winner messages continue to use one shared guidelines PDF.
- The fail email replaces its bordered attachment callout with the bold sentence “Please find below your E-certificate and comment sheets.” Test fail emails use two generated dummy PDFs, fictional Alex Example, a `[TEST]` subject and the fixed test destination; real sends use each performer's saved identity and the two selected files.
- Verification: focused backend audits, frontend utility/API tests, syntax, lint and source self-review. Browser file selection and inbox delivery remain for owner acceptance. No live email, deployment, start/build command, browser, commit or push was performed.

## 2026-09-29 — All registrants Excel export in Scoring Recap

- Added **Export All Registrants to Excel** beside **Export Winner Comment Sheets by Award**. Downloads one `.xlsx` workbook with one worksheet and only Full Name, Competition Category and Award, covering all registrations/categories in the selected event. Table filters and pagination do not limit this export.
- Includes winning tiers, Fail and unscored registrations (`N/A`); uses the existing scoring calculation with current manual/video penalties. Unfinished results remain provisional. Ensembles occupy one registration row with performer names joined by ` & `; registration-contact names are never substituted. Category/configuration read errors cancel the whole export. No database writes, schema/dependency changes or edits to the existing ZIP export.
- Manual walkthrough: select an event, leave the competition category empty and click the new button. Open the workbook in Excel and check its single worksheet and exact three headers; compare winners, Fail, an unscored entry and an ensemble. Apply a restrictive category/search/status filter and export again: the workbook must still include the entire selected event. Switch events and check the filename/data scope. An empty event should show a notice with no download.
- Verification: focused ESLint passed with zero errors and one existing unused `juryMap` warning; existing CRA/Browserslist notices remain. A mocked execution of the actual export handler generated/reopened the workbook and checked exact headers, winner/Fail/N/A rows, custom categories, ensemble/name fallbacks, empty-event handling and no partial download on read failure. This verifies workbook plumbing with stubbed score calculation and Firestore reads; browser/live data acceptance remains with the owner.
- Self-review passed for standards, requested scope, declared imports/state, branch consistency and reference hygiene; no variables/functions/imports were removed. No app terminal is attached, so running-dev-server compilation is unverified. No browser/start/build, live database actions, commits or pushes; unrelated changes preserved.

## 2026-09-28 — Public performance seat-selection add-on

- Enabled the existing `seat_selection_performer` add-on for Public Buyer → Watch a Performance. The controls, cart/review pricing, submitted add-ons and checkout-attempt fingerprint now include public performance seat selection. Other public add-ons remain excluded; direct orchestra purchases still have no add-ons or numbered seat selection.
- Backend permits only performance seat selection for public competition bookings and retains server pricing and seat quantity/tier/session/availability/ownership validation. Selected seats follow the existing Paper.id/manual-payment reservation and fulfillment paths. Public orchestra entitlement stays one place per purchased performance ticket, without performer allowance or extra places for add-on charges. No schema or collection change.
- Updated both ticketing guides, architecture and the [owner walkthrough](TICKETING_FREE_SEATING_WALKTHROUGH_2026-09-19.md#public-performance-seat-selection--28-september-2026).
- Verification: all 144 backend audits passed, including five new public seat-selection checks covering Paper.id/manual payment, partial selection, server pricing, unchanged attendance, invalid seats/add-ons and orchestra rejection. Focused frontend lint, backend syntax and changed-code whitespace checks passed; existing CRA/Browserslist notices remain. Source self-review passed for standards, scope, declared state/dependencies, cart/review/submission consistency and conditional paths. No state/import/function removal; the former blanket public add-on restrictions were swept for stale references.
- Browser acceptance remains with the owner; no app terminal was attached to check a running frontend compiler. No browser/start/build commands, live database writes, real invoice/email calls, deployment, commits or pushes. Unrelated existing changes were preserved.

## 2026-09-28 — Filtered totals in Teacher Award Stats

- Added a total row for Sapphire, Diamond, Gold, Silver, Fail and Other / no award in the Admin Page session-assignment Teacher Award Stats modal. Totals follow the competition category and teacher search across all pages, with zero totals when no teachers match.
- Added Winners (excluding Fail) per teacher and in the total row: Sapphire + Diamond + Gold + Silver. Total (including Fail) includes all counted registrations, including Other / no award. Existing counting remains one registration per entry, including ensembles; registrations without teacher names remain excluded.
- Manual walkthrough: open Teacher Award Stats, select Piano (or another available category), compare each award total with the sum of teacher rows across pages, verify Winners equals the four winning tiers and overall Total equals Winners + Fail + Other / no award. Search one teacher, clear filters, and check an unmatched search yields zeros.
- Verification uses focused ESLint, calculation checks and source self-review; browser acceptance remains with the owner. No database writes, build/start commands, commits or pushes.

## 2026-09-28 — Smaller result-email scope using saved awards

- Supersedes the shared-package migration below: restored the original frontend calculator and video-rule matcher byte-for-byte, removed shared source/release tooling, vendor artifacts and package dependencies, and restored both manifests/lockfiles. Existing dashboards, exports, award sync and session management retain their calculation/data paths.
- Email backend reads saved `finalAward` and `averageScore`; it does not calculate jury scores or penalties. Missing/invalid saved results, outdated rule revisions, unfinished jury results and changed preview snapshots block sending. Existing performer greetings, PDF selection, fixed dummy tests and delivery tracking are retained.
- Either campaign blocks the whole filtered scope when a finalized row needs syncing or lacks saved results, including tier changes. Staff must sync and refresh after edits; same-revision unsynced inputs cannot independently be detected by the backend because no input fingerprint/sync timestamp exists.
- Verification: all 178 relevant frontend tests and 139 backend audits passed, including 22 result-email cases. Focused lint has zero errors; Node syntax, dead-reference checks and CRLF-aware whitespace checks passed. Original scoring files/manifests/lockfiles match the pre-refactor versions exactly. Self-review covered standards, requirements, imports, conditional branches and saved-result consistency. Frontend tests ran with Watchman disabled after its sandbox launch failure; existing Firebase Analytics/toolchain warnings remain.
- Updated architecture, approved email plan, owner walkthrough and consistency report. Historical entries below describe earlier uncommitted approaches; the smaller scope here is the current implementation. No browser/start/build, live database changes, real email send, deployment, commit or push performed.

## 2026-09-28 — Verify dashboard, sync and session scoring consistency

- Traced Registrant Dashboard's Sync Awards controls, Admin Content's Sync Jury Scores control/session board, Scoring Recap calculations/exports, and the shared award-synchronization data/persistence path. Existing button handlers and session-management code were preserved.
- Compared the old calculator and award-sync decision logic against the shared module over 17,280 cases; all results matched. Added mocked integration coverage for actual sync writes, event-specific configs, idempotency, batching and persistence failure. All 179 focused frontend and 29 focused backend/shared tests passed; lint and whitespace checks passed.
- Documented the existing session-board freshness limitation: it uses saved `finalAward` values and an in-memory snapshot, so score/penalty changes require a successful sync and reopening/reloading the board. No automatic reload was added because it could discard unsaved assignments. See [verification report](SCORING_CENTRALIZATION_VERIFICATION_2026-09-28.md).
- Browser/live Firestore button acceptance remains unverified. No production writes or real emails were sent; changes remain uncommitted.

## 2026-09-28 — One shared scoring implementation for frontend and backend

- Moved existing scoring/penalty/award calculations and video-rule matching into `shared/scoring/index.js`, consumed by both apps as `@apcs/scoring` 1.0.0. Existing frontend calculator exports are retained as compatibility adapters; pages, exports and award synchronization keep their current imports.
- The email backend now imports the shared package directly. Removed the initially generated backend calculator and its synchronization script. No scoring thresholds, rounding, penalty rules or event data were changed.
- Both app manifests/lockfiles pin the same package artifact, included in each `vendor/` directory so standalone deployment does not depend on sibling source trees. A release helper packages one immutable version for both apps; source/package audits and frontend function-identity tests catch drift.
- Added shared behavior tests and maintenance/deployment documentation (removed when this approach was superseded). All changes remain uncommitted; no browser/start/build, deployment, production data mutation or real email send was performed.
- Verification: 141 backend audits, 176 focused frontend tests, and five direct shared-module tests passed. Both installed packages match the canonical source and each other; a standalone offline install/calculation smoke check passed without either app source tree. Frontend frozen-lockfile install, focused lint, syntax, whitespace and stale-reference checks passed. Existing scoring behavior and thresholds were preserved; package artifacts and both lockfiles are ready for coordinated releases.

## 2026-09-30 — Non-qualifier greeting and sign-off emphasis

- Bolded the performer name after “Dear” and “APCS Team” after “Best regards” in non-qualifier HTML emails. The plain-text wording, recipient resolution, attachment and delivery behavior are unchanged. The same template serves dummy and real sends; all 24 result-email audits and backend syntax checks passed. Inbox rendering remains for owner verification.

## 2026-09-30 — Winner invitation greeting and WhatsApp link

- Restored “Congratulations!” immediately after the bold performer greeting in both HTML and plain text. The bold contact number now opens the specified WhatsApp chat in HTML; the plain-text fallback retains the number. The non-qualifier template and recipient/delivery flow are unchanged. All 24 result-email audits, backend syntax checks and whitespace checks passed; no browser or live email send was performed.

## 2026-09-30 — Faster result-email preview

- Diagnosed the preview list delay with a deterministic mocked-Firestore timing test: 15 registrations with 120 ms read latency took 7.4 seconds because registration and delivery reads were serial. Bounded concurrency of six reduced the same test to about 1.46 seconds while preserving recipient order and all validation. All 24 focused result-email audits passed, plus backend syntax and whitespace checks. Live API latency remains unmeasured; no browser, Firestore, or email send was used.

## 2026-09-30 — Revised winner invitation wording

- Updated winner test and real-email copy to the supplied invitation wording, bolded the performer name and requested details, and removed the redundant heading inside the email. The shared APCS banner/footer and existing event-details card remain. Winner date fields now open with 12 October 2026 for confirmation and 19 October 2026 for the rundown, while remaining editable; backend-only dummy tests use the same defaults. Non-qualifier copy and send behavior are unchanged. All 23 result-email backend audits, targeted frontend lint, backend syntax checks and whitespace checks passed. No browser or live email verification was performed.

## 2026-09-30 — APCS branding for scoring result emails

- Routed winner and non-qualifier result messages, including dummy tests, through the shared APCS email layout for the logo banner, font, content card, and copyright footer. Preserved the existing English message text, recipient selection, PDF attachments, and delivery tracking. Backend restart and a new owner-run test email are needed to inspect the rendered inbox result; no live email or browser verification was performed.
- Refined the HTML presentation: winner invitations now have a clear heading, highlighted award, event-details panel and key-date panel; non-qualifier results have a restrained heading and bordered attachment note. Plain-text copy and sending behavior are unchanged. Offline audit and syntax checks cover the generated content; inbox appearance remains for owner verification.

## 2026-09-30 — Single non-qualifier result email

- Added a per-performer PDF picker and **Send One** confirmation to the non-qualifier preview. Staff can send one selected row without preparing a complete comment-sheet folder. Explicit selection handles duplicate names while retaining exact PDF-name matching and the backend's saved-result, identity, authorization, attachment and delivery-state safeguards. The batch workflow remains available and keeps its duplicate-name block.
- Focused verification: 23 result-email backend audits and 8 frontend utility tests passed; targeted ESLint, backend syntax checks, and whitespace checks passed. No browser, live SMTP, or Firestore verification was performed; owner acceptance uses the documented single-row walkthrough. Changes remain uncommitted.

## 2026-09-28 — Performer result emails from Scoring Recap

- Added winner/non-qualifier campaign buttons with performer-level previews for finalized rows in the currently filtered APCS2026 table. Silver, Gold, Diamond and Sapphire receive their actual award in the invitation; Fail receives the approved result announcement. Each performer uses their own name/email, including ensemble members.
- Staff select a local comment-sheet folder for exact name-to-PDF matching, or one shared winner guidelines PDF with required confirmation/rundown dates. Missing/ambiguous matches and invalid emails block preparation. Each message has exactly one PDF, limited to 4 MB.
- Added fixed-recipient dummy tests to `renaldolouis555@gmail.com`, protected backend endpoints, authoritative live score/recipient checks, and per-performer transactional delivery tracking. Successful recipients are skipped on retry; ambiguous SMTP outcomes require provider review before any repair/resend.
- Added backend-only Firestore delivery-record rules, offline tests, and [owner walkthrough](SCORING_RESULT_EMAIL_WALKTHROUGH.md). The initial generated calculator was subsequently replaced with the shared package described above. Browser, deployed rules, live Firestore/SMTP and inbox acceptance remain unverified. No live emails or deployment performed; all changes remain uncommitted.
- Verification: the backend audit suite passed 139 tests, including 22 result-email cases. Focused frontend suites passed 36 tests; changed frontend files lint with zero errors and three pre-existing warnings. Self-review checked standards, requested behavior, declared imports/state, conditional branches, and stale references. Syntax and whitespace checks passed with the backend's existing CRLF convention preserved.

## 2026-09-27 — Competition category filter in Teacher Award Stats

- Added a competition category selector to the Admin Page Teacher Award Stats modal. Its options come from the selected event's loaded registrants, and selecting a category recalculates each teacher's award counts from registrations in that category.
- The teacher search continues to filter the resulting rows. Reopening the modal resets the category to all competitions. The view remains read-only and includes assigned and unassigned registrants.

## 2026-09-27 — Age category on Session Overview registrant cards

- The Admin Page Session Overview modal now shows each registrant's age category in the Registrants tab. Stored category keys are resolved through the same registration label maps used by Scoring Recap, including instrument-specific and ensemble categories.
- Missing categories display "Not set" and unknown legacy keys display their stored value. This is a read-only UI change; no database or assignment data changed. Browser verification remains with the owner.

## 2026-09-27 — Teacher award statistics on the Admin Page

- Added a Teacher Stats button beside Overview. Its searchable modal groups the selected event's registrants by trimmed, case-insensitive `teacherName` and shows counts for Sapphire, Diamond, Gold, Silver, Fail, and other or missing awards.
- Counts use each registration's `finalAward` with `achievement` as the fallback and count each registration once, including ensembles. The statistics include assigned and unassigned registrants; the FAIL exclusion from the unassigned pool does not remove them from award statistics.
- This is a read-only view derived from the existing event registrant load; no database schema, backend endpoint, or assignment data changed. Browser verification remains with the owner.

## 2026-09-27 — Exclude FAIL results from the Admin Page unassigned pool

- The Unassigned Registrants list and its counts omit registrants whose effective award (`finalAward`, falling back to `achievement`) is `Fail`, ignoring case and surrounding spaces.
- Auto-Assign uses the same eligible pool, so it cannot silently assign a FAIL registrant hidden from the list. Previously assigned FAIL registrants remain visible in their session; no assignment data is changed by this display filter.
- No database schema or backend endpoint changed. Browser verification remains with the owner.

## 2026-09-27 — Teacher list in Admin Page session overview

- Added a Teachers tab to the existing Session Overview modal on the Admin Page. Each venue's session column retains its date and time and lists each assigned teacher once, even when several registrants share that teacher.
- Teacher names come from the assigned registrants' existing `teacherName` field. Empty names are omitted, and duplicate names are matched without case sensitivity after trimming spaces. The tab updates with unsaved assignment changes and uses the existing overview search to highlight matching teachers.
- No database schema, save behavior, or backend endpoint changed. Browser acceptance remains with the owner under the project's UI verification policy.

## 2026-09-26 — Draft sessions linked from Performer Sessions

- Corrected the planning workflow after the owner found that the Admin Page group modal still asked for a new time. Performer Sessions now creates and edits private draft slots for planning events; the Admin Page selects a matching unused slot for each group.
- Draft slot time changes update the linked group's cached time and revision transactionally. Publication requires every group to use a distinct slot with a final time and every slot to be assigned. Buyer-facing event sessions and assignments are still written only at publication; seat verification remains the final sale gate.
- Existing APCS2026 draft groups remain intact and must be linked after staff create slots. No live Firestore data was changed in this edit.
- Backend audit: 117/117 passed after adding a board/slot linkage regression. Targeted frontend ESLint: zero errors, two pre-existing API warnings. Frontend Jest passed 8/8 with `--no-watchman` after local Watchman sandbox access blocked the first attempt. Browser acceptance is owner-operated.

## Competition Session Planning (Provisional Groups → Publish → Ready)

**Date:** 2026-09-26
**Status:** Initial implementation was reviewed and repaired later on 26 September; see the chronological repair entry below. Browser acceptance and live Firestore rules verification remain.

- Initial `competitionSessionPlans/{eventId}` document + `groups/{groupId}` design held venue, date, optional time range, and assigned registrants. The later repair uses stable UUID group IDs.
- New backend endpoints under `/api/v1/apcs/competition-planning/`: get state, save/delete group (draft only), preview validation, atomic publish with revision check, mark ready. All write endpoints use `requireTicketingAdmin` middleware.
- The initial `CompetitionPlanning.js` page (menu key `26`) was subsequently retired in favor of the Admin Page assignment board; see the unified-board entry below.
- The initial Firestore rules and publication projection were faulty; the later repair uses the existing event session and assignment records and protects them with scoped rules.
- Readiness gate verifies pricing, capacity, and sale eligibility dates before marking ready.
- Seat generation is a separate manual step after publication (uses existing `uploadFullSeatLayout`).
- The initial fresh-APCS2026 assumption was incorrect: paid staging bookings are recorded in this shared Firestore project. The repair rejects adoption until activity is reconciled.
- Documentation updated: `docs/architecture.md` (new collections 2.8-2.10, API endpoints), `docs/COMPETITION_SESSION_PLANNING_PLAN_2026-09-26.md` (plan updated with user clarifications).

## Public Performance Tickets and International Manual Payment

**Date:** 2026-09-23
**Status:** Local implementation complete; owner browser acceptance, live Firestore/provider/email checks and deployment remain unverified.

- Public competition buyers choose an assigned winning performance; direct orchestra buyers retain the session dropdown. Each paid public competition ticket contributes one orchestra place with no extra performer allowance. Paid winner tickets contribute their quantity plus registered performers once per performance group. Admin assignment, quota labels, emails and headcount display include mixed public/winner groups.
- The review step offers PayNow/bank transfer via email. Manual bookings reserve capacity and any selected seats without a Paper.id invoice or automatic expiry. Protected staff actions confirm verified payment, resend instructions or cancel a verified unpaid booking; confirmation email is attempted after settlement.
- Preserved existing public competition checkout requests as competition-only legacy purchases. The user-owned `apcs_web/src/config/development.config.js` edit was left untouched. No commits, pushes, local browser, dev server or build were used.
- Offline evidence: `node --test --test-reporter=spec apcs_service/audit/*.audit.cjs` passed **105/105** after new public five-for-five, mixed ensemble, public-only sale eligibility, manual payment and cancellation regressions. Focused frontend ESLint reported zero errors and five existing warnings across the touched files. This does not prove live Firestore transaction contention/rules, SMTP inbox delivery, Paper.id callbacks, or browser appearance; use the [manual walkthrough](TICKETING_PUBLIC_PERFORMER_MANUAL_PAYMENT_WALKTHROUGH_2026-09-23.md).


## 🎼 Scoring Recap: Ensemble Names Joined with '&' & Fail Tier Included in Batch Export

**Date:** 2026-09-16
**Status:** ✅ Completed

### What Was Built

1. **Ensemble Performer Name Joining:** Updated `getPerformerName` in `csvVariableSafeUtil.js` and integrated across `ScoringRecap.js` to automatically list and join all ensemble performers with ` & ` (e.g., `Performer 1 & Performer 2 & Performer 3`).
2. **Fail Award Tier Included in Batch Comment Sheet Export:**
   - Updated `handleExportAllWinnersByAward` in `ScoringRecap.js` to include the `Fail` tier alongside `Sapphire`, `Diamond`, `Gold`, and `Silver` (`targetTiers = ['Sapphire', 'Diamond', 'Gold', 'Silver', 'Fail']`).
   - Generates a dedicated `Fail/DESIGN_TEAM_<CATEGORY>_FAIL_<DATE>_COMMENT_SHEET.csv` inside each competition category folder when finalized participants with a Fail result exist.
3. **Comprehensive Coverage Across Exports:**
   - **Export CSV**: Lists all ensemble members joined with ` & `.
   - **Export Comment Sheet CSV**: Lists all ensemble members joined with ` & ` in the `name` column for the creative team's Illustrator variable merge.
   - **Export Winner Comment Sheets by Award (Batch ZIP)**: All generated award tier CSVs across all competition categories format ensemble names with ` & ` and include `Fail` tier files.
   - **Dashboard Table & Modals**: Shows full ensemble member lists joined with ` & `.
4. **Unit Tests**: Added unit tests in `csvVariableSafeUtil.test.js` covering solo vs. ensemble, case-insensitive `PerformanceCategory`, single-performer ensemble, and name fallbacks (26/26 tests passing).

### Files Modified

#### Frontend (`apcs_website/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/utils/csvVariableSafeUtil.js` | MODIFIED | Exported centralized `getPerformerName` with ensemble detection and ` & ` joining. |
| `src/Pages/AdminDashboard/ScoringRecap.js` | MODIFIED | Imported `getPerformerName` from `csvVariableSafeUtil` and used as reliable fallback for all export formats. |
| `src/utils/csvVariableSafeUtil.test.js` | MODIFIED | Added 6 test cases for `getPerformerName`. |

---

## 🎨 Comment Sheet CSV Export & Illustrator CSV Error Resolution (ScoringRecap.js)

**Date:** 2026-09-12
**Status:** ✅ Completed

### What Was Built

1. **Root Cause Analysis of Illustrator "The incoming variable library is invalid" Error:**
   - **Cause 1: UTF-8 BOM (`\uFEFF`)**: The previous system prepended `\uFEFF` for Excel encoding. Adobe Illustrator's CSV parser treats `\uFEFF` as an illegal character in the first header name (`\uFEFFname` or `\uFEFFno`), causing variable validation to fail immediately.
   - **Cause 2: Underscores in Header Names**: Adobe Illustrator Variables do not permit underscores (`_`) or hyphens in variable names. Previous headers like `participants_details` and `performance_feedback_<slug>` were rejected.
   - **Cause 3: Multiline Comments (Newlines inside cells)**: Raw `\r\n` or `\n` line breaks in jury feedback broke Illustrator's line-by-line CSV parser, leading to mismatched column counts.
2. **Comment Sheet CSV Format on 2nd Button (`ScoringRecap.js`):**
   - Configured the 2nd export button as **"Export Comment Sheet CSV"** outputting the exact creative team format:
     `name,award,category,score,feedback1,feedback2,feedback3...`
   - **Omitted BOM (`\uFEFF`)** for the design team export to ensure Illustrator reads `name` cleanly.
   - **Sanitized Newlines**: Replaces `[\r\n]+` with a single space so every participant record is strictly 1 line.
   - **Formatted Values**:
     - `award`: Formatted in uppercase with suffix (e.g. `GOLD AWARD`, `SILVER AWARD`, `FAIL`).
     - `category`: Formatted in uppercase (e.g. `PRIMARY`, `FREE CHOICE`, `ENSEMBLE - ONE PIANO MULTIPLE HANDS`, `ENSEMBLE-TWO PIANOS MULTIPLE HANDS`).
     - `score`: Formatted with `.0` for whole numbers and up to 2 decimal places for fractions (e.g. `87.0`, `87.33`).
     - `feedback1`, `feedback2`, `feedback3`...: Dynamically numbered columns matching sorted juries for template reusability.
3. **Streamlined UI in Scoring Recap (`ScoringRecap.js`):**
   - Maintained clean 2-button interface:
     1. **Export CSV**: Standard audit recap with `no,participants_details,performance_feedback_<slug>...,final_score,award,agecategory`.
     2. **Export Comment Sheet CSV**: Variable-ready CSV for Adobe Illustrator / InDesign.
4. **Unit Tests & Quality Assurance:**
   - All 202 unit tests across all 5 test suites in `apcs_web` pass with zero failures.

---

## 📝 Admin Note Display & Quick Edit in Scoring Recap (ScoringRecap.js)

**Date:** 2026-09-11
**Status:** ✅ Completed

### What Was Built

1. **Admin Note Direct Table Display (`ScoringRecap.js`):**
   - Added `Admin Note` display directly under the `Teacher` row in the participant column of the Scoring Recap table.
   - Allows administrators to view notes (styled in an amber badge with `pre-wrap` text formatting) immediately without navigating away or opening any separate registrant card.
   - Shows a subtle "—" placeholder with an "Add Note" button when no note has been created yet.
2. **Inline Edit Modal & Firestore Persistence:**
   - Added an "Edit" / "Add Note" button opening an Ant Design Modal prefilled with the registrant's current admin note.
   - Modal displays the participant's name in the header for clear context and provides a multi-line `Input.TextArea`.
   - Saves directly to Firestore (`Registrants2025` collection) via `updateDoc({ adminNote })`.
   - Instantly updates local component state (`registrants`), triggering reactive re-renders in the table, search index, and export data without needing a page refresh.
3. **Filtering & Search Integration:**
   - Added an **Admin Note filter** dropdown (`All Admin Notes`, `Has Admin Note`, `No Admin Note`) alongside existing status and jury filters.
   - Integrated `adminNote` into the table search filter, enabling instant lookup by note text (e.g. searching "USD" or "complimentary").
   - Automatically resets the admin note filter when switching competition categories or events.
4. **CSV Export Inclusion:**
   - Added `admin_note` column to the CSV export headers and data rows, ensuring notes are fully preserved in exported score recap sheets.

---

## 🏷️ Age Category Filter Tabs in Scoring Recap (ScoringRecap.js)

**Date:** 2026-09-11
**Status:** ✅ Completed

### What Was Built

1. **Age Category Filter Tabs System (`ScoringRecap.js`):**
   - Added age category filter tabs modeled after `JuryDashboard.js`, allowing administrators to filter participants by age category (or Ensemble) within any selected competition category.
   - Dynamically derives all relevant age categories from registrants within the active competition category, with `Ensemble` placed at the end.
   - Tabs display live registrant counts per age category and display a red badge alert for unscored participants when count > 0.
   - Comprehensive dictionary mapping of age category keys across all instruments (`Piano`, `Strings`, `VocalChoir`, `Woodwinds`, `Percussions`, `Guitar`, `Brass`, `Electone`, `Harp`, `Guzheng`, and `Ensemble`).
2. **Table & CSV Export Alignment:**
   - Table displays formatted age category labels (`getAgeCategoryLabel`) instead of raw keys.
   - CSV export dynamically respects the active age category filter and automatically includes the category slug in the downloaded filename (e.g. `scoring_recap_piano_poco_4_5_years_old_2026-09-11.csv`).
   - Table empty state accurately informs the user when no registrants match the selected age category filter.
3. **State Resets & Hygiene:**
   - Automatically resets `activeCategory` to `'All'` when switching event or competition category, and handles edge cases where the selected age category no longer exists in a refreshed dataset.

---

## ⏱️ Event-Specific Video Penalties & Unified Award Synchronization

**Date:** 2026-09-10
**Status:** ✅ Completed

### What Was Built

1. Added an event-scoped `videoPenaltyConfig` with a revision, one shared deduction, and 129 rules mapped to the exact category, performance, division, and age values saved by registration.
2. Seeded `events/APCS2026` at revision 1 using the approved duration matrix and the existing 5-point deduction.
3. Preserved the universal grace boundary: a configured limit is penalized only at the next whole second (`Math.floor(videoDuration) > maximumMinutes * 60`).
4. Updated Scoring Recap, Registrant Dashboard displays/exports, and both award-sync paths to use the same event configuration and centralized calculator.
5. Clarified finalization semantics: `JuryScores2025.isFinalized` locks jury input, while derived penalties and awards can still be recalculated and synchronized.
6. Retired the Registrant Dashboard final-average override and stopped treating legacy `Registrants2025.isScoreFinalized` as a synchronization lock.
7. Added Video Penalty Settings under Scoring Management, configuration revision tracking, missing-rule warnings, and Needs Award Sync indicators.

### Verification

- Added table-driven tests for all canonical mappings, every supported minute boundary, missing configurations, finalized assessments, manual penalty stacking, and synchronization drift.
- Full frontend Jest suite passes with 177 tests.
- Added one shared award-synchronization/export service so dashboard exports and both Sync Awards entry points consume the same jury-score set and calculator.
- Kept admin score adjustments and manual penalties available after jury finalization while jury input remains locked.
- Registration code and its DOM/selectors were not changed.
- UI verification remains manual per project policy; no local browser or Playwright run was performed.

---

## 🧮 Centralized Scoring & Award Calculation Engine (Scoring Recap & Sync Awards Alignment)

**Date:** 2026-09-10
**Status:** ✅ Completed

### What Was Built

Centralized the scoring, penalty (manual + video duration auto-penalty), and award determination logic into a single dedicated module (`apcs_web/src/utils/scoringCalculator.js`) to guarantee 100% calculation parity between **Scoring Recap** and **Sync Awards**:

1. **Centralized Scoring Module (`scoringCalculator.js`):**
   - Single source of truth for extracting effective scores (`adminAdjustedScore` fallback to `score`), calculating unpenalized raw averages rounded to 2 decimal places, evaluating video duration penalties with sub-second grace period (`Math.floor(videoDuration) > thresholdSec`), calculating admin manual penalties, and resolving the final award tier (`calculateAward`: Sapphire, Diamond, Gold, Silver, and "Fail" for scores < 80).
   - `calculateRegistrantScoreAndAward(scores, registrant, globalSettings)` encapsulates the complete calculation for a participant, returning `rawAverage`, `autoPenaltyScore`, `manualPenaltyScore`, `totalPenaltyScore`, `finalAverageScore`, and `finalAward`.
2. **Scoring Recap, -5/-10 Manual Penalties & Standardized Jury Feedback CSV Export (`ScoringRecap.js`):**
   - Refactored `tableData` to compute participant scores, penalties, and awards directly through `calculateRegistrantScoreAndAward`.
   - Added support for applying either a **-5** or **-10** manual penalty (for reading sheet music during performance) with dedicated action buttons (`Penalize (-5)` and `Penalize (-10)`), along with instant one-click switching (`Change to -5` / `Change to -10`) and removal.
   - Re-architected `handleExportCSV` to produce the standardized CSV format:
     `no,participants_details,performance_feedback_<jury_slug>...,final_score,award,agecategory`
     dynamically resolving all distinct juries in the category, converting jury names to snake_case headers (e.g. `performance_feedback_sara_heng`, `performance_feedback_yvonne_tay`), quoting comments with double quote escaping and newline preservation, and appending UTF-8 BOM (`\uFEFF`) for flawless Microsoft Excel rendering.
3. **Database Sync Parity (`RegistrantDashboard.js` & `AdminContent.js`):**
   - Previously, the "Sync Awards" button (`handleSyncScores`) only calculated the raw score average and completely omitted both manual penalties (`penaltyScore`) and automatic video duration penalties, causing discrepancies where a penalized participant showed as one award tier (e.g. Gold) in Scoring Recap but was saved into Firestore as an unpenalized tier (e.g. Diamond).
   - Upgraded `handleSyncScores` to load system global settings and use `calculateRegistrantScoreAndAward` so the exact penalized score and award displayed in Scoring Recap are written to `Registrants2025` in Firestore.
   - Converted batch execution loop to `for...of` with proper `await batch.commit()`.
4. **Excel Export & Table Popover Alignment (`RegistrantDashboard.js`):**
   - Upgraded `handleExportJuryComments` (bulk Excel zip export) to use `calculateRegistrantScoreAndAward`, and added `'Manual Penalty applied'` column alongside `'Auto Penalty applied'`.
   - Updated `getScoreData` (hover popover breakdown and dynamic score badge) to delegate to `calculateRegistrantScoreAndAward`.
5. **Backwards Compatibility (`Utils.js`):**
   - Re-exported `calculateAward` from `./scoringCalculator` to maintain compatibility with all legacy imports.

### Files Modified

#### Frontend (`apcs_web/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/utils/scoringCalculator.js` | NEW | Centralized calculation engine for effective scores, raw average, auto/manual penalties, final penalized score, and award tiers. |
| `src/utils/Utils.js` | MODIFIED | Re-exports `calculateAward` from `scoringCalculator` for complete backwards compatibility. |
| `src/Pages/AdminDashboard/ScoringRecap.js` | MODIFIED | Uses `calculateRegistrantScoreAndAward` in `tableData` and added Award column to CSV export. |
| `src/Pages/AdminDashboard/RegistrantDashboard.js` | MODIFIED | Aligned `handleSyncScores` ("Sync Awards"), `getScoreData` (popover), and `handleExportJuryComments` (Excel) with centralized calculator. |
| `src/Pages/AdminDashboard/AdminContent.js` | MODIFIED | Aligned duplicate `handleSyncScores` with centralized calculator and global penalty settings. |

---

## 🔐 Session Management & Login Expiration Fix (Admin Dashboard)

**Date:** 2026-09-10
**Status:** ✅ Completed

### What Was Built

Fixed the session expiration race condition and overhauled session management across `DataContext.js` and `AdminDashboard.js`:
1. **Root Cause Resolution (Login Race Condition):** Resolved an issue where logging in immediately flashed *"Session expired. Please log in again."* requiring a second login. This happened because `signInWithEmailAndPassword` / `signInWithPopup` triggered `onAuthStateChanged` before `sessionStart` could be updated, causing the listener to evaluate the user against a stale timestamp from a previous session.
2. **Atomic Session Initialization:** Initialized fresh session timestamps in `localStorage` (`apcs_session_last_active`, `apcs_session_user_id`, and `sessionStart`) prior to authentication, and added an `isLoggingInRef` guard to prevent false expirations during active login attempts.
3. **Sliding Inactivity & Activity Tracking:** Implemented a throttled user activity listener (`mousedown`, `keydown`, `scroll`, `touchstart` updated every 30s) so that active administrators are never abruptly logged out while working.
4. **Active Session Timer & Auto-Logout:** Replaced the commented-out timer with an active interval loop in `DataContext.js` that checks inactivity every 2 seconds and safely signs out if inactivity exceeds 60 minutes (`SESSION_DURATION_MS`).
5. **Admin Dashboard Header & Warning Modal:**
   - **Header Session Indicator:** Added a persistent session timer badge in the `AdminDashboard` header displaying remaining time (`Session: 59m 40s`), with click-to-extend tooltip and logged-in user profile pill.
   - **Expiration Warning Modal:** When remaining time drops to ≤ 3 minutes (`SESSION_WARNING_MS`), a modal prompts the administrator with an active countdown and "Stay Logged In" button to continue their session without interruption.

### Files Modified

#### Frontend (`apcs_web/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/context/DataContext.js` | MODIFIED | Atomic login session init, sliding activity tracker, active countdown timer loop, exposed `sessionRemainingMs` and `extendSession`. |
| `src/Pages/AdminDashboard/AdminDashboard.js` | MODIFIED | Enhanced Header with section title, session countdown tag, quick refresh button, user profile info, and auto-logout warning modal. |

---

## ⏱️ Video Duration Penalty Sub-Second Grace Period

**Date:** 2026-09-10
**Status:** ✅ Completed

### What Was Built

Updated the automatic video duration penalty evaluation in the Admin Dashboard (`ScoringRecap.js` and `RegistrantDashboard.js`):
1. **Sub-Second Grace Period:** HTML5 video metadata extracts video duration as a high-precision float (e.g., `600.23` seconds for a 10-minute video due to container/audio padding). The system now evaluates integer seconds via `Math.floor(videoDuration) > thresholdSec`. Any video within 10 minutes plus sub-second padding (e.g. 10:00.000 to 10:00.999 / up to 600.999s) is **not** penalized.
2. **Strict Threshold Trigger:** Penalties only apply if the video reaches 10:01 (601s) or longer.
3. **Descriptive Reason Formatting:** Formatted the penalty reason string to display exact minutes and seconds (`Video duration (10m 15s) exceeded 10 mins limit`) rather than misleading rounded minutes (`10 mins exceeded 10 mins limit`).
4. **Consistency:** Synchronized this calculation across `ScoringRecap.js` (scoring table/csv/recap), `RegistrantDashboard.js` (Excel export & jury score popover calculation).

### Files Modified

#### Frontend (`apcs_web/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/Pages/AdminDashboard/ScoringRecap.js` | MODIFIED | Implemented `Math.floor(videoDuration) > thresholdSec` check and improved penalty reason format. |
| `src/Pages/AdminDashboard/RegistrantDashboard.js` | MODIFIED | Aligned Excel export and dynamic score calculations with the sub-second grace rule. |

---

## 👨‍🏫 Teacher Name in Scoring Recap (Admin Dashboard)

**Date:** 2026-09-10
**Status:** ✅ Completed

### What Was Built

Added the teacher name display for each registrant in the Admin Dashboard **Scoring Recap** (`ScoringRecap.js`):
1. **Participant Column Display:** Added teacher name below the "Watch Video" button in the Participant column (or below the category tag if no video is present), formatted with clean secondary text and standard fallback (`—`).
2. **Search Support:** Extended the participant search bar to also match against teacher names, enabling administrators to easily locate all students registered under a specific teacher.
3. **CSV Export:** Added `Teacher Name` column to the exported scoring recap CSV.
4. **Data Normalization:** Added `getTeacherName` helper to reliably resolve teacher names across `teacherName`, `teacher`, or `userType === 'Teacher'` profiles.

### Files Modified

#### Frontend (`apcs_web/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/Pages/AdminDashboard/ScoringRecap.js` | MODIFIED | Added `getTeacherName` helper, displayed teacher name in Participant table column below video button, enabled teacher search, and included in CSV export. |

---


## Orchestra Free Seating and Post-Payment Assignment

**Date:** 2026-09-20 (business decisions agreed 19 September)
**Status:** Implemented locally; manual UI and deployed integration verification pending.

- Simplified PublicTicketBookingPage to four steps. Removed winner orchestra-session selection, free-orchestra-seat selection, complimentary quota banners, all new Masterclass sales/add-ons and Presto Masterclass benefits. Kept winners' assigned competition venue/session and competition seat options.
- Added version-2 bookings with server-derived performer count, paid orchestra attendance contribution, seating mode and venue-name snapshot. An ensemble of four with paid purchases of three and two produces nine attendees across the event; failed/pending orders do not consume performer places.
- Added whitelisted Orchestra Assignments APIs/UI with paid groups, transactionally protected session assignment/reassignment, additional attendance awaiting assignment, and per-booking assignment-email delivery/retry. A short lease prevents simultaneous notification attempts; SMTP crash/retry duplicates remain possible.
- Replaced Orchestra Settings seat generation/reserved-row controls with protected headcount settings. Public orchestra sales use free seating with Presto/Allegro tier and total venue capacity limits. Session overview separates paid public attendance, pending public holds, assigned winners and historical allocations.
- Removed Masterclass menu entries; retired pricing options are hidden and cannot be newly added. Public Customers blocks numbered seat assignment for free-seating orders; Seat Occupancy labels historical orchestra seat records.
- Payment confirmation uses the saved booking venue or booking's event, including after active-event switches. It shows free seating or competition seat details and pending orchestra assignment; subsequent assignment emails include orchestra venue/date/time and group counts.
- Preserved existing bookings, Masterclass benefits and provider-confirmed cancellation/seat ownership semantics. Paid legacy complimentary allocations are flagged before any new group assignment; no live migration was performed.
- Updated the glossary, business perspective, architecture, both ticketing guides, the [implementation plan](TICKETING_FREE_SEATING_PLAN_2026-09-19.md) and [manual walkthrough](TICKETING_FREE_SEATING_WALKTHROUGH_2026-09-19.md). Added the event/registrant booking index definition.
- Verification: **92 offline checks passed, 0 failed**; all nine changed/new backend modules passed `node --check`; targeted frontend ESLint reported **0 errors and 8 existing warnings**. Self-review covered standards, requested behavior, removed-reference sweeps, declarations/imports and conditional rendering. Original mixed file line endings and unrelated root changes were preserved.
- No browser, start/build, commit/push, deployment, live Firestore write, Paper.id call or email send occurred. No app terminal was attached, so no running dev-server compilation result was available. The offline Firebase CLI cache lacked firebase-tools; live database edition/index state remains unverified. Deploy backend/frontend/indexes together before manual acceptance.

---

## 🎵 Song Name Display in Scoring Recap Registrant List

**Date:** 2026-09-18
**Status:** ✅ Completed

### What Was Built

1. **Song / Repertoire Name Utility (`getSongName`)**:
   - Added `getSongName` in `csvVariableSafeUtil.js` (with comprehensive unit test coverage in `csvVariableSafeUtil.test.js`) to extract and trim song titles across possible schema properties (`repertoireTitle`, `repertoire`, `songTitle`, `songName`, `song`, `pieceTitle`, `piece`).
2. **Scoring Recap Table UI**:
   - In `ScoringRecap.js`, mapped `songName` for each registrant record.
   - Rendered the song title cleanly under the `Participant` column in the main registrants table between the video action button and teacher name, adopting Ant Design typography consistent with existing fields.
3. **Search & Filter Enhancement**:
   - Added `row.songName` matching to the table search filter logic in `ScoringRecap.js`.
   - Updated the search input placeholder to `"Search by participant, teacher, song, or admin note..."`.

### Files Modified

#### Frontend (`apcs_web/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/Pages/AdminDashboard/ScoringRecap.js` | MODIFIED | Displayed song name on participant list, updated table data mapping and search filtering |
| `src/utils/csvVariableSafeUtil.js` | MODIFIED | Added `getSongName` helper with fallbacks for repertoire / song fields |
| `src/utils/csvVariableSafeUtil.test.js` | MODIFIED | Added unit test coverage for `getSongName` |

---

## 🔓 Protected Locked-Booking Release from Seat Occupancy

**Date:** 2026-09-18
**Status:** ✅ Implemented locally

### What Was Built

- Locked seats with a `lockedByBookingId` are actionable from the Seat Occupancy layout and open the linked public booking.
- The admin chooses a verified reason and may save an audit note. The no-response reason is blocked until one hour after booking creation.
- The reason allowlist contains only customer declined and no response after one hour.
- Known Paper.id invoices are cancelled through the backend before any inventory is released. A failed cancellation leaves the booking and seats locked.
- Failed bookings without an invoice ID require an explicit confirmation that Paper.id has no paid or active invoice. Pending no-invoice checkouts are blocked because invoice creation may still be in flight.
- Release is booking-wide and transactional: expected payment status and invoice identity are rechecked, then every expected seat lock, canonical ownership record, reserved ticket capacity, winner claim, and complimentary quota is validated before any local write. A late invoice or any inventory mismatch aborts the complete local release; paid bookings are rejected.
- A confirmed Paper.id cancellation is saved before local cleanup, so an admin can repair inconsistent inventory and retry without sending a second provider cancellation.
- The booking keeps its terminal `failed` or `expired` status and receives `adminRelease` audit metadata. Public Customers displays that release information from the same booking document.
- The endpoint verifies a Firebase ID token and current whitelist membership before allowing reconciliation.
- New release UI copy is localized in English and Indonesian, and the reconciliation surfaces use the APCS black/gold admin styling.

### Verification

- Backend ticketing audit: 72 tests passed, including known-invoice cancellation, unknown-invoice confirmation, pending and late-invoice race protection, strict atomic inventory validation and retry, exact reason enforcement, localized API error codes, one-hour enforcement, cancellation failure, paid-booking protection, and whitelist authentication.
- Targeted frontend ESLint completed with no errors. Existing warnings remain in unrelated/pre-existing code paths.
- UI behavior requires owner verification in the browser per project policy; no browser automation was used.

---

## 🎟️ Public Buyer Ticket Tier & Add-on Restriction in Public Ticket Booking

**Date:** 2026-09-16
**Status:** ✅ Completed

### What Was Built

Enforced strict public buyer tier and add-on restrictions on the public ticket booking page (`PublicTicketBookingPage.js`):
1. **Tier Restriction (`isTierAllowedForBuyer`):**
   - For `buyerType === 'public'`, buyers can **only select Presto and Allegro** ticket tiers.
   - Non-eligible tiers (such as Lento) are filtered out from the selection UI and cannot be purchased by public buyers.
   - Automatic cleanup effects purge any non-allowed tier quantities if switched to public mode.
2. **Add-on Restriction:**
   - Public buyers **cannot select any add-ons**.
   - The entire `Add-ons (Optional)` section is hidden for public buyers.
   - Any add-on items in `selectedAddOns` are strictly cleared whenever `buyerType === 'public'`.
   - The checkout payload guarantees `addOnIds: []` for public checkout.
   - Add-on rows are hidden in both the sidebar Order Summary and Step 3 Review & Pay for public buyers.
3. **Presto Masterclass Benefit Retained:**
   - Public buyers purchasing Presto tickets still receive their automatic complimentary Masterclass pass notice banner (`🎁 You receive N complimentary Masterclass passes automatically with your Presto tickets!`).
4. **Venue Pricing Validation (`hasMissingPricing`):**
   - Updated missing-pricing check to only evaluate applicable tiers for the current buyer type (Presto and Allegro for public buyers), preventing unconfigured pricing for Lento from blocking public checkouts.

### Files Modified

#### Frontend (`apcs_web/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/Pages/TicketBooking/PublicTicketBookingPage.js` | MODIFIED | Added `isTierAllowedForBuyer` helper, restricted ticket tiers to Presto/Allegro for public, hidden add-ons section for public buyers, and enforced empty add-on payloads. |

---

## 👥 Ensemble Kid Listing & Search in Admin Page (SessionAssignmentManager)

**Date:** 2026-09-16
**Status:** ✅ Completed

### What Was Built

Enhanced the Admin Page (`AdminContent.js` rendering `SessionAssignmentManager.js`) to comprehensively list each kid in every ensemble and enable search across individual performer/kid names in both the unassigned pool and assigned session columns:
1. **Ensemble Detection & Performer Extraction:**
   - Added `isEnsembleRegistrant(reg)`, `getPerformerNames(reg)`, `getDisplayName(reg)`, and `doesRegistrantMatchSearch(reg, term)` helpers.
   - Detects ensembles from `PerformanceCategory`, `competitionCategory`, `performers` array, `performerNames`, or `totalPerformer > 1`.
   - Extracts all individual kid names from `reg.performers` (`fullName` or `firstName` + `lastName`).
   - Formats compound display titles for ensembles (e.g. `Alice & Bob`, `Alice, Bob & Charlie`).
2. **Draggable Card Display (`DraggableCard`):**
   - Displays an `Ensemble (N)` purple badge next to the title.
   - Lists all individual kids with dedicated member tags (`👥 Kids: [Kid 1] [Kid 2]`).
   - Dynamically highlights any kid tag that matches the active search term with a gold chip.
3. **Session Columns & Search Highlighting (`SessionDropZone`):**
   - Updated session cards to accept `searchTerm` and evaluate matches across all assigned registrants and ensemble kids.
   - Displays a prominent `🔍 N matches` gold badge in the session header when a searched kid or teacher is assigned to that session.
   - Accents matching session containers (`.search-match-session`) and matching cards (`.search-match`).
4. **Unassigned Pool Filtering:**
   - Updated `unassignedRegistrants` filter to match against all kid names in ensembles, display names, teacher names, repertoire, and category.
   - Updated search input placeholder to `"Search kid, ensemble, or teacher..."`.
5. **Overview Modal:**
   - Added an embedded quick search input (`overviewSearchTerm`) to search kids across all venue sessions simultaneously.
   - Renders `Ensemble (N)` badges and all member kid tags on each registrant card in the overview columns.
   - Highlights matching cards and matching kid chips when searching in the overview.
6. **Save & Excel Export:**
   - Enriched assignment persistence (`apis.session.saveAssignments`) to include `displayName`, `isEnsemble`, `performerNames`, and `performanceCategory`.
   - Enriched Excel export (`handleExport`) with a dedicated `Type` (Ensemble vs Solo) and `Performer Names` column listing all ensemble kids.

### Files Modified

#### Frontend (`apcs_web/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/components/molecules/AdminContentComponent/SessionAssignmentManager.js` | MODIFIED | Added ensemble kid detection, member tags, search matching for individual kids, session match badges, and overview search. |
| `src/components/molecules/AdminContentComponent/SessionAssignmentManager.css` | MODIFIED | Added styles for `.sam-ensemble-badge`, `.sam-ensemble-members`, `.sam-ensemble-kid-tag`, `.highlighted`, `.search-match`, and `.sam-search-match-tag`. |

---


## 👥 Ensemble Registrant Names Display in Public Ticket Booking

**Date:** 2026-09-16
**Status:** ✅ Completed

### What Was Built

Enhanced the public ticket booking page (`PublicTicketBookingPage.js`) and eligible winners backend service (`PublicTicketRepository.js`) to display and list all registrant performer names when a winning participant is an ensemble:
1. **Backend Enrichment (`PublicTicketRepository.getEligibleWinners`):**
   - Detects whether a winner registrant is an ensemble by checking `data.PerformanceCategory`, `data.competitionCategory`, or if `data.performers` / `totalPerformer > 1`.
   - Extracts and sanitizes the full list of performer names (`performerNames`) from `data.performers` objects (`fullName` / `firstName` + `lastName`).
   - Returns `isEnsemble: boolean`, `performanceCategory: string`, and `performerNames: string[]` on each winner object.
2. **Frontend Winner Selection (`PublicTicketBookingPage.js`):**
   - **Search Filtering:** Updated `filteredWinners` search logic to check performer names so users can find an ensemble by searching for any member's name, not just the primary contact/first performer.
   - **Step 0 Winner Cards:** Added an `Ensemble (N)` badge to the card header and a dedicated member tag list showing all registered ensemble member names.
   - **Step 2 Details Step:** When an ensemble is selected, the registrant name defaults to all member names (`Member 1, Member 2, ...`), labels the field as `Paying for Registrant (Ensemble)`, and displays a pill tag list of all registered performers.
   - **Step 3 Review & Pay Step:** Displays the ensemble badge and lists all ensemble member names under `Paying For (Registrant)`.
3. **Styling (`PublicTicketBookingPage.css`):**
   - Added styles for `.ptb-ensemble-badge`, `.ptb-ensemble-members`, `.ptb-ensemble-label`, `.ptb-ensemble-names`, `.ptb-ensemble-member-tag`, and `.ptb-ensemble-details-box`.
4. **Automated Testing (`apcs_service/audit/public-ticket.audit.cjs`):**
   - Added automated tests verifying that `getEligibleWinners` properly identifies ensemble winners and returns all performer names.

### Files Modified

#### Frontend (`apcs_web/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/Pages/TicketBooking/PublicTicketBookingPage.js` | MODIFIED | Added ensemble helpers, member search filter, ensemble tags, and member listings in Steps 0, 2, and 3. |
| `src/Pages/TicketBooking/PublicTicketBookingPage.css` | MODIFIED | Added responsive styles for ensemble tags, labels, and member badges. |

#### Backend (`apcs_service/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/repositories/PublicTicketRepository.js` | MODIFIED | Enriched `getEligibleWinners` with `isEnsemble`, `performanceCategory`, and `performerNames`. |
| `audit/public-ticket.audit.cjs` | MODIFIED | Added test asserting that ensemble winner lookups return all performer names and ensemble flag. |

---

## 🪑 Developer Test Seat Occupancy Reset Utility

**Date:** 2026-09-12
**Status:** ✅ Completed

### What Was Built

Created a safe, automated backend CLI utility (`apcs_service/reset_test_occupancy.js`) to allow developers to clean up test seat occupancy, locks, bookings, and complimentary quota without exposing dangerous reset buttons in the admin UI:
1. **Safety-first execution:** By default, runs in dry-run mode (`--dry-run` inspection) showing all booked seats, public bookings, and orchestra complimentary counters that would be affected. Requires `--confirm` to commit changes.
2. **Granular filtering:** Supports filtering by session (`--session=<sessionId>`), venue (`--venue=<venueId>`), event (`--event=<eventId>`), and optionally retaining booking records (`--keep-bookings`).
3. **Comprehensive cleanup:**
   - Resets all booked/locked/reserved seats back to `status: 'available'` and removes assignment/lock metadata.
   - Deletes test `publicBookings` to prevent ghost paid bookings from pointing to freed seats.
   - Resets `complimentaryClaimed: 0` on `events/{eventId}.orchestraSessions`.
   - Purges related `ticketSeatOwnership`, `ticketCapacity`, and `winnerOrchestraClaims` tracking collections.

### Files Modified

#### Backend (`apcs_service/`)

| File | Action | Purpose |
|------|--------|---------|
| `reset_test_occupancy.js` | ADDED | CLI developer utility for safe test seat occupancy and booking data reset. |
| `package.json` | MODIFIED | Added `"reset-test-occupancy"` npm script. |

#### Documentation (`docs/`)

| File | Action | Purpose |
|------|--------|---------|
| `docs/SEAT_BOOKING_FLOW.md` | MODIFIED | Documented testing mode occupancy reset behavior and utility usage. |
| `docs/TICKETING_SYSTEM_GUIDE.md` | MODIFIED | Added developer instructions for resetting test occupancy. |

---

## 👩‍⚖️ Jury Management Page

**Date:** 2026-09-04
**Status:** ✅ Completed

### What Was Built

Added a standalone **Jury Management** page within the Admin Dashboard to centralize jury account operations. 
1. **New UI Page:** Created `JuryManagement.js` with a comprehensive data table displaying Name, Email, Category, and the newly added `eventId`.
2. **Full CRUD Support:** Admins can now Create, Edit (Name, Category, Event ID), and Delete jury members directly from this page.
3. **Safety Constraints:** Backend validation in `JuryRepository` actively prevents the deletion of a jury member if they have already submitted scores in `JuryScores2025`, avoiding orphaned data.
4. **Cleanup:** Migrated the legacy "Create New Jury" modal out of `AdminContent.js`, streamlining the dashboard and centralizing jury configurations.

### Files Modified

#### Backend (`apcs_service/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/repositories/JuryRepository.js` | MODIFIED | Added `eventId` support on creation, and introduced `updateJury` and `deleteJury` methods with score-dependency validation. |
| `src/services/JuryService.js` | MODIFIED | Exposed CRUD operations for controllers. |
| `src/controllers/JuryController.js` | MODIFIED | Added HTTP handler wrappers for updates and deletions. |
| `src/routes/PaymentRoute.js` | MODIFIED | Registered `PUT /updateJury/:uid` and `DELETE /deleteJury/:uid` endpoints. |

#### Frontend (`apcs_web/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/Pages/AdminDashboard/JuryManagement.js` | ADDED | The new centralized dashboard page for managing jury accounts. |
| `src/Pages/AdminDashboard/AdminContent.js` | MODIFIED | Removed legacy "Create New Jury" button and modal logic. |
| `src/Pages/AdminDashboard/AdminDashboard.js` | MODIFIED | Registered the new `JuryManagement` component into the "Scoring Management" sidebar menu. |
| `src/apis/index.js` | MODIFIED | Added frontend Axios bindings for `updateJury` and `deleteJury`. |

---

## 📊 Jury Assessment Progress Tracker

**Date:** 2026-09-04
**Status:** ✅ Completed

### What Was Built

Added a "Jury Completion Progress" visual tracker to the Admin `ScoringRecap` dashboard. 
Admins can now instantly see the percentage of assessments each jury has completed within a given category. The system dynamically excludes registrants that are unpaid, and correctly ignores students belonging to the jury themselves from the target calculation.

### Files Modified

#### Frontend (`apcs_web/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/Pages/AdminDashboard/ScoringRecap.js` | MODIFIED | Added state to fetch Juries by category, created a `juryProgress` dynamic calculation that filters target vs. scored registrants, and rendered a grid of progress cards. |

---

## 📅 Event ID Filter in Public Ticket Bookings (Admin Dashboard)

**Date:** 2026-08-31
**Status:** ✅ Completed

### What Was Built

Added an "Event ID" dropdown filter to the `PublicCustomersList` admin page. Previously, the page only fetched bookings and seats associated with the global `currentEventId`. Now, administrators can toggle between different past/future events (e.g., `APCS2026`, `APCS2025`) using a dropdown. All Firestore queries for public bookings and seat availability map dynamically update based on the selected event ID.

Additionally, added a "Mark Paid" manual override button in the Actions column for pending bookings. This provides a fallback if the Paper.id webhook fails, allowing admins to manually confirm the booking, finalize seat assignments from `locked` to `booked`, and subsequently trigger the confirmation email.

### Files Modified

#### Frontend (`apcs_web/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/Pages/AdminDashboard/PublicCustomersList.js` | MODIFIED | Added an `eventsList` state to fetch and display all available events. Hooked the `selectedEventId` to data-fetching logic for public tickets and seat layouts. |

---
## 📧 Jury Deadline Reminder Email System

**Date:** 2026-08-30
**Status:** ✅ Completed

### What Was Built

Added a server-side background job (`setInterval`) that checks for jury deadlines and sends automated reminder emails. 
The job runs every 30 minutes, checks if a category deadline is within 24 hours, and emails any jury members in that category who still have pending assessments. 
Idempotency is achieved by writing a `juryDeadlineReminderSent` flag to the `systemSettings/global` Firestore document.

### Files Modified

#### Backend (`apcs_service/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/jobs/JuryDeadlineReminder.js` | ADDED | The main background job logic to check deadlines, calculate pending assessments, and trigger emails. |
| `index.js` | MODIFIED | Initialized `startJuryDeadlineReminder` on server startup. |
| `src/services/EmailService.js` | MODIFIED | Added `sendJuryDeadlineReminderEmail` function to interface with Nodemailer. |
| `src/services/EmailTemplateService.js` | MODIFIED | Added the `JURY_DEADLINE_REMINDER` HTML template string. |

#### Documentation (`docs/`)

| File | Action | Purpose |
|------|--------|---------|
| `architecture.md` | MODIFIED | Documented the new `juryDeadlineReminderSent` flag and background job behavior. |

---

## ⚡ Video CDN Optimization (Jury Dashboard)

**Date:** 2026-08-28
**Status:** ✅ Completed

### What Was Built

Optimized the video playback experience in the Jury Dashboard by implementing an AWS CloudFront CDN distribution. Replaced the manual backend API call for S3 Presigned URLs with direct CloudFront streaming. This eliminates the backend round-trip latency (saving ~500ms before load) and streams the video chunks from local edge servers, drastically reducing buffering times for high-resolution student uploads.

### Files Modified

#### Frontend (`apcs_web/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/Pages/JuryDashboard/JuryDashboard.js` | MODIFIED | Refactored `openVideo` to parse the `s3Link` and construct a CloudFront URL directly, bypassing the `apis.aws.getPublicVideoLinkAws` endpoint. |

---
## 📊 Registrant Stats Modal in Registrant Dashboard

**Date:** 2026-08-17
**Status:** ✅ Completed

### What Was Built

Added a "View Registrant Stats" button in the Registrant Dashboard that opens a new modal. This modal displays the total number of **Solo** and **Ensemble** registrations grouped by **Competition Category** (e.g., Piano, Ensemble). It includes an `Event ID` filter and the ability to export the calculated statistics to an Excel (`.xlsx`) file.

### Files Modified

#### Frontend (`apcs_web/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/Pages/AdminDashboard/RegistrantDashboard.js` | MODIFIED | Added state, dynamic `useMemo` calculations, table columns, export logic, and the UI modal for the Registrant Stats. |

---

## 📄 Preview Files Modal in Registrant Dashboard

**Date:** 2026-08-16
**Status:** ✅ Completed

### What Was Built

Added a "Preview Files" button in the Registrant Dashboard action column next to "Download PDF". Instead of downloading, this button triggers a modal that embeds and previews the registrant's **Repertoire** and **Birth Certificate** files directly in the browser. Since the assets are private in S3, the modal dynamically fetches signed URLs via the backend `getPublicVideoLinkAws` endpoint.

### Files Modified

#### Frontend (`apcs_web/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/Pages/AdminDashboard/RegistrantDashboard.js` | MODIFIED | Added state, loading logic, and JSX for the "Preview Files" modal. Fetches signed S3 URLs. |
| `src/constant/RegistrantsColumn.js` | MODIFIED | Appended the "Preview Files" button in the action column. |

---

## 🎟️ Ticketing System Audit & Bug Fixes (Part 2)

**Date:** 2026-08-15
**Status:** ✅ Completed

### What Was Built

Completed an end-to-end audit of the ticketing system and implemented 5 critical bug fixes, along with administrative UI enhancements:

1. **Registrant Dashboard Enhancements**: Added a new filter for "Payment Status" (PAID vs PENDING) to easily identify incomplete registrations. Replaced the "User Type" column with the registrant's "Phone Number" for quicker communication access.
2. **Ticketing Resend Email**: Added a "Resend Email" button to the `PublicCustomersList` admin page to manually resend the booking confirmation email (with seat details and QR code) if the customer lost it or didn't receive it.
3. **SeatOccupancy Orchestra Bug**: Fixed a bug where generated orchestra seats were showing as "Not Generated" due to a `venueId` key mismatch when evaluating the UI state.
4. **Timezone Eligibility Fix**: Fixed a 7-hour timezone discrepancy where the public booking page evaluated the eligibility schedule in UTC (`toISOString()`) instead of the required `Asia/Jakarta` timezone.
5. **Registrant ID Traceability**: Ensured the `registrantId` is saved directly into the `publicBookings` document during checkout for easier auditing and database tracing.
6. **Rollback ReferenceError & Quota Fix**: Fixed a fatal scoping error in `PublicTicketRepository` where an invoice generation failure would throw a `ReferenceError` on rollback, permanently locking seats. Upgraded the rollback logic to also correctly refund any complimentary orchestra quota that was claimed during the failed transaction.

### Files Modified

#### Backend (`apcs_service/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/controllers/PaperController.js` | MODIFIED | Added `emailSent` tracking field when sending confirmation emails. |
| `src/controllers/PublicTicketController.js` | MODIFIED | Added new endpoint logic to resend booking confirmation emails. |
| `src/routes/PaymentRoute.js` | MODIFIED | Registered the new `POST /public-ticket/resendEmail` endpoint. |
| `src/repositories/PublicTicketRepository.js` | MODIFIED | Appended `registrantId` to the booking document. Fixed the variable scope on the `catch` block and implemented complimentary quota refund logic for failed API requests. |

#### Frontend (`apcs_web/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/Pages/AdminDashboard/RegistrantDashboard.js` | MODIFIED | Added Payment Status filter logic and swapped the User Type column for Phone Number. |
| `src/Pages/AdminDashboard/PublicCustomersList.js` | MODIFIED | Added the Resend Email action button and integrated it with the new backend endpoint. |
| `src/Pages/AdminDashboard/SeatOccupancy.js` | MODIFIED | Patched the `isGenerated` lookup key to correctly include `venueId`. |
| `src/Pages/TicketBooking/PublicTicketBookingPage.js` | MODIFIED | Switched `new Date().toISOString()` to `toLocaleDateString('en-CA', { timeZone: 'Asia/Jakarta' })`. |

#### Documentation

| File | Action | Purpose |
|------|--------|---------|
| `docs/SEAT_BOOKING_FLOW.md` | MODIFIED | Documented the `registrantId` tracking. |
| `docs/TICKETING_SYSTEM_GUIDE.md` | MODIFIED | Documented the Resend Email feature and Quota Rollback. |
| `docs/progress.md` | MODIFIED | Added this entry. |

## ⏱️ Automatic Video Duration Penalty

**Date:** 2026-07-27
**Status:** ✅ Completed

### What Was Built

1. **Configurable Video Penalty:** Admins can now configure the `videoPenaltyThresholdMinutes` and `videoPenaltyScore` in the System Settings page.
2. **Automatic Penalty Calculation:** The `ScoringRecap` admin page dynamically calculates and displays a video duration penalty (e.g., `-5`) based on the registrant's `videoDuration` and the global settings.
3. **Manual vs Automatic Handling:** Both the manual "read book" penalty and the automatic video penalty are now tracked and displayed separately on the `ScoringRecap` page. The total effective score is recalculated dynamically.
4. **Export Recalculation:** The Jury Comments export logic in `RegistrantDashboard` now dynamically calculates the final penalized average directly from the original scores and the automatic video penalty, explicitly excluding manual penalties during the export.
5. **Accurate Final Awards:** The export ensures the `Final Award` column accurately reflects the penalized average.

### Files Modified

#### Backend (`apcs_service/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/repositories/SystemSettingsRepository.js` | MODIFIED | Whitelisted the new `videoPenaltyThresholdMinutes` and `videoPenaltyScore` configuration settings in the `global` system settings document. |

#### Frontend (`apcs_web/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/Pages/AdminDashboard/SystemSettings.js` | MODIFIED | Added a new "Scoring Configuration" card with inputs for threshold minutes and penalty score. |
| `src/Pages/AdminDashboard/ScoringRecap.js` | MODIFIED | Added logic to fetch settings, compute auto penalty, display both auto and manual penalties, and export them correctly. |
| `src/Pages/AdminDashboard/RegistrantDashboard.js` | MODIFIED | Updated `handleExportJuryComments` to apply the auto penalty, recalculate averages dynamically without manual penalties, and export precise values. |

---

## 🏆 Scoring Recap: Batch Export Winner Comment Sheets by Award (ZIP)

**Date:** 2026-09-14
**Status:** ✅ Completed

### What Was Built

1. **Batch Winner Export Across Categories:** Added an "Export Winner Comment Sheets by Award" button in `ScoringRecap.js` (placed in the top header next to the Event and Category selectors) that batch-processes all competition categories for the selected event.
2. **Award Tier Subfolder Organization:** Splits finalized winners (`isFinalized === true`) into distinct CSV files for each award tier (`Sapphire`, `Diamond`, `Gold`, `Silver`) while strictly excluding unfinalized, unscored, N/A, and Fail (`<80`) entries.
3. **Structured ZIP Extraction:** Packages all generated CSVs into a single ZIP archive (`WINNER_COMMENT_SHEETS_<EVENT>_<DATE>.zip`) structured with category folders and award tier subfolders:
   ```
   <Competition_Category>/
   ├── Sapphire/
   │   └── DESIGN_TEAM_<CATEGORY>_SAPPHIRE_<DATE>_COMMENT_SHEET.csv
   ├── Diamond/
   │   └── DESIGN_TEAM_<CATEGORY>_DIAMOND_<DATE>_COMMENT_SHEET.csv
   ├── Gold/
   │   └── DESIGN_TEAM_<CATEGORY>_GOLD_<DATE>_COMMENT_SHEET.csv
   └── Silver/
       └── DESIGN_TEAM_<CATEGORY>_SILVER_<DATE>_COMMENT_SHEET.csv
   ```
4. **Adobe Illustrator Variable-Safe Format:** Preserved exact compatibility with Adobe Illustrator variable data merges (`header_<jury>`, line breaks sanitized to spaces, RFC 4180 escaping, no UTF-8 BOM).

### Files Modified

#### Frontend (`apcs_website/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/Pages/AdminDashboard/ScoringRecap.js` | MODIFIED | Added `handleExportAllWinnersByAward` batch exporter, generalized `getExportJuries`, added `batchExporting` loading state, and integrated the new header action button. |

---

## 🌍 International Registration Flow Update

**Date:** 2026-07-25
**Status:** ✅ Completed

### What Was Built

1. **Automated International Routing:** Updated the public registration flow (`Register.js`) to detect if a registrant is from outside of Indonesia based on their `countryCode`. 
2. **Payment Info Bypass:** If an international registrant is detected, the frontend will automatically bypass generating a Paper.id invoice link (since Paper.id doesn't support non-Indonesian credit cards yet).
3. **Automated Options Email:** Instead of redirecting to the payment wait page with a Paper link, it hits the `sendEmailPaymentInfoOptions` endpoint, dynamically inserting their registration details, and sends them the Both Options (Bank Transfer / PayNow) email automatically.
4. **Admin Testing Tool:** Added a "Test International Registration Email" button in the admin `RegistrantDashboard.js` email demo section to simulate and verify the exact email payload that gets triggered during public registration.
5. **Success Toast Update:** Updated the post-registration success message for international registrants to explicitly state: "Successfully Registered! Please check your email to continue the payment process."

### Files Modified

#### Frontend (`apcs_web/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/Pages/Register/Register.js` | MODIFIED | Intercepted international users, skipped `createRegistrationInvoice`, and called `sendEmailPaymentInfoOptions` instead. |

---

## 📧 Payment Info Options - Registrant Details Enhancement

**Date:** 2026-07-25
**Status:** ✅ Completed

### What Was Built

1. **Registrant Details in Email:** Updated the "Payment Info (Both Options)" email template to dynamically include a prominent "Registration Details" box at the top of the email instead of just a generic payment reference box at the bottom. 
2. **Dynamic Data Parsing:** The email now includes the registrant's specific **Name**, **Category** (e.g., Guzheng-Openageguzheng), **Amount** (e.g., USD 95 based on their actual competition type and currency), and **Payment Reference**.
3. **Frontend Integration:** Updated `handleSendPaymentInfoOptions` and `handleSendTestEmail` in `RegistrantDashboard.js` to correctly format and pass the `price`, `competitionCategory`, and `paymentReferenceOverride` payloads to the backend API.

### Files Modified

#### Backend (`apcs_service/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/services/EmailService.js` | MODIFIED | Passed new parameters (`price`, `competitionCategory`, `paymentReferenceOverride`) into the `PAYMENT_INFO_OPTIONS` template. |
| `src/services/EmailTemplateService.js` | MODIFIED | Restructured the `PAYMENT_INFO_OPTIONS` HTML to include the new "Registration Details" block at the top and removed the redundant bottom reference block. |

#### Frontend (`apcs_web/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/Pages/AdminDashboard/RegistrantDashboard.js` | MODIFIED | Updated the payload for the `sendEmailPaymentInfoOptions` API call to include all required dynamic registrant information. |

---

## 🌍 Country Code Parsing Bug Fix

**Date:** 2026-07-25
**Status:** ✅ Completed

### What Was Built

1. **Country Code Parsing Fix:** Fixed a bug in `RegistrantDashboard` where the country of a registrant was being incorrectly parsed. Previously, the system would indiscriminately prepend a `+` to the `phoneNumber` field (e.g., `90029350` became `+90029350`), which falsely matched `+90` (Turkey). The code was updated to prioritize `performer.country` and `performer.countryCode` over parsing `phoneNumber`.
2. **Data Structure Documentation Update:** Updated `docs/architecture.md` with a critical warning regarding `phoneNumber` vs `countryCode` in the `performers` array to prevent similar parsing mistakes in the future.

### Files Modified

#### Documentation (`docs/`)

| File | Action | Purpose |
|------|--------|---------|
| `docs/architecture.md` | MODIFIED | Added critical documentation explaining that `phoneNumber` does not include the country code and that `country` or `countryCode` should always be prioritized. |

#### Frontend (`apcs_web/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/constant/RegistrantsColumn.js` | MODIFIED | Updated the `getCountry` extraction logic to correctly check `performer.country` and `performer.countryCode`. |

---

## 📧 Payment Request Email & Country-Specific Notes

**Date:** 2026-07-20
**Status:** ✅ Completed

### What Was Built

1. **Payment Request Feature:** Added the ability for admins to manually send Bank Transfer and PayNow payment request emails directly from the `RegistrantDashboard` per row.
2. **Dynamic Fee Notes by Country:** Integrated a country selection modal (Singapore/Malaysia/None) before sending payment requests or test emails. This allows admins to attach dynamic, country-specific fee notes (e.g., SGD vs. MYR) to the bottom of the emails based on the client's location.
3. **Backend Template Updates:** Updated `EmailService.js` to accept a `feeNote` parameter and conditionally render an "Important Notes" section at the bottom of the Bank Transfer and PayNow email templates.
4. **Test Email Enhancement:** Streamlined the "Payment Request Emails" test section with an inline country selector and consolidated buttons for testing the new templates.

### Files Modified

#### Backend (`apcs_service/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/services/EmailService.js` | MODIFIED | Added `feeNote` parameter to `sendEmailPaymentRequest` and `sendEmailPaymentRequestPaynow` and injected it into the HTML templates. |

#### Frontend (`apcs_web/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/Pages/AdminDashboard/RegistrantDashboard.js` | MODIFIED | Added payment request buttons per row, implemented a country selection modal for dynamic fee notes, and updated the test email section with an inline selector. |

---

## 🎟️ Dynamic Venue Seating & Validation Overhaul

**Date:** 2026-07-19
**Status:** ✅ Completed

### What Was Built

1. **Dynamic Venue Configuration:** Removed hardcoded venue fallback logic from the admin seating management, ensuring `PublicCustomersList.js` and `SeatEvent.js` dynamically pull venue data from the event configuration.
2. **Key Collision Fix (Seat Generation):** Patched the `sessionsSeatsGenerated` dictionary across the application (`PerformerSessionsSettings.js`, `OrchestraSettings.js`, and `SeatEvent.js`) to prepend `venueId` (e.g. `${venueId}_${date}_${time}`). This fixed a bug where generating seats for Session 1 in Venue A would incorrectly mark Session 1 in Venue B as generated.
3. **Complimentary Tickets UI Warning:** Added a clear warning block in `PublicTicketBookingPage.js` to alert users when their eligible complimentary tickets mathematically exceed the remaining quota of the selected orchestra session, so they understand why their grant was capped.
4. **Registrant Name Consistency:** Locked down the "Paying for Registrant" input field in Step 4 to `readOnly`, preventing users from altering the selected registrant identity at checkout.
5. **Firestore Transaction Read/Write Separation:** Fixed a fatal `Firestore transactions require all reads to be executed before all writes` error in `PublicTicketRepository.js`. Refactored the `runTransaction` block into strict **Read Phase** and **Write Phase** blocks.
6. **Ticket Quantity Validation Fix:** Updated the backend checkout validation in `PublicTicketRepository.js` to natively understand that paid seats (`selectedSeatIds`) and free seats (`orchestraSelectedSeatIds`) are passed as separate arrays, removing the legacy calculation that artificially halved seat selections.
7. **Email Seat Separation:** Updated the `sendPublicBookingConfirmationEmail` flow in `EmailService.js` and `EmailTemplateService.js` to distinctly list "Competition Seats" and "Orchestra Seats" on separate lines instead of fusing them into a single string. This prevents user confusion if they are attending sessions in different venues/times.
8. **Seat Occupancy Color Fix:** Fixed a UI bug in `CustomSeatPicker.js` where all unavailable seats (booked, locked, reserved) were hardcoded to render as grey `#2a2a2a`, making it impossible for admins to see the red/orange status colors in the `SeatOccupancy.js` dashboard. The component now accepts and prioritizes a `statusColor` prop from the admin view while maintaining the grey styling for the public view.
9. **Public Ticket Checkout Status Fix:** Updated `PublicTicketRepository.js` to save successfully paid tickets with `status: 'booked'` instead of `'reserved'`. This ensures the Admin Dashboard correctly identifies ticket ownership and displays the user's name in tooltips instead of "Reserved for: N/A".

24. **UI Seats Summary Breakout & Orchestra Session Details:** Fixed a layout issue in `PublicTicketBookingPage.js` where large numbers of selected seats broke the summary view. The summary now cleanly splits "Orchestra Seats" and "Paid/Additional Seats" into their own multi-line rows with word-wrapping. Additionally, the summary now dynamically displays the venue, date, and time of the actual selected Orchestra Session instead of incorrectly defaulting to the underlying performance session's metadata.
25. **Email Seat Labels Fix:** Fixed a critical bug in `PublicTicketRepository.js` and `EmailService.js` where seat labels (e.g. `G6`, `L8`) were failing to parse properly in confirmation emails due to the new UUID-based Seat IDs, causing the emails to render fallback text like `Venue, Venue`. The frontend now explicitly maps and sends the human-readable `performanceSeatLabels` and `orchestraSeatLabels` arrays in the booking payload. These are permanently saved into the `publicBookings` document, and the backend webhook reads them directly when dispatching the `Payment Confirmed` email.

### Files Modified

#### Backend (`apcs_service/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/repositories/PublicTicketRepository.js` | MODIFIED | Fixed transactional rule violation (Read before Write) and updated ticket quantity validation logic. |
| `src/services/EmailService.js` | MODIFIED | Separated `selectedSeatIds` and `orchestraSelectedSeatIds` into distinct template variables. |
| `src/services/EmailTemplateService.js` | MODIFIED | Updated the HTML template to render Competition Seats and Orchestra Seats on separate lines if applicable. |

#### Frontend (`apcs_web/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/Pages/AdminDashboard/PerformerSessionsSettings.js` | MODIFIED | Appended `venueId` to `sessionsSeatsGenerated` keys. |
| `src/Pages/AdminDashboard/OrchestraSettings.js` | MODIFIED | Appended `venueId` to `sessionsSeatsGenerated` keys. |
| `src/Pages/AdminDashboard/PublicCustomersList.js` | MODIFIED | Removed hardcoded venues and migrated to dynamic mapping. |
| `src/Pages/AdminDashboard/SeatEvent.js` | MODIFIED | Removed hardcoded venues and updated generation keys. |
| `src/Pages/TicketBooking/PublicTicketBookingPage.js` | MODIFIED | Made Step 4 Registrant Name read-only, and added quota cap warning block in Step 3. |

---
## 🤖 ReCAPTCHA Token Expiry & Concurrent Registration Fallback

**Date:** 2026-07-19
**Status:** ✅ Completed

### What Was Built

1. **ReCAPTCHA Token Expiry Fix:** Resolved a critical issue where the Google reCAPTCHA token would expire (timeout after 2 minutes) while waiting for large 1.5GB video uploads to finish. The `grecaptcha.execute()` call was moved to trigger *after* the S3 video upload completes, right before the backend submission, guaranteeing a fresh token every time.
2. **Concurrent Registration Fallback (Invoice API):** Implemented a graceful fallback mechanism on the frontend to prevent users from encountering errors if the Paper.id invoice creation API times out or fails under heavy concurrent load (e.g., 50+ users registering simultaneously). The frontend now silently catches the error, falls back to the standard email success flow, and allows the backend to tag the `invoiceStatus` as `FAILED` for admin review.
3. **Enterprise Migration Revert:** Cleaned up and reverted an experimental reCAPTCHA Enterprise attempt, ensuring the system reliably uses the stable v3/v2 invisible `api.js` script with the correct Site/Secret key pairs mapped through the `.env` variables.

### Files Modified

#### Frontend (`apcs_web/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/Pages/Register/Register.js` | MODIFIED | Relocated `grecaptcha.execute()` generation logic. Added a `try/catch` fallback block around `apis.payment.createRegistrationInvoice`. Reverted experimental enterprise script loading. |

#### Backend (`apcs_service/`)

| File | Action | Purpose |
|------|--------|---------|
| `.env` | MODIFIED | Re-synchronized the `RECAPTCHA_SECRET_KEY` variable to strictly match the valid Site Key provided by the admin. |

---

## 🧾 Invoice Status Tracking & Admin Filter

**Date:** 2026-07-19
**Status:** ✅ Completed

### What Was Built

1. **Invoice Status Tracking:** Added an `invoiceStatus` field to `Registrants2025` to track whether Paper.id invoice generation succeeded (`CREATED`) or failed (`FAILED`) during the automated background process.
2. **Dashboard Filter:** Added a new "Filter by Invoice Status" dropdown (`<Select>`) in the Admin `RegistrantDashboard` so admins can easily find failed invoices.
3. **Table Column:** Added an `Invoice Status` column next to `Payment Status` in the admin table.

### Files Modified

#### Backend (`apcs_service/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/controllers/PaperController.js` | MODIFIED | Added `invoiceStatus: "CREATED" / "FAILED"` explicit updates to Firestore after attempting invoice generation. |

#### Frontend (`apcs_web/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/Pages/AdminDashboard/RegistrantDashboard.js` | MODIFIED | Added `invoiceStatusFilter` state and UI dropdown for filtering. |
| `src/hooks/useFetchRegistrantsData.js` | MODIFIED | Added client-side filtering logic for `invoiceStatusFilter`. |
| `src/constant/RegistrantsColumn.js` | MODIFIED | Added `Invoice Status` column. |
| `src/Pages/Register/Register.js` | MODIFIED | Added a `try/catch` fallback in `apis.payment.createRegistrationInvoice` to ensure successful registration even if Paper.id API times out. |

#### Documentation

| File | Action | Purpose |
|------|--------|---------|
| `docs/architecture.md` | MODIFIED | Documented the new `invoiceStatus` field. |
| `docs/progress.md` | MODIFIED | Added this entry. |

---

## 🛡️ Infrastructure: Cloudflare "Ticket War" Defense Strategy

**Date:** 2026-07-05
**Status:** ✅ Completed

### What Was Built

Verified and documented a robust infrastructure scaling strategy to protect the constrained shared hosting server (30 Entry Process limit) during high-concurrency ticket sales ("Ticket Wars"). 

1. **Static Asset Caching**: Leveraged Cloudflare to cache all React frontend assets (`Cf-Cache-Status: HIT`), preventing static file requests from instantly exhausting the origin server's entry processes.
2. **API Bypass Rules**: Verified Cloudflare Page Rules to explicitly bypass caching for all `/api/*` endpoints (`Cf-Cache-Status: DYNAMIC`), ensuring dynamic checkout sessions and database writes securely reach the Express server without cross-user data contamination.

### Files Modified

#### Documentation

| File | Action | Purpose |
|------|--------|---------|
| `docs/architecture.md` | MODIFIED | Added Section 8 "Infrastructure & Scaling" documenting the Cloudflare defense strategy. |

---

## 🎫 Ticketing Flow & Complimentary Orchestra Quota Fix

**Date:** 2026-07-05
**Status:** ✅ Completed

### What Was Built

1. **Complimentary Quota Validation**: Fixed a critical backend bug where complimentary orchestra tickets for Registrant Winners were completely ignored. The backend now securely reads `orchestraSelectedSeatIds` and immediately increments `complimentaryClaimed` on the event document during the booking transaction to prevent overselling the free quota.
2. **Atomic Orchestra Seat Locking**: During checkout, the backend now safely locks the free `orchestraSelectedSeatIds` for 30 minutes alongside the paid `selectedSeatIds`, ensuring nobody else can take those exact seats while the user is paying via Paper.id.
3. **Automated Quota & Seat Refund**: Upgraded both the `PublicTicketSweeper.js` cron job and the `setTimeout` expiry block. If a user fails to pay within 30 minutes, an atomic transaction fires that actively releases the free orchestra seats AND automatically refunds the `complimentaryClaimed` quota back to the event pool, ensuring the tickets aren't permanently lost to abandoned carts.
4. **Webhook Reservation Confirmation**: Updated the Paper.id webhook listener `handlePublicTicketWebhookPaid` to merge the paid seats and the complimentary orchestra seats, permanently reserving both sets when the payment is successfully completed.
5. **UI Refinements**: 
   - Added a prominent "Notice: All ticket sales are final and strictly non-refundable" alert directly on the `WaitingPayment.js` checkout screen.
   - Centered the countdown timer text for better visual alignment.

### Files Modified

#### Backend (`apcs_service/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/repositories/PublicTicketRepository.js` | MODIFIED | Included `orchestraSelectedSeatIds` in payload destructuring, added `complimentaryClaimed` quota management inside the `createBooking` transaction, added seat lock updates, and updated webhook confirmation merging logic. |

#### Frontend (`apcs_web/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/Pages/Register/WaitingPayment.js` | MODIFIED | Added non-refundable disclaimer and centered the countdown timer wrapper block. |

---

## 🎟️ Performance Invitation Email Flow

**Date:** 2026-07-05
**Status:** ✅ Completed

### What Was Built

1. **New Email Template**: Created `PERFORMANCE_INVITATION` email template targeting Gold, Silver, and Diamond award winners for the APCS Gala Concert. The email is highly customized based on user's name.
2. **PDF Attachment Support**: Added support for static PDF attachments via `apcs_service/src/services/attachments` (using `fs` resolving relative paths) mapping directly to the email flow without breaking Node.js server boundaries.
3. **Backend Logic & Validations**: 
   - Added logic to automatically check the `finalAward` for the selected registrants.
   - If a registrant doesn't have a valid final award (Gold, Silver, Diamond) or their award is "Participant", the backend securely drops them, logs the error, and proceeds with the rest of the batch, preventing invalid invites.
4. **Admin Dashboard Integration**: Added a prominent "Send Performance Invitation" button on the Admin Dashboard under "Email Management."
5. **Interactive UI Modal**: Admins are presented with an advanced selection modal with specific filtering criteria (Name, Category, Award), DatePickers to inject dynamic fields (`confirmationDeadline`, `rundownReleaseDate`), and comprehensive selection tracking.

### Files Modified

#### Backend (`apcs_service/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/services/EmailTemplateService.js` | MODIFIED | Included `PERFORMANCE_INVITATION` template mapping |
| `src/services/EmailService.js` | MODIFIED | Implemented logic to support `.pdf` static file attachments + server-side validation |
| `src/controllers/EmailController.js` | MODIFIED | Exposed `sendEmailPerformanceInvitation` controller |
| `src/routes/PaymentRoute.js` | MODIFIED | Added POST `/sendEmailPerformanceInvitation` route |
| `src/services/attachments/PERFORMANCE_INVITATION_2026.pdf` | NEW | Dummy static PDF file |

#### Frontend (`apcs_web/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/apis/index.js` | MODIFIED | Wrapped backend endpoints `sendEmailPerformanceInvitation` |
| `src/Pages/AdminDashboard/RegistrantDashboard.js` | MODIFIED | Extended UI to include DatePickers, a specific Table filtering by awards, and the Action buttons in the `Email Management` panel |

---

## 🎼 Repertoire Title & Environment Hardening

**Date:** 2026-07-05
**Status:** ✅ Completed

### What Was Built

1. **Repertoire Title Field**: Added a new field for participants to input their "Title of Song / Repertoire" directly on the `/register` page below the teacher's name.
2. **Admin UI Support**: The `SessionAssignmentManager` admin panel now dynamically displays the repertoire title (🎼 [Title]) natively within the session cards, enabling admins to make more informed scheduling decisions without clicking into details.
3. **Backend Propagation**: Ensured `repertoireTitle` flows through the backend endpoints, including aggregation via `PublicTicketRepository`. Because the original backend dynamically handles incoming destructured payload fields (`...dataToSave`), the new field writes to Firestore natively without requiring schema migrations.
4. **Environment Hardening**: Patched `PaperController.js` and `PublicTicketController.js` webhook listeners to robustly handle edge cases where `process.env.PAPER_ENV` equals `'Production'` instead of strictly `'production'` or `'prod'`, preventing payload structure mismatches on incoming payments.
5. **E2E Automation**: Updated the Playwright scripts (`register.spec.js` and `vocal-choir-discount.spec.js`) to automatically inject test data for the new repertoire title field during continuous integration tests.

### Files Modified

#### Backend (`apcs_service/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/controllers/PaperController.js` | MODIFIED | Added robust `paperEnv` capitalization checks for the Paper.id webhook payload |
| `src/controllers/PublicTicketController.js` | MODIFIED | Added robust `paperEnv` capitalization checks for the Public Ticket webhook payload |
| `src/repositories/PublicTicketRepository.js` | MODIFIED | Included `repertoireTitle` in the winners aggregate fetch payload |

#### Frontend (`apcs_web/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/Pages/Register/Register.js` | MODIFIED | Rendered the "Title of Song / Repertoire" field, added it to the form schema and submission payload |
| `src/components/molecules/AdminContentComponent/SessionAssignmentManager.js` | MODIFIED | Displayed the repertoire title visually on admin session cards and mapped it into the serialized API payload |
| `src/constant/translations/en.json` & `id.json` | MODIFIED | Added translation tokens for `repertoireTitle` and placeholders |
| `e2e/register.spec.js` | MODIFIED | Automated the repertoire title input field in the main testing suite |
| `e2e/vocal-choir-discount.spec.js` | MODIFIED | Automated the repertoire title input field in the discount testing suite |

---

## 🛡️ Public Ticket Race Condition & Expiry Protection

**Date:** 2026-06-28
**Status:** ✅ Completed

### What Was Built

Implemented a bulletproof seat locking and invoice expiration mechanism ("Option 4") to prevent users from paying for expired reservations and causing race conditions on the Paper.id side.

1. **Active Invoice Deletion (Backend)**: Added `deleteInvoice` to the Paper repository. When a seat lock expires after 30 minutes, the server actively reaches out to Paper.id via `DELETE /sales-invoices/{id}` to void the invoice.
2. **Instant & Fallback Timers (Backend)**: 
   - A `setTimeout` runs exactly 30 minutes after checkout to instantly void the invoice and release seats.
   - A `PublicTicketSweeper` background job runs every 5 minutes to sweep and void any stale pending invoices in case the Node.js server restarts and drops the `setTimeout` tasks.
3. **Webhook Safety Guard (Backend)**: Added a hard check inside the `/public-ticket/webhook` handler. If the webhook arrives *after* the `lockExpiresAt` timestamp, the payment is rejected, preventing race conditions where the user pays at the exact moment their lock expires.
4. **Live Countdown (Frontend)**: Updated the `WaitingPayment.js` page to actively poll a new `/api/v1/apcs/public-ticket/booking-status/:bookingId` endpoint. Displays a real-time countdown timer (e.g., `29:59`). If the timer hits `00:00` or the ticket is marked expired, the "Pay Now" link is removed and a red "Time Expired" alert is shown to prevent the user from attempting payment.

### Files Modified

#### Backend (`apcs_service/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/repositories/PaperRepository.js` | MODIFIED | Added `deleteInvoice` API integration with Paper.id. |
| `src/repositories/PublicTicketRepository.js` | MODIFIED | Added `setTimeout` logic on checkout to delete invoice on expiry. Added `lockExpiresAt` safety guard to webhook handler. |
| `src/jobs/PublicTicketSweeper.js` | NEW | Background cron job that runs every 5 mins to clean up expired invoices if server restarts. |
| `index.js` | MODIFIED | Mounted the `PublicTicketSweeper` job on startup. |
| `src/controllers/PublicTicketController.js` | MODIFIED | Added `getBookingStatus` endpoint for frontend polling. |
| `src/routes/PaymentRoute.js` | MODIFIED | Mounted `GET /public-ticket/booking-status/:bookingId`. |

#### Frontend (`apcs_web/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/Pages/Register/WaitingPayment.js` | MODIFIED | Added `setInterval` countdown timer. Triggers "Time Expired" state. |
| `src/Pages/TicketBooking/PublicTicketBookingPage.js` | MODIFIED | Passes `isPublicTicket: true` state to the waiting payment page. |
| `src/apis/index.js` | MODIFIED | Added `publicTicket.getBookingStatus` API call. |

#### Documentation

| File | Action | Purpose |
|------|--------|---------|
| `docs/SEAT_BOOKING_FLOW.md` | MODIFIED | Updated flow to document Paper.id active voiding and countdown. |
| `docs/TICKETING_SYSTEM_GUIDE.md` | MODIFIED | Updated Payment & Webhooks section with Expiry Logic details. |
| `docs/progress.md` | MODIFIED | Added this entry. |

---

## 🎫 Ticketing System Audit & Bug Fixes

**Date:** 2026-06-27
**Status:** ✅ Completed

### What Was Built

Completed a full audit of the ticketing system admin flow and implemented several fixes and documentation updates based on the user's feedback:
1. **Unified `publicBookings` Collection:** Migrated away from year-specific collections (e.g., `publicBookings2026`) to a single unified `publicBookings` collection. Updated `PublicTicketRepository` and `PublicCustomersList` to read/write from this unified collection, filtering by `currentEventId`.
2. **Fixed Rollback Bug:** Fixed a variable scope error (`bookingData.eventId` → `eventId`) in the `PublicTicketRepository` manual rollback catch block.
3. **SessionId Parsing Fix:** Fixed an issue where the Session ID parsing in `PublicTicketRepository.js` failed for Venue IDs containing underscores (e.g. `Venue_uuid`), which caused the Venue to display incorrectly as `"Venue"` and the date as `"uuid"` in the Public Booking UI.
4. **Ticket Pricing & Addon Calculation Fix:** Fixed `PublicTicketBookingPage.js` where string concatenation was happening in the total calculation instead of arithmetic addition due to `price` being stored as a string. Updated `TicketPricingSettings.js` to explicitly cast `price` values to `Number` before saving to Firestore to prevent future data issues.
5. **Dynamic Venue Labels:** Updated `PublicTicketController` to dynamically fetch the event data and resolve the venue's label for the "Seat Held" and "Booking Confirmation" emails, removing the hardcoded fallback.
6. **Orchestra Settings Polish:** Replaced the free-text `time` input with a dynamic dropdown `<Select>` populated from the venue's `sessions` for the selected date. Also added `eventId: currentEventId` to newly generated seat documents.
7. **Paper.id Invoice Dynamics:** Removed hardcoded venue names ("Jatayu" / "Melati") from the Paper.id invoice generation in `PublicTicketRepository` and updated it to dynamically read the venue label from the event configuration.
8. **Email Template Refactoring:** Moved the seat-hold and booking-confirmation email templates out of `PublicTicketController.js` and into `EmailTemplateService.js` to keep controllers clean. Standardized their design by reusing `generateCommonHeader()` and `generateCommonFooter()` for a consistent APCS brand appearance.
9. **Emoji & Emoticon Cleanup:** Removed all emojis/emoticons (e.g., 🎓, ⏱, ✓) from `PublicTicketBookingPage.js` and the email templates to ensure a highly professional UI and communication standard.
10. **Documentation Sync:** Created a comprehensive `docs/TICKETING_SYSTEM_GUIDE.md` for internal staff. Synced `docs/architecture.md` and `docs/SEAT_BOOKING_FLOW.md` with the new data model.

### Files Modified

#### Backend (`apcs_service/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/repositories/PublicTicketRepository.js` | MODIFIED | Changed collection to `publicBookings`, fixed variable scope in rollback. Also fixed `getTodayAllowedTiers` to merge overlapping schedule dates. |
| `src/controllers/PublicTicketController.js` | MODIFIED | Fetches dynamic venue label before sending emails. |

#### Frontend (`apcs_web/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/Pages/AdminDashboard/PublicCustomersList.js` | MODIFIED | Changed to read from `publicBookings`, filtered by `currentEventId`, formatted columns. |
| `src/Pages/AdminDashboard/OrchestraSettings.js` | MODIFIED | Added `<Select>` for time based on selected venue/date, added `eventId` to seat batch write. |
| `src/components/molecules/AdminContentComponent/SessionAssignmentManager.css` | MODIFIED | Added `flex-shrink: 0` to `.sam-session-card` to prevent clipping when expanding multiple sessions. Updated layout to have strict height with internal scrollbars. |
| `src/Pages/TicketBooking/PublicTicketBookingPage.js` | MODIFIED | Fixed `isPublicEnabled` to merge overlapping eligibility schedule entries for the same date. Fixed UI bug where Venue IDs with underscores caused incorrect date/venue parsing. |
| `src/Pages/AdminDashboard/TicketPricingSettings.js` | MODIFIED | Updated `addScheduleEntry` to merge tiers into existing dates instead of creating duplicates. |

#### Documentation

| File | Action | Purpose |
|------|--------|---------|
| `docs/TICKETING_SYSTEM_GUIDE.md` | NEW | Internal staff guide for configuring and monitoring the ticketing flow. |
| `docs/architecture.md` | MODIFIED | Updated references to `publicBookings`. |
| `docs/SEAT_BOOKING_FLOW.md` | MODIFIED | Updated checkout flow and seat generation details. |
| `docs/progress.md` | MODIFIED | Added this entry. |

---

## ⚖️ Registrant Score & Award Discrepancy Fix

**Date:** 2026-06-23
**Status:** ✅ Completed

### What Was Built

Addressed an issue where a student's score in the `RegistrantDashboard` differed from `ScoringRecap` because the dashboard previously ignored admin-adjusted scores during dynamic average calculations.

1. **Dashboard Dynamic Average Alignment:** Updated the calculation logic in `RegistrantDashboard` (both on-the-fly and during "Sync All Scores") to prioritize `adminAdjustedScore` if one exists, matching the `ScoringRecap` logic.
2. **Tooltip Insight:** Enhanced the jury breakdown tooltip in the Registrants table to explicitly show the adjustment if an admin intervened: e.g., `75 (Original: 85)`.
3. **Award Visibility in Recap:** Added a dynamic "Award" column to the `ScoringRecap` page, mimicking the `RegistrantDashboard`, complete with tier colors and a "VERIFIED" badge when finalized.

### Files Modified

#### Frontend (`apcs_web/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/Pages/AdminDashboard/RegistrantDashboard.js` | MODIFIED | Included `adminAdjustedScore` in dynamic `getScoreData` mapping and the `handleSyncAllScores` database batch update to ensure accurate averages. |
| `src/constant/RegistrantsColumn.js` | MODIFIED | Updated the `Popover` list items to display both the adjusted and original scores side-by-side if applicable. |
| `src/Pages/AdminDashboard/ScoringRecap.js` | MODIFIED | Added an `Award` column dynamically calculating the final award based on the average score, utilizing `calculateAward` from `Utils.js`. |

---

## 🛑 Registration Enable/Disable Feature

**Date:** 2026-06-16
**Status:** ✅ Completed

### What Was Built

Added a global setting to the Admin Dashboard allowing admins to seamlessly enable or disable the public Registration page (`/register`). When disabled, the form is completely hidden and replaced with an elegant, APCS-branded "Under Maintenance" full-screen overlay. 

### Files Modified

#### Backend (`apcs_service/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/repositories/SystemSettingsRepository.js` | MODIFIED | Added `isRegistrationEnabled` to the `updateGlobalSettings` whitelist payload to persist the toggle state. |

#### Frontend (`apcs_web/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/context/DataContext.js` | MODIFIED | Fetches and stores `isRegistrationEnabled` from global settings. |
| `src/Pages/AdminDashboard/SystemSettings.js` | MODIFIED | Added a new "Registration Configuration" card with a toggle switch. |
| `src/Pages/Register/Register.js` | MODIFIED | Conditionally renders the "Under Maintenance" UI when registration is disabled. |

---

## 📧 Resend Registration Confirmation Email (Admin Fallback)

**Date:** 2026-06-16
**Status:** ✅ Completed

### What Was Built

Added a "Resend Email" button to the Registrant Dashboard table so admins can manually resend the registration confirmation email to registrants who didn't receive it — e.g., due to Paper.id webhook failures or email delivery issues.

The backend endpoint replicates the **exact same email logic** used in `handlePaperWebhook`: it fetches the registrant from Firestore, groups performers by email, formats the price, and calls both `sendEmailFunc` (confirmation to user) and `sendEmailNotifyApcs` (admin notification).

### Files Modified

#### Backend (`apcs_service/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/controllers/PaperController.js` | MODIFIED | Added `resendConfirmationEmail` function — mirrors webhook email logic |
| `src/routes/PaymentRoute.js` | MODIFIED | Added `POST /resendConfirmationEmail` route |

#### Frontend (`apcs_web/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/apis/index.js` | MODIFIED | Added `resendConfirmationEmail` API call |
| `src/Pages/AdminDashboard/RegistrantDashboard.js` | MODIFIED | Added `handleResendConfirmationEmail` handler + `resendingId` state |
| `src/constant/RegistrantsColumn.js` | MODIFIED | Added "Resend Email" button with `MailOutlined` icon to table actions column |

---

## 💱 Configurable USD→IDR Exchange Rate

**Date:** 2026-06-06
**Status:** ✅ Completed

### What Was Built

Made the USD→IDR exchange rate configurable from the Admin Dashboard instead of being hardcoded in `invoiceUtils.js`. The rate is now stored in Firestore (`systemSettings/global → usdToIdrRate`) and fetched at invoice creation time.

1. **Admin UI** — New "Exchange Rate Configuration" card on the System Settings page with an `InputNumber` (min 10,000 / max 25,000 IDR) and save button.
2. **Backend** — `PaperRepository.createInvoice` fetches the rate from Firestore and passes it to `buildInvoiceItem()` / `buildInvoiceNotes()`. Falls back to `DEFAULT_USD_TO_IDR_RATE = 17800` if the Firestore value is missing.
3. **Rate Integrity Tests** — 6 new tests in `invoiceUtils.test.js` verifying: fallback behavior (null/undefined/0 → default), custom rate is actually used, notes display the correct rate, IDR items are unaffected. These run automatically via `test-all.ps1`.

### Files Modified

#### Backend (`apcs_service/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/utils/invoiceUtils.js` | MODIFIED | Replaced `USD_TO_IDR_RATE` constant with `DEFAULT_USD_TO_IDR_RATE` fallback; `buildInvoiceItem` and `buildInvoiceNotes` now accept `usdToIdrRate` as parameter |
| `src/repositories/PaperRepository.js` | MODIFIED | Fetches `usdToIdrRate` from `systemSettings/global` and passes it to invoice utils |
| `src/repositories/SystemSettingsRepository.js` | MODIFIED | Added `usdToIdrRate` as a supported field in `updateGlobalSettings` |
| `src/utils/__tests__/invoiceUtils.test.js` | MODIFIED | Updated existing tests to pass rate as parameter; added 6 exchange rate integrity tests |

#### Frontend (`apcs_web/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/Pages/AdminDashboard/SystemSettings.js` | MODIFIED | Added "Exchange Rate Configuration" card with InputNumber (min/max validated) |

#### Documentation

| File | Action | Purpose |
|------|--------|---------|
| `docs/architecture.md` | MODIFIED | Updated section 2.8 with `usdToIdrRate` field documentation |
| `docs/progress.md` | MODIFIED | Added this entry |

---

## 🚀 E2E Registration Testing

**Date:** 2026-06-05
**Status:** ✅ Completed

### Latest Updates
- **E2E Playwright Tests Added:** Created `/apcs_web/e2e/register.spec.js` to automate form filling and validation for single performers, 5-person ensembles, and 12-person vocal choirs (to verify invoice splitting logic). Scripts target production by default and gracefully handle ReCAPTCHA pauses.
- **Added TESTING.md:** Documented E2E testing commands for quick reference.

---

## 🏆 Scoring Recap Admin Page & Assessment Form Layout Update

**Date:** 2026-06-04
**Status:** ✅ Completed

### What Was Built

1. **Scoring Recap Admin Page** — New page in Admin Dashboard (Scoring Management → Scoring Recap) for the APCS team to review all jury scores across registrants. Supports multiple juries per registrant with average score calculation.

2. **Admin Score Adjustments** — Admin can adjust a jury's score without modifying the original. Stored in a separate `adminAdjustedScore` field. The jury member always sees their original score. Average calculation uses the adjusted score when available.

3. **Score Finalization** — Admin can mark a registrant's scores as "Finalized", which locks the jury from editing. Shows 🔒 badge in both admin and jury dashboards. Can be reversed (unfinalized) if needed.

4. **CSV Export** — Download scoring data as CSV with all jury scores, adjustments, feedback, and APCS notes per registrant.

5. **Assessment Form Layout Update** — Restructured jury AssessmentForm to match prototype: performance feedback full-width on top, then notes + overall score side-by-side below.

6. **Menu Rename** — "Jury Management" renamed to "Scoring Management" with two sub-items: "Scoring Recap" (new) and "Jury Deadlines" (existing).

### Files Created / Modified

#### Frontend (`apcs_web/`)

| File | Action | Purpose |
|------|--------|---------|
| `Pages/AdminDashboard/ScoringRecap.js` | NEW | Admin page: category filter, expandable table with multi-jury scores, admin adjustments, finalization, CSV export |
| `Pages/AdminDashboard/AdminDashboard.js` | MODIFIED | Renamed "Jury Management" → "Scoring Management", added "Scoring Recap" menu item (key `'21'`) |
| `Pages/JuryDashboard/AssessmentForm.js` | MODIFIED | Added `isFinalized` prop — disables inputs and shows finalized banner when score is locked. Also restructured form layout to match prototype. |
| `Pages/JuryDashboard/JuryDashboard.js` | MODIFIED | Passes `isFinalized` to AssessmentForm, shows 🔒 Finalized badge on locked rows in table |
| `Pages/JuryDashboard/JuryDashboard.css` | MODIFIED | Added `.jd-score-input` placeholder styling |

#### Documentation

| File | Action | Purpose |
|------|--------|---------|
| `docs/architecture.md` | MODIFIED | Updated JuryScores2025 schema with admin scoring fields (`adminAdjustedScore`, `finalizedAt`, etc.) |
| `docs/progress.md` | MODIFIED | Added this entry |

### Key Design Decisions

1. **Admin edits stored separately** — `adminAdjustedScore` is a new field on `JuryScores2025` docs. The jury's original `score` is never modified. This prevents jury confusion ("why did my score change?").

2. **Effective score = adminAdjustedScore ?? score** — Average calculation uses the adjusted score when present, otherwise the original. This gives admin full control over the final average.

3. **Finalization = real lock** — Setting `isFinalized: true` on all jury score docs for a registrant actually disables the jury's form inputs and save button. It's not just a visual marker.

4. **Batch finalization** — All jury score docs for a registrant are updated in a single Firestore `writeBatch`, ensuring atomicity.

5. **No new collections** — Reuses existing `JuryScores2025` collection with new optional fields. Backward-compatible with existing data.

---

## ⏰ Jury Deadline Admin UI & Login Enforcement

**Date:** 2026-06-04
**Status:** ✅ Completed

### What Was Built

1. **Jury Deadline Settings Admin Page** — New page in Admin Dashboard (Jury Management → Jury Deadlines) to manage per-competition-category scoring deadlines. Admins can add, edit, and remove deadlines with a date-only picker. The time is automatically set to **23:59:59** end-of-day, so jury can score all day until the deadline date ends.

2. **Jury Email Login Blocking** — When a jury member tries to log in via email/password and their competition category's deadline has passed, login is blocked. The user is signed out immediately and shown an error: *"The scoring period for [category] has ended."* Admin/subadmin logins and Google sign-in are never affected.

3. **AGENTS.md Update** — Added "Restricted Verification" rule to prevent the agent from launching browsers for UI verification. The user verifies UI manually; agent provides walkthrough artifacts.

### Files Created / Modified

#### Frontend (`apcs_web/`)

| File | Action | Purpose |
|------|--------|---------|
| `Pages/AdminDashboard/JuryDeadlineSettings.js` | NEW | Admin page: add/edit/delete per-category jury deadlines with date picker, status tags, and save |
| `Pages/AdminDashboard/AdminDashboard.js` | MODIFIED | Added "Jury Management" sidebar submenu with "Jury Deadlines" item (menu key `'20'`) |
| `context/DataContext.js` | MODIFIED | Added jury deadline enforcement in `signInWithEmail` — blocks login if category deadline has passed |

#### Documentation

| File | Action | Purpose |
|------|--------|---------|
| `docs/architecture.md` | MODIFIED | Updated section 2.8 with admin UI reference, date-only picker, auto end-of-day, and `DataContext` enforcement details |
| `docs/progress.md` | MODIFIED | Added this entry |
| `AGENTS.md` | MODIFIED | Added "Restricted Verification" section |

### Key Design Decisions

1. **Date-only picker** — Admins don't need to think about time. Selecting June 15 means the jury can score until 23:59:59 on June 15. The `toEndOfDay()` helper handles this automatically.

2. **Login blocking at auth layer** — Enforcement happens in `DataContext.signInWithEmail()` *after* Firebase Auth succeeds but *before* state is set or navigation occurs. The user is signed out of Firebase Auth immediately. This ensures the block can't be bypassed by navigating directly to `/juryDashboard`.

3. **Graceful degradation** — If the system settings API fails during login, the deadline check is skipped (jury can still log in). This prevents a settings outage from locking out all jury members.

4. **Category keys from `competitionList`** — The admin dropdown uses the same `competitionList` constant that registrants use during registration, ensuring key consistency between the deadline map and the jury user's `competitionCategory` field.

---

## 🔐 Login Split-Screen, Dashboard Logo, Simplified Scoring & Jury Deadline

**Date:** 2026-05-28
**Status:** ✅ Completed

### What Was Built

1. **Login Page Split-Screen** — Redesigned to a 50/50 split layout: left panel shows `contactUsPageBackground.jpeg` with overlay text, right panel contains the login form. Removed "forgot password" link.

2. **Dashboard Logo Replacement** — Replaced `<span class="jd-brand-logo">A</span>` text logo with `apc_logo_bold.svg` image in the JuryDashboard nav bar.

3. **Simplified Scoring** — Removed minus points, ScoreSlider, and quick-set chips from `AssessmentForm.js`. Now shows a clean single score input (0-100) + feedback textarea + comments textarea.

4. **Per-Category Jury Deadline** — Added `juryDeadlines` map field to `systemSettings/global` Firestore document. Each key is a competition category, value is an ISO-8601 deadline string.

5. **Deadline Warning Modal** — When jury logs in within 24 hours of their category's deadline, a `DeadlineWarningModal` displays a live countdown and dismiss button (shown once per session via `sessionStorage`).

6. **Deadline Display on Dashboard** — Live countdown chip in the nav bar. Normal = neutral, urgent (H-1) = red with pulse animation, expired = red static.

7. **Login Deadline Banners** — Login page shows informational banners: expired categories show "Scoring period has ended", urgent categories show remaining time. Google login and admin login remain unblocked.

### Files Created / Modified

#### Backend (`apcs_service/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/repositories/SystemSettingsRepository.js` | MODIFIED | Added support for `juryDeadlines` map field in `updateGlobalSettings` |

#### Frontend (`apcs_web/`)

| File | Action | Purpose |
|------|--------|---------|
| `Pages/Login/Login.js` | REWRITTEN | Split-screen layout, deadline banners, removed forgot password |
| `Pages/Login/Login.css` | REWRITTEN | 50/50 split screen, responsive stacking, deadline banner styles |
| `Pages/JuryDashboard/JuryDashboard.js` | MODIFIED | SVG logo import, deadline fetching/display, DeadlineWarningModal integration |
| `Pages/JuryDashboard/JuryDashboard.css` | MODIFIED | Added `.jd-brand-img`, `.jd-deadline` (normal/urgent/expired), `.jd-deadline-modal-icon` |
| `Pages/JuryDashboard/AssessmentForm.js` | REWRITTEN | Simplified to single score input + feedback + comments (removed slider, minus, quick-set) |
| `Pages/JuryDashboard/DeadlineWarningModal.js` | NEW | Warning modal with live countdown for H-1 deadline proximity |

#### Documentation

| File | Action | Purpose |
|------|--------|---------|
| `docs/architecture.md` | MODIFIED | Added section 2.8 documenting `juryDeadlines` in `systemSettings/global` |

---

## 💱 Update USD to IDR Conversion Rate

**Date:** 2026-05-25
**Status:** ✅ Completed

### What Was Built

Updated the fixed USD to IDR conversion rate used for international payments and price registrations from 17,200 to 17,800.

### Files Modified

#### Backend (`apcs_service/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/utils/invoiceUtils.js` | MODIFIED | Updated `USD_TO_IDR_RATE` constant to 17,800 |
| `src/utils/__tests__/invoiceUtils.test.js` | MODIFIED | Updated unit tests with the new 17,800 rate calculations |

---

## 🧪 Unit Testing for Critical Business Processes

**Date:** 2026-05-24
**Status:** ✅ Completed

### What Was Built

A comprehensive unit testing suite protecting the registration pricing, invoice conversion, and payment discount flows across both frontend and backend projects. Includes a Git pre-push hook that blocks pushes if any test fails.

### Test Coverage Summary

| Project | Test File | Tests | What It Covers |
|---------|-----------|:-----:|----------------|
| `apcs_service` | `invoiceUtils.test.js` | 11 | USD→IDR conversion (rate 17,200), IDR passthrough, discount conversion, invoice notes |
| `apcs_service` | `discountUtils.test.js` | 15 | All VocalChoir discount tiers (5-10/11-20/21-30), boundary values, wrong categories, edge cases |
| `apcs_website` | `priceProvider.test.js` | 20 | Solo/Ensemble pricing, international USD, VocalChoir discounts, boundary tests, baseAmount consistency |
| **Total** | | **46** | |

### Files Created / Modified

#### Backend (`apcs_service/`)

| File | Action | Purpose |
|------|--------|---------|
| `package.json` | MODIFIED | Added Jest devDependency + `npm test` script |
| `src/utils/invoiceUtils.js` | NEW | Extracted USD→IDR conversion logic with `USD_TO_IDR_RATE = 17200` constant |
| `src/utils/discountUtils.js` | NEW | Extracted VocalChoir ensemble discount calculation |
| `src/utils/__tests__/invoiceUtils.test.js` | NEW | 11 tests for invoice price conversion |
| `src/utils/__tests__/discountUtils.test.js` | NEW | 15 tests for discount tiers |
| `src/repositories/PaperRepository.js` | MODIFIED | Uses `invoiceUtils` instead of inline conversion |
| `src/controllers/PaperController.js` | MODIFIED | Uses `discountUtils` instead of inline discount logic |

#### Frontend (`apcs_website/`)

| File | Action | Purpose |
|------|--------|---------|
| `src/utils/priceProvider.test.js` | EXPANDED | Added 13 new tests (boundary, international ensemble, non-VocalChoir, baseAmount) |

#### Project Root

| File | Action | Purpose |
|------|--------|---------|
| `test-all.ps1` | NEW | PowerShell script to run all tests across both projects |
| `.git/hooks/pre-push` | NEW | Git hook that blocks push if any test fails |

### Key Design Decisions

1. **Extracted pure functions** — Invoice conversion and discount logic were extracted from `PaperRepository.js` and `PaperController.js` into standalone utility modules (`invoiceUtils.js`, `discountUtils.js`). This makes them testable without needing to mock Firebase, Axios, or Express.

2. **Single source of truth for USD rate** — The `USD_TO_IDR_RATE = 17200` constant in `invoiceUtils.js` is used by both the conversion logic and the invoice notes, preventing the mismatch bug (16,900 vs 17,200) that was caught in the previous audit.

3. **Git pre-push hook** — Automatically runs all 46 tests before every `git push`. Can be bypassed with `git push --no-verify` for emergency hotfixes.

---

## 🎨 Jury Dashboard & Login Page Redesign (APCS Scoring Platform)

**Date:** 2026-05-15
**Status:** ✅ Completed
**Design Source:** `docs/apcs-scoring-platform/` (high-fidelity prototype by design partner)

### What Was Built

A complete visual and architectural overhaul of the **Login** and **Jury Dashboard** pages to match the new APCS Scoring Platform prototype. Transitioned from a dark-themed Ant Design/MUI layout to a **light editorial design** with IBM Plex typography. The jury scoring flow was also restructured from inline table editing to a dedicated assessment form page.

### Design System Shift

| Aspect | Before | After |
|--------|--------|-------|
| Theme | Dark (`#121212`) | Light editorial (`#f7f6f3` paper) |
| Cards | `#1E1E1E` + gold border | `#ffffff` + subtle `#e3e1da` border |
| Accent | `#EBBC64` gold | `#15161a` ink with warm status colors |
| Typography | System fonts / MUI defaults | IBM Plex Sans + IBM Plex Mono |
| Components | MUI TextField, Ant Design Table/Tabs | Native HTML with custom CSS |
| Status | Gold text on dark | Amber pills (pending) / Green pills (assessed) |

### Files Created / Modified

#### Shared

| File | Action | Purpose |
|------|--------|---------|
| `public/index.html` | MODIFIED | Added Google Fonts import (IBM Plex Sans + Mono) |

#### Login Page (`Pages/Login/`)

| File | Action | Purpose |
|------|--------|---------|
| `Login.js` | REWRITTEN | Centered card layout, native HTML inputs, SVG icons. Removed all MUI dependencies. |
| `Login.css` | NEW | Light-theme design tokens, input groups, buttons, error banner, dividers |

#### Jury Dashboard (`Pages/JuryDashboard/`)

| File | Action | Purpose |
|------|--------|---------|
| `JuryDashboard.js` | REWRITTEN | Dashboard table view with stat cards, category tabs, search/filter, pagination. Routes to separate AssessmentForm. |
| `JuryDashboard.css` | NEW | Full design system — nav, stats, tabs, table, slider, modals, buttons, pills (~500 lines) |
| `Icons.js` | NEW | 18 SVG icon components matching the prototype's icon set |
| `ScoreSlider.js` | NEW | Hatched-fill drag slider with mouse drag + keyboard support (arrows, pgup/pgdn, home/end) |
| `AssessmentForm.js` | NEW | Dedicated scoring view — info strip, score input + slider, minus points, feedback/comments, action bar |

### Key Changes

1. **Login Page** — Centered 380px card with "A" logo block, email/password inputs with eye toggle, Google sign-in, error banner, footer. All auth logic (`signInWithEmail`, `signInWithGoogle`) preserved.

2. **Dashboard View** — Nav bar with brand + user info, 3 summary stat cards (Total/Pending/Assessed), category tabs with pending count badges, search + status filter bar, clean table with score column, pagination.

3. **Assessment Form (New Flow)** — Clicking "Assess →" or "Edit" navigates to a full-page scoring view instead of editing inline in the table row. Features:
   - Participant info strip with repertoire links (sheet music, video)
   - Score input (0–100) with quick-set chips (60/70/80/90/95) + hatched-fill drag slider
   - Minus points with ±buttons and presets (0/1/2/5)
   - Final score display with formula (`score − minus = final`)
   - Feedback textarea (with char counter) + optional comments
   - "Next participant →" button with pending queue position (e.g., "2 of 5 pending")
   - "Save assessment" → success modal → back to dashboard

4. **Score in Table** — Assessed registrants now show their score directly in the table (highlighted) for at-a-glance progress visibility.

5. **UI Refinements** — Persistent navbar across all views, formatted `videoDuration` (mm:ss) in table and assessment strip, and improved ensemble member list visibility.

### Status Logic (Pending vs Assessed)

Status is **per jury member** — based on whether the logged-in jury has a score document in `JuryScores2025` for that registrant:

- **Pending** = no `JuryScores2025` document for `(registrantId, juryUserId)` pair
- **Assessed** = document exists with a defined `score` value

Each jury member sees their own independent progress. See `docs/business_perspective.md` for the full schema.

### Business Logic Preserved

All existing data flows remain untouched:
- Firebase Auth (email + Google via `useAuth()`)
- Firestore queries (`Registrants2025`, `JuryScores2025`)
- Score saving (`setDoc` to `JuryScores2025`)
- Video loading (AWS S3 signed URLs via `apis.aws`)
- PDF viewing, Logout + redirect, Age category mapping

---

## 🎭 Premium Theater Seat Selection UI/UX Overhaul

**Date:** 2026-04-28
**Status:** ✅ Completed

### What Was Built
A complete visual and structural overhaul of the seat selection component (`CustomSeatPicker`) to provide a premium, immersive theater experience inspired by high-end ticketing platforms like demo.seats.io.

### Files Created / Modified
| File | Action | Purpose |
|---|---|---|
| `Pages/SelectSeat/CustomSeatPicker.js` | MODIFIED | Removed Ant Design dependencies in favor of pure HTML/MUI Tooltips. Implemented dynamic styling logic for selected and reserved seats. |
| `Pages/SelectSeat/CustomSeatPicker.css` | NEW | Standalone stylesheet containing the premium theater layout, CSS animations, and high-contrast state styling. |
| `Pages/TicketBooking/PublicTicketBookingPage.css` | MODIFIED | Cleaned up duplicated seat styles and enhanced the scrollable container layout. |

### Key Improvements
1. **Inverted Selection Contrast**: Selected seats now invert to a dark background (`#111`) with a brightly glowing border and text in their specific tier color (Gold, Silver, Bronze), ensuring extreme visibility.
2. **Reserved Seat Texturing**: Taken seats now display a universal diagonal striped gradient pattern with dimmed text, making them distinctly unavailable at a glance.
3. **Theater Metaphor**: Added a glowing "STAGE" anchor element, custom spacing, rounded square seat shapes, and a cascading pop-in animation on load.
4. **Universal Component**: By isolating the CSS to `CustomSeatPicker.css`, the new premium layout is automatically applied across the public booking flow, the select-seat token flow, and the admin dashboard.

---

## 🎫 Public Ticket Booking (Paper.id Integrated)

**Date:** 2026-04-27
**Status:** ✅ Implementation complete — pending manual setup & testing
**Route:** `/tickets`
**Event ID:** `APCS2026`

### What Was Built

A self-service, public-facing ticket booking flow for the APCS 2026 Gala Concert that replaces the manual admin process. Users complete the entire journey — venue selection → ticket tiers → seat picking → payment — without any admin intervention.

### Files Created / Modified

#### Backend (`apcs_service/src/`)

| File | Action | Purpose |
|---|---|---|
| `repositories/PublicTicketRepository.js` | NEW | Atomic seat locking via Firestore transaction, server-side price recalculation, Paper.id invoice creation, webhook payment handler |
| `services/PublicTicketService.js` | NEW | Thin service wrapper (same pattern as all other services) |
| `controllers/PublicTicketController.js` | NEW | 3 API endpoints + 2 transactional emails (seat-hold & payment confirmation) |
| `routes/PaymentRoute.js` | MODIFIED | +3 new routes (`GET /public-ticket/event-data`, `POST /public-ticket/booking`, `POST /public-ticket/webhook`) + 1 new import |

#### Frontend (`apcs_website/src/`)

| File | Action | Purpose |
|---|---|---|
| `Pages/TicketBooking/PublicTicketBookingPage.js` | NEW | 4-step booking page (Venue → Seats & Add-ons → Details → Pay). Features a modern, theater-style unified seat picker. |
| `Pages/TicketBooking/PublicTicketBookingPage.css` | NEW | APCS dark theme styles (`#0a0a0a` bg, `#EBBC64` gold accents) |
| `hooks/useTicketEventData.js` | NEW | Hook to fetch pricing/session data from backend |
| `apis/index.js` | MODIFIED | +`publicTicket.getEventData`, `publicTicket.createBooking` |
| `App.js` | MODIFIED | +`/tickets` public route |

### Key Design Decisions

1. **Fused, Theater-Style Selection** — Ticket tiers and quantities are implicitly derived from seat selections on the map. This consolidates steps and removes the friction of users having to pre-select ticket quantities before seeing seat availability.

2. **Seat selection before payment** — Users pick seats during checkout (Step 1), not after payment. This prevents the scenario where a user pays for "Presto" tier but their desired seat is taken by someone else before they can select it.

2. **Atomic Firestore transaction for locking** — Seats are only locked at the moment of "Pay Now", not during browsing. A Firestore transaction ensures that if two users race for the same seat, only one succeeds. The loser gets a clear error to re-select.

3. **30-minute lock TTL** — Locked seats expire after 30 minutes if payment is not completed. The deadline is communicated in both the Paper.id invoice notes and the seat-hold email.

4. **Separate webhook** — The new public booking webhook (`/public-ticket/webhook`) is separate from the existing competition registration webhook (`/payment/webhooks/paper-id`) to avoid coupling the two flows.

5. **Old flow preserved** — The existing admin flow (`SeatEvent.js`, `/select-seat` token flow) is completely untouched. Both systems coexist.

### Before Going Live

- [x] Seed `events/APCS2026` document in Firebase Console with real pricing
- [x] Seed `seatsAPCS2026` collection using admin `uploadFullSeatLayout`
- [x] Configure Paper.id webhook URL → `/api/v1/apcs/public-ticket/webhook`
- [x] ~~Set up lock cleanup job~~ — **Not needed.** Lazy expiry check built into the Firestore transaction itself: if a seat is `locked` but `lockedAt > 30 min ago`, the transaction treats it as available and reclaims it for the new user. The old booking is also automatically marked `expired`.
- [x] End-to-end test with `PAPER_ENV=development`
- [ ] Race condition test (two tabs, same seat, simultaneous Pay Now)

### Related Docs

- [Architecture & Data Structure](./architecture.md) — Firestore schemas, API contracts, flow diagrams


### Fixed
- **Paper.id Webhook Unified Router (`PaperController.handlePaperWebhook`)**: Because Paper.id only allows configuring a single webhook endpoint for an account, the controller now acts as a router. It dynamically checks if the incoming `invoiceNumber` belongs to the `publicBookings` collection first. If it does, it dynamically routes the payload to `PublicTicketService.handlePublicTicketWebhookPaid` to fulfill the public ticket booking. If not, it falls back to standard `Registrants2025` processing.
- **Seat Duplication Bug on Public Booking Page**: A recent schema migration updated the seat document ID generation to include the `venueId` prefix to prevent cross-venue collisions (e.g. `Venue_mvfyegwz-Presto-C1...`). Because the "Regenerate" function uses `batch.set` targeted at the new string ID, the older seats generated without the prefix were left orphaned in the database. A cleanup script was run to sweep and delete 1,872 duplicate orphaned seats, fixing the UI bug where "C1" appeared multiple times in the same row.
- **Seat Regeneration Safety**: Documented and verified that hitting "Regenerate Seats" on the admin dashboard intentionally preserves any seat that is `status !== 'available'`. It uses `batch.set` on the exact same document ID to safely overwrite the available seats with the updated layout without ever wiping out seats that customers have already booked or locked.

### Fixed & Enhanced (Aug 30, 2026)
- **Masterclass Settings & Booking Integration**: Created the `MasterclassSettings.js` admin page allowing staff to manage masterclass schedules. Integrated masterclass tickets into the `PublicTicketBookingPage.js` where public buyers can purchase them as simple quantities (without seat selection). For orchestra winners, they can now claim their complimentary masterclass tickets in the same flow.
- **Dynamic Quantity-based Add-on (`seat_selection_performer`)**: Transitioned the "Seat Selection Performer" add-on from a flat fee to a dynamic quantity-based calculation (`quantity * price`). The `PublicTicketBookingPage.js` and `PublicTicketRepository.js` were updated to handle this change correctly, enforcing a rule that the quantity of `seat_selection_performer` add-ons must be greater than or equal to the total performance seats selected.
- **Cart Summary Refactor & Multi-step Visibility**: Refactored the UI of `PublicTicketBookingPage.js` to render the `Order Summary` (cart) dynamically at the bottom of multiple steps (both Step 1 and Step 2). This ensures buyers see a real-time breakdown of ticket costs, add-on costs, and their total sum as they toggle options before checkout.
- **Always-Visible "Free Orchestra Seats" Step for Winners**: Changed the booking flow so that Step 2 ("Select Free Orchestra Seats") is always shown for eligible Winners. A conditional toggle now explicitly asks if they want to pay the add-on fee to manually select their orchestra seats. If 'No', the system auto-assigns seats; if 'Yes', it adds the add-on to their cart and displays the seat map for manual selection.
- **Admin Public Customers List Enhancements**: Upgraded `PublicCustomersList.js` with an `expandable` Ant Design table row. When expanded, admins can view comprehensive order details per buyer, including exact ticket quantities, add-on counts, masterclass complimentary tickets, and precise seat assignments (both performance and free orchestra seats).

### Fixed & Enhanced (Aug 31, 2026)
- **Orchestra Seat Quota Calculation**: Fixed an issue where the frontend incorrectly calculated the required number of complimentary orchestra seats (`F`). It was mistakenly basing the quota off the number of seats manually clicked on the performance map (`P`) instead of the actual number of performance tickets purchased. The `PublicTicketBookingPage.js` now aligns with the backend API by calculating `complimentaryCount` based on the sum of all purchased performance tickets.
- **Admin Manual Seat Assignment Modal (`No seat layout available`)**: Fixed a bug where the manual seat assignment modal in the Admin Dashboard (`PublicCustomersList.js`) failed to display the layout and showed "No seat layout available for this section." The issue was caused by a case mismatch: Firestore stores `areaType` capitalized (e.g., "Presto") while the layout sorting array expects lowercase. Normalizing `seat.areaType.toLowerCase()` correctly populates the layout array for the `CustomSeatPicker`.

### Fixed & Enhanced (Sep 02, 2026)
- **Multi-stage Jury Deadline Reminders (`JuryDeadlineReminder.js`)**: Upgraded the background cron job that sends jury scoring reminders. Previously, it only sent a single warning 24 hours before the deadline. The logic now cascades gracefully to dispatch emails exactly 1 week before, 3 days before, and 24 hours before the deadline. The `EmailTemplateService` was updated to dynamically reflect the `timeRemainingText` for each of these windows. The idempotency flag in Firestore was refactored to include the reminder window (`_1w`, `_3d`, `_24h`) to prevent duplicate email dispatches.

### Fixed & Enhanced (Sep 04, 2026)
- **Jury Management Dashboard (`JuryManagement.js`)**: Created a dedicated page to manage jury lists including Create, Edit, and Delete operations. Moved the "Add new jury" button from the main admin content page to this new centralized page. Implemented safety logic in `JuryRepository.js` to block deletion of any jury member who has already submitted scores in `JuryScores2025`.
- **Robust Jury Deletion**: Handled the edge case where a jury member was previously deleted directly from the Firebase Authentication console but their Firestore document remained. The deletion logic now catches the `auth/user-not-found` error and gracefully proceeds to clean up the orphaned Firestore document.
- **Robust Jury Reminders & Startup Execution (`JuryDeadlineReminder.js`)**: Fixed a critical infinite loop bug where the cron job crashed due to corrupted jury data (missing `uid`), which prevented the reminder sent flag from saving and caused duplicate emails. Wrapped the jury evaluation block in a `try-catch` and added explicit data checks so the loop safely skips corrupted accounts. Additionally, refactored the script to run immediately upon server startup instead of waiting 30 minutes for the first `setInterval` tick.
- **Jury Email Locale Fix**: Updated the date formatting in the deadline reminder email to use `en-GB` locale to properly format the date and time in English, preventing the appearance of the Indonesian word "pukul" in communications for international jury members.

### Fixed & Enhanced (Sep 12, 2026)
- **Comment Sheet CSV Export Adjustments (`ScoringRecap.js`, `csvVariableSafeUtil.js`)**:
  - **Award Column Suffix Removal**: Updated `formatCommentSheetAward` to strip any "Award" / "Awards" text (case-insensitive) from award outputs, returning clean tier names (e.g. `Gold`, `Silver`, `Diamond`, `Sapphire`, `Fail`) instead of `Gold Award` or `SILVER AWARD`.
  - **Jury-Specific Feedback Headers**: Updated the feedback headers in the Comment Sheet CSV export from generic `header_1`, `header_2` (or `feedback1`, `feedback2`) to jury-specific headers prefixed with `header_` followed by the jury name slug (e.g., `header_jin_yun`, `header_livia_schweizer`, `header_sara_heng`).
  - **Jury Slug Sanitization**: Added and exported `toJurySlug` which removes academic/professional honorifics (`Dr.`, `Prof.`, `Mr.`, `Ms.`, `Mrs.`), normalizes unicode diacritics/accents (`é`, `á`, etc.), and converts names to clean `snake_case`.
  - **Jest Unit Tests**: Added and updated comprehensive test suites in `csvVariableSafeUtil.test.js` validating award string cleaning and jury slug generation. All 203 unit tests passing.

### Documentation (Sep 05, 2026)
- **Codex Agent Guidance Clarification (`AGENTS.md`)**: Removed the temporary `CLAUDE.md` companion file after confirming Codex uses `AGENTS.md` as its native project instruction source. The root `AGENTS.md` remains the single active Codex rule file for this repository.

### Fixed (Sep 06, 2026)
- **Jury Deadline Reminder Completion Check (`JuryDeadlineReminder.js`)**: Fixed a false reminder bug where a fully scored jury could still receive a deadline email showing all assessments as pending if the `users.uid` field was stale or mismatched. The reminder job now counts scores using the Firestore user document ID as the canonical jury UID, with `users.uid` as a legacy fallback, and the jury flow docs were updated to document this safeguard.


### Audit & Documentation (Sep 06, 2026)
- **Ticketing integration audit:** Traced all eight Ticketing System pages, Public Customers, public checkout, winner assignments, Paper.id callbacks, expiry, and confirmation emails. Findings are recorded in `docs/TICKETING_AUDIT_2026-09-06.md`; application behavior was not changed.
- **Reproducible offline diagnostics:** Added `apcs_service/audit/public-ticket.audit.cjs`, which loads real repository/sweeper code with isolated in-memory dependencies. The audit run has 19 targeted cases: 3 controls pass and 16 safety assertions fail. Confirmed risks include releasing another buyer's seats during rollback, missing capacity protection, broken complimentary expiry, bypassed eligibility, invalid seat relationships, and payment/event/ownership handling. These are unresolved findings, not completed fixes.
- **Static verification:** 15 frontend files linted with 0 errors and 36 warnings; 10 backend files passed syntax checks. No browser, build, live database changes, invoices, or emails were used.
- **Corrected ticketing documentation:** Updated `SEAT_BOOKING_FLOW.md`, `TICKETING_SYSTEM_GUIDE.md`, and relevant sections of `architecture.md` to distinguish current behavior from intended guarantees, document competing seat ID formats, and identify incomplete masterclass/complimentary fulfillment. Allocation timing and repeat complimentary entitlement questions remain open.


### Ticketing Rule Clarifications (Sep 06, 2026 — audit follow-up)
- Recorded owner-confirmed rules: admin seat assignment from Seat Occupancy for tickets without seat selection; one extra complimentary ticket per winner per orchestra session; reserved orchestra rows for winners' complimentary tickets. These requirements are not yet implemented.
- Updated both ticketing guides, architecture notes, and audit open questions; added the root domain glossary. Remaining questions will be asked in ordinary chat and will wait for explicit answers without timeout-based assumptions.

- **Reserved-row confinement confirmed:** All complimentary orchestra tickets must stay within reserved rows, whether selected by the customer or assigned by an admin in Seat Occupancy. Updated the glossary, both ticketing guides, architecture notes, and audit open questions; implementation remains pending.

- **Ensemble entitlement confirmed:** An ensemble follows the same rule as one winning performance: one extra complimentary orchestra ticket per session, not one per member. Updated domain terms, both ticketing guides, architecture notes, and the audit; no application behavior changed.

- **Paid-only admin assignment confirmed:** Seat Occupancy may assign seats only after payment is confirmed; pending, expired, and failed bookings cannot be assigned. Updated domain terms, both ticketing guides, architecture notes, and audit questions. This is a documented requirement, not an implemented fix.

- **Retry entitlement confirmed:** An unpaid booking that expires does not consume the winning performance’s extra complimentary orchestra ticket; it can be claimed on retry, subject to current quota/capacity. Updated glossary, guides, architecture notes, and audit questions. Documentation only; implementation remains pending.
- **Masterclass assignment confirmed:** Complimentary Masterclass passes earned from Presto tickets are assigned to a specific Masterclass session later by an admin; customers do not select that session during ticket checkout. Updated glossary, both ticketing guides, architecture notes, and audit questions. Documentation only; implementation remains pending.
- **Paid Masterclass session confirmed:** Paid Masterclass tickets remain attached to the session selected by the customer; only complimentary passes are assigned later by an admin. Updated glossary, both ticketing guides, architecture notes, and audit questions. Documentation only; implementation remains pending.
- **Masterclass assignment granularity confirmed:** All complimentary Masterclass passes from one booking must be assigned to the same Masterclass session. This rule will govern the new admin assignment section.
- **Masterclass capacity clarified:** Masterclass sessions have no attendee limit for now. Removed capacity as an open business decision; complimentary pass assignment by admins remains to be implemented.
- **Masterclass documentation consistency:** Clarified the architecture and audit that paid passes remain tied to the customer-selected session while free passes are assigned later by admins; no attendee limit applies for now.
- **Masterclass Assignments admin section:** Added dashboard menu key `25` and `MasterclassAssignments.js`. It lists paid bookings with `freeMasterclassCount`, lets staff assign every complimentary pass from one booking to one configured Masterclass session, verifies paid status and pass count in a Firestore transaction, and stores `masterclassAssignment` on the booking. Paid Masterclass tickets remain customer-session based; no attendee limit is enforced.

### Checkout Failure Repair (Sep 07, 2026)

- Replaced unconditional checkout rollback with a saved-booking transaction. Rejected transactions/validation failures no longer release other customers' seats or subtract unclaimed quota. Cleanup releases only this booking's current locks in its stored event and refunds its recorded quota once.
- Added retained terminal `failed` bookings with failure time, cleanup/quota status, and invoice-cancellation outcome. Missing quota configuration is flagged for reconciliation. Known invoice IDs survive invoice/save errors; cancellation occurs outside Firestore transactions. Unknown/failed cancellation is not presented as confirmed cancellation. Database cleanup errors are logged with booking IDs and preserve the original checkout error; automatic recovery remains deferred.
- Moved eligibility reads inside the callback error boundary and caught rejected invoice promises. Failed bookings are blocked by shared public payment fulfillment and the Public Customers Mark Paid transaction/action. Administration shows failed status and reconciliation information. Public waiting pages stop polling on failed status and explain payment follow-up without claiming the invoice was canceled.
- Added 17 offline regression cases, including Paper response-error ID preservation and stale admin Mark Paid. Full offline diagnostic: **36 tests, 23 passed, 13 deferred failures**. All three original batch failures are repaired and original controls remain passing. Backend syntax and frontend lint checks passed (0 errors, 3 existing warnings); no browser/start/build/deployment/live data changes.
- Updated both ticketing guides, architecture, and audit, including manual UI verification guidance. Self-review: standards and approved scope checked; removed rollback references swept; imports and all changed JSX branches reviewed. Existing payment/expiry races, security hardening, and broader capacity/entitlement repairs remain open.

### Ticketing AI Handover (Sep 07, 2026)

- Added [TICKETING_HANDOVER_2026-09-07.md](TICKETING_HANDOVER_2026-09-07.md) with confirmed business decisions, implemented changes and limits, all 13 remaining diagnostic failures, additional review findings, suggested repair batches, open questions, test commands, nested Git/uncommitted-state precautions, and a receiving-AI prompt.
- Cross-checked the handover against current source, repository status, audit, and progress. Corrected the audit's historical waiting-page cancellation statement to reflect the completed wording fix. Documentation only; no application changes or fresh runtime-readiness claim.

### Owner Review of Ticketing Handover

- Recorded confirmed requirements: display seats awaiting assignment, use booking-ID/manual entry verification, treat whitelisted users as ticketing administrators, and communicate later Masterclass assignments by email.
- Preserved the owner's original handover answers and distinguished unresolved winner-authorization, payment/expiry, and paid Masterclass add-on allocation questions from confirmed decisions. Updated both ticketing guides; no implementation or test-result changes.


### Ticketing Handover Decisions Finalized (Sep 07, 2026)

- Preserved the owner's original handover answers and replaced provisional interpretations with confirmed rules: hold seats until Paper.id confirms payment or successful cancellation even beyond 30 minutes; public buyers enter email, winners default to an editable registrant email; retain winner name selection without email verification while enforcing backend eligibility and entitlement limits.
- Clarified that admins assign paid Masterclass add-on passes together with complimentary passes from one booking to one session after payment and email the buyer. Standalone paid Masterclass tickets keep the customer-selected session. This supersedes earlier broad statements that only complimentary passes are admin-assigned.
- Flagged the current checkout-failure helper's release-before-cancellation order as a required follow-up alongside timer/sweeper/lazy expiry and payment handling. The earlier ownership/idempotency/callback repairs remain completed; provider-confirmed holds, paid add-on assignment, and assignment emails are not implemented.
- Aligned the handover, both ticketing guides, architecture, audit, and domain glossary; refreshed the portable handover copy. Retained historical log entries and the previous diagnostic baseline of **36 tests: 23 passed, 13 failed**. Tests were not rerun for this documentation-only update.
- Documentation self-review covered confirmed versus implemented behavior, obsolete open-question wording, original-answer preservation, links, and copy consistency. No application code, browser/start/build, deployment, or customer-data changes.

### Provider-Confirmed Ticket Lifecycle Repair (Sep 07, 2026)

- Replaced local-timeout inventory release with a shared cancellation-first lifecycle for checkout failure, per-booking expiry, and the restart sweeper. Seats and complimentary quota are released only after Paper.id cancellation returns a successful result; failed or unknown outcomes remain locked for reconciliation.
- Removed lazy expired-lock takeover and client-facing lazy availability release. Public payment fulfillment now uses the booking's saved event and a read-before-write transaction to validate the amount and lock ownership; late callbacks for still-held pending bookings can complete, while failed bookings remain reconciliation-only.
- Updated customer invoice/hold-email wording and the ticketing guides/architecture. Offline audit now has **37 tests: 31 passed, 6 deferred failures**; no browser, deployment, live data, or provider call was performed.

### Ticketing Checkout Validation and Capacity Repair (Sep 07, 2026)

- Completed the six remaining reproduced checkout-audit repairs without changing the normal paid booking flow: server-side public sale-window enforcement; same-event winner and assigned-session validation; configured tier-capacity reservation for unselected seated tickets; strict ticket quantity/physical-seat uniqueness validation; paid-seat product/slot/tier validation; and complimentary orchestra-slot/reserved-row validation.
- The capacity check derives limits from the event venue `seatConfig` and counts active `publicBookings` by event/venue/date/session (or event/orchestra session for complimentary capacity). Added the required composite index definitions to `apcs_web/firestore.indexes.json`; deployment remains an explicit release step.
- Updated `SEAT_BOOKING_FLOW.md`, `TICKETING_SYSTEM_GUIDE.md`, `architecture.md`, `TICKETING_AUDIT_2026-09-06.md`, and the handover so historical failures are not presented as open. Current offline verification: **40 tests passed, 0 failed**, plus syntax checks for the changed backend modules. No browser, start/build, deployment, live database, customer-data change, provider call, or email send was performed.
- Remaining documented work is intentionally separate from these reproduced defects: Paper.id callback/authentication verification, backend admin authorization, cancellation reconciliation/retry, durable once-per-performance winner claims, configuration/seat-ID migration, and assignment/email completion.

### Ticketing Public Booking and Public Customers Safety Repair (Sep 07, 2026)

- Fixed public Orchestra purchases so the selected session is submitted as the paid venue/date/time, while `orchestraSessionId` is reserved for a winner's complimentary claim. Reserved Orchestra rows are disabled in the public paid-seat map and rejected again by checkout, so bypassing the UI cannot grant paid access to winner rows.
- Reset ticket quantities, add-ons, paid/free selections, and seat layouts when buyer type, winner, or session changes. The winner benefit message now reports purchased tickets rather than only manually clicked seats.
- Removed Public Customers' client-side 30-minute lock expiry. Paid-seat assignment now rechecks the persisted paid booking, event, current selected-seat ownership, candidate seat availability, venue/session/tier, and per-tier quantity inside its transaction. Manual Mark Paid now permits only a pending booking whose explicit seats remain locked by that booking. Delete is limited to terminal records whose confirmed cleanup has already released seats and quota; it no longer performs unsafe client-side inventory cleanup.
- Normalized `master_class` and `masterclass` handling in paid-seat assignment calculations. Added regressions for paid attempts to select Orchestra reserved rows and manual Mark Paid attempting to take another booking's lock. Current offline verification target is **42 tests, 0 failures**; frontend lint has 0 errors and 5 pre-existing warnings. No browser, start/build, deployment, live database, customer-data change, provider call, or email send was performed.

### Ticketing Launch-Readiness Review and Approved Handoff (Sep 08, 2026)

- Rechecked the nine Ticketing System menu connections, public checkout, Public Customers, payment callbacks, expiry, and setup/fulfillment dependencies. Reran the existing offline diagnostics: **42 tests passed, 0 failed**.
- Additional in-memory probes reproduced five uncovered failures: two paid bookings for alias documents representing the same physical chair; seated-capacity bypass through a client Masterclass flag; unselected paid Orchestra demand accepted against exclusively reserved-row capacity; repeat personal winner bonus after a paid purchase; and local waiting-page expiry stopping payment polling without provider confirmation. These probes are not yet permanent regression tests, and no fixes were made in this review.
- The owner confirmed a **fresh test event** and **500 concurrent buyers**, reviewed the proposed launch-readiness plan, and approved saving it for another task/model.
- Added [TICKETING_LAUNCH_READINESS_PLAN_2026-09-08.md](TICKETING_LAUNCH_READINESS_PLAN_2026-09-08.md), preserving the approved plan and adding current evidence, source references, known verification limits, workspace precautions, suggested skills, and a starter prompt. Linked it from both ticketing guides.
- Documentation-only handoff; implementation remains pending. No application edits, browser/start/build, deployment, live database mutation, payment, or email send occurred. Historical repairs and unrelated working changes are preserved.

### Ticketing Launch-Hardening Foundation (Sep 08, 2026)

- Added canonical public-seat ownership records keyed by event, venue, session, row, and number, preventing a legacy and canonical seat document for the same chair from both being sold.
- Added transactional paid-pool capacity records and winner personal-claim records. Paid Orchestra capacity now excludes complimentary reserved rows; the personal winner benefit is once per event/winning performance/Orchestra session, while each purchased ticket's benefit remains available. Confirmed unpaid cancellation releases only the booking's active reservation/claim.
- Made public checkout fail closed if active-event or sale-eligibility settings cannot be read. The backend derives session type from the event catalogue, rejects forged Masterclass/Orchestra flags and unknown add-ons, persists the Paper.id payment URL, and supports idempotent checkout retry.
- The public flow now removes special sessions from ordinary competition choices, ignores stale seat-fetch responses, sends a checkout idempotency key, and restores a public payment link/status from a direct waiting-page URL. The local countdown no longer declares payment expired without backend confirmation.
- Added six focused offline regression checks. Current offline diagnostic: **48 passed, 0 failed**. Backend syntax checks and frontend ESLint completed with no new lint errors (four existing warnings). No browser, deployment, live database, Paper.id call, email send, emulator run, or 500-buyer rehearsal was performed.

### Ticketing Fulfillment Follow-up (Sep 08, 2026)

- Extended Masterclass Assignments to allocate `allegro_masterclass` paid add-on passes together with complimentary passes from the same paid booking, persisting the combined total and component counts under one session assignment.
- Corrected Seat Occupancy so old local locks remain unavailable until the provider-confirmed backend lifecycle releases them; removed duplicate Orchestra/competition rows.


### Ticketing Implementation Re-review and Second AI Handover (Sep 08, 2026)

- Reviewed the updated working tree against the approved launch plan across setup menus, public purchase/payment, staff assignment, inventory writers, and recovery. Retained the owner's decision to use Invoice Paid as the normal fulfillment signal; Payment In dashboard investigation is separate from required callback verification/recovery.
- Existing offline suite: **49 passed, 0 failed** (supersedes the earlier 48-test count). Added `apcs_service/audit/ticketing-followup.audit.cjs` with nine expected-safety assertions, all currently failing: staff/public double allocation, occupied legacy aliases, duplicate failed-booking cleanup refunds, repeat winner seat selection, quota-capped purchase, excess complimentary selection, changed-cart replay, canceled-invoice replay, and mismatched provider invoice identity. The cleanup probe measured another pending order's paid capacity 1 → 0 and complimentary count 2 → 0.
- Added [TICKETING_IMPLEMENTATION_REVIEW_HANDOVER_2026-09-08.md](TICKETING_IMPLEMENTATION_REVIEW_HANDOVER_2026-09-08.md) with separate Standards/Spec findings, source references, repair acceptance criteria, all menu statuses, verification limits, suggested skills, and a starter prompt. Updated both ticketing guides and architecture to correct stale implementation claims and document the existing `ticketCheckoutKeys` collection. Linked the historical plan to the latest review without rewriting its original scope.
- Backend syntax checks passed; the five reviewed frontend pages had **0 ESLint errors and 7 warnings**. The diagnostic assertions expose open defects and intentionally fail; no application repair was made. Independent review agents could not run due to account usage limits; review continued locally.
- Documentation/test self-review covered standards, requested scope, source references, stale claims, fixture boundaries, and link consistency. No browser/start/build, emulator/load rehearsal, deployment, live data mutation, Paper payment/cancellation, or email send occurred. D-day readiness remains unverified and blocked by the documented defects.

### Ticketing Re-review Blocker Repairs (Sep 08, 2026)

- Repaired all nine deterministic failures from `TICKETING_IMPLEMENTATION_REVIEW_HANDOVER_2026-09-08.md`: canonical ownership now covers public checkout, Public Customers assignment/Mark Paid, and legacy token-seat reservation; existing physical aliases are rejected; duplicate failed-booking cleanup does not issue/release twice; winner benefits are quota/reserved-capacity capped; complimentary selected seats require the add-on and exact entitlement; checkout keys are cart-bound and terminal-safe; and paid fulfillment matches the stored Paper invoice ID.
- Added active winner-claim session IDs to the existing eligible-winners response so the public flow previews the same capped allowance as checkout. The browser keeps a matching checkout attempt key in session storage across a reload and rotates it when the cart changes.
- Verification: `node --test --test-reporter=spec apcs_service/audit/public-ticket.audit.cjs apcs_service/audit/checkout-failure-boundaries.audit.cjs apcs_service/audit/ticketing-followup.audit.cjs` → **58 passed, 0 failed**. `node --check` passed for all changed backend repositories. Targeted frontend ESLint had **0 errors, 5 existing warnings**. No browser/start/build, emulator, deployment, live Firestore mutation, Paper staging call, or email send was performed.
- Remaining launch blockers are deliberately retained: verified Paper callback authentication/cancellation/recovery, backend whitelist enforcement, configuration protection/migration, durable assignment/confirmation email delivery, Firestore emulator contention tests, the fresh-event 500-buyer rehearsal, and owner-run UI/entry acceptance.
## 2026-09-23 — Video duration visibility in scoring and performer sessions

- Show each registrant's `videoDuration` in Scoring Recap and on performer assignment cards.
- Show the sum of known assigned video durations beside each session's scheduled length, with an overrun warning and an unknown-duration count. The warning does not block assignment saves.

## 2026-09-23 — Public and eligible-winner Paper.id staging payment rehearsal

- Reproduced that a flat production-style Invoice Paid callback with `invoice.amount` failed public-booking fulfillment, which previously read only staging `invoice.total_amount`. The shared paid transaction now accepts either total field and rejects mismatched or conflicting totals. Both callback routes already normalize nested staging and flat production envelopes.
- Offline regression covered public and eligible-winner checkout contacts, staging and production amount forms, and conflicting totals. The complete audit suite passed: **101 tests, 0 failures**; backend syntax checks and `git diff --check` passed. The running local `node index.js` process was started before the production-form edit, so it has not yet loaded that change.
- Through the existing local API, created public booking `qFEQMmLi4KishjZqS52H` / staging invoice `f98277b4-5e9e-4c34-b33b-d02a8aeed08e` and eligible-winner booking `skBtP0yODkFYO33VUOVQ` / staging invoice `37e132fd-af4a-4327-a1b5-9c3702f3486f`, each for one Rp729,000 Presto ticket. Both requests supplied only the owner's designated test email and phone; the saved bookings retain those values. Paper.id returned staging payment links and each invoice number matched its booking ID.
- The owner completed both staging payments in their browser. Real Invoice Paid callbacks marked both Firestore bookings `PAID`, with invoice ID, number and Rp729,000 `total_amount` matching the saved records, and both show `emailSent: true`. The local booking-status endpoint also returned `PAID` for both. This proves the nested staging callback path for these records; the flat production callback remains offline-tested only. The email flag records a successful application send, not inbox delivery proof. Paper.id's invoice-detail `customer` metadata showed staging `paper.id` contact fields rather than the exact request contact, so its internal delivery recipient was not independently confirmed. No browser agent, real production payment, deployment, or production callback was used.
- These paid test bookings remain in the shared APCS Firestore project and are linked to a real eligible winning performance. Do not delete or release them through an unpaid-inventory shortcut; reconcile them explicitly before using paid winner attendance or reports as customer totals. Restart the existing backend through the owner's normal process before expecting the new production `invoice.amount` branch to run locally.
## 2026-09-24 — Branded orchestra assignment email

- Routed the orchestra assignment email through the shared APCS email layout so it includes the logo header and copyright footer used by ticket confirmation emails. The booking, session, and attendance details remain in the email.
- Added an offline regression assertion for the full HTML document, shared wrapper, logo, and copyright footer. The complete backend audit passed **105/105**; syntax and diff checks passed. No live email or browser verification was performed.

## 2026-09-24 — English-only ticketing copy

- Removed inline English/Indonesian copy from the public ticket checkout, manual payment acknowledgement, orchestra settings and assignments, Public Customers details, Seat Occupancy guidance, and orchestra assignment and payment-confirmation email details. The booking and attendance rules are unchanged.
- Added an English-only user-facing copy rule to the root `AGENTS.md`. Future translations should use a proper language-selection feature instead of slash-separated or stacked bilingual text.
- Verification: all **105 backend audits passed**; focused frontend ESLint reported **0 errors and 3 existing warnings**; backend syntax checks and diff checks passed. The touched ticketing UI and email files were swept for Indonesian copy. Browser appearance and actual email delivery remain for owner verification under the project browser restriction.
## 2026-09-24 — Repertoire title backfill in Registrant Dashboard

- Added a dashboard filter for registrants with missing or present `repertoireTitle`, treating absent, empty, and whitespace-only values as missing.
- Added an Add/Edit action beside each repertoire title. Saving updates only the top-level `repertoireTitle` field in the existing registrant document, without rewriting performer, payment, or other registration data.
- Manual browser verification remains with the project owner under the repository UI verification restriction.

## 2026-09-26 — Competition planning repair

- Added the [repair implementation plan](COMPETITION_SESSION_PLANNING_IMPLEMENTATION_2026-09-26.md). Staff can create private venue/date groups without times, edit group times and performer order, preview the complete timetable, publish atomically, generate seats separately, and verify inventory before competition sales.
- The event schedule state is authoritative for new planning events. Draft and published competition sessions are closed in public discovery, seat listing and checkout; legacy events without this state retain existing behavior. Publication preserves unrelated venue slots, rejects stale revisions, invalid membership and prior ticket activity, and protects old assignment writes. Firestore rules protect planning state and published schedule projections from direct browser edits.
- Existing APCS2026 shared Firestore records include paid staging bookings; this change does not migrate or delete them. Planning activation refuses events with existing sessions, assignments, inventory or bookings pending explicit reconciliation.
- Focused offline tests cover draft editing, stale publication, projection, readiness, and public sale gating. Browser, Firestore emulator/rules deployment, live Firestore, Paper.id, and real payment flows remain unverified.
- Owner UI and payment checks are listed in the [manual walkthrough](COMPETITION_SESSION_PLANNING_WALKTHROUGH_2026-09-26.md).

## 2026-09-26 — APCS2026 dummy ticketing reset for planning

- The owner confirmed all APCS2026 ticketing records were dummy/testing data and chose a reset so staff can regroup and retime every competition session. Read-only live inventory found nine competition times, 3,833 numbered seats, one assignment document, two capacity records, three seat ownership records, four checkout keys, one winner claim, one orchestra assignment, and four terminal public bookings (two paid staging, one failed, one expired). There were no pending bookings. The expired staging invoice's saved cancellation status was `failed`.
- A fixed-event reset script backed up all affected documents to the private Git-ignored `apcs_service/.local/backups/apcs2026-ticketing-reset-2026-09-26.json.gz`. It removed the nine competition times, assignment document, all 3,833 seats and event-linked tracking records. It preserved registrants, scoring, venue layouts, prices and orchestra definitions. The four terminal bookings were marked `archived_test` as callback tombstones rather than deleted; Public Customers hides them from its active list.
- Independent live readback: APCS2026 event and plan parent are `draft`, revision 0; no venue times, assignment document, seats, capacity, ownership, checkout keys, claims or orchestra assignments remain. All four public bookings are `archived_test`. Local code rejects archived bookings in payment fulfillment and both Paper callback routes ignore them; these protections require deployment to affect the running service.
- This reset changed Firestore data only. New backend/frontend code and Firestore rules have **not** been deployed. Run the [owner walkthrough](COMPETITION_SESSION_PLANNING_WALKTHROUGH_2026-09-26.md) after the normal release process; browser UX, live rule evaluation and provider callback behavior remain unverified.

## 2026-09-26 — Unified competition planning assignment board

- The owner chose the existing Admin Page assignment board as the staff planning workspace because it shows performer names, repertoire, video duration, drag and drop, swaps, search, overview and export. The separate Competition Planning menu/page was removed. For planning events, the board shows stable draft groups with known venue/date and optional time; legacy events continue to use configured sessions and their previous assignment save path.
- A clean event with no competition sessions can start its draft from the same board. The server refuses this transition if prior sessions, assignments or ticket activity exist; APCS2026 is already draft.
- Added an authenticated, revision-checked `saveDraft` operation that replaces the complete board in one Firestore transaction. A cross-group performer move, reorder, group edit or deletion is saved together. Unsaved changes prevent preview and publication. All groups require final times before the existing atomic publication; seat generation and readiness actions now live on the board.
- Performer Sessions displays planning-event times read-only. Its direct schedule and seat-generation controls are hidden for those events, while the Firestore rule and backend buyer gate continue to protect published data. APCS2026 remains draft; this UI change did not write new live event data.
- Updated the [board implementation plan](COMPETITION_PLANNING_BOARD_IMPLEMENTATION_2026-09-26.md), [walkthrough](COMPETITION_SESSION_PLANNING_WALKTHROUGH_2026-09-26.md), architecture and ticketing guides. The full local audit suite passed 116/116; targeted frontend ESLint reported zero errors and three pre-existing warnings. UI browser acceptance, deployed rules and service behavior remain unverified.

## 2026-09-26 — Admin Page planning authentication repair

- The owner reported that opening Admin Page sent `GET /competition-planning/APCS2026` without a Firebase ID token, received HTTP `401`, and was redirected to login by the shared HTTP interceptor. The Ant Design Spin-tip and duplicate menu-key warnings were separate and did not cause the redirect. Firestore rules were not on the failing request path.
- Planning read/write calls now attach the signed-in user's current Firebase ID token per request. The protected legacy assignment Save call had the same missing-token defect and is fixed on the same path. The HTTP GET and DELETE wrappers now forward per-request options, including auth headers. If no Firebase user is present, the API fails locally without issuing a request that would trigger a `401` redirect.
- Removed the bare Spin-tip warning and assigned Video Penalty Settings its own menu key (`27`), leaving Orchestra Assignments at `25`. Focused frontend tests reproduced the missing planning and legacy-save headers before their fixes and now pass 7/7. Targeted ESLint reports zero errors and two existing warnings in the API module; `git diff --check` is clean. This is local code verification; the owner will verify browser behavior manually.

## 2026-10-10 — Local registrant Gmail search helper

- Created a private, reusable Python helper and Finder launcher beside the 63-address local instrument report. One Gmail inbox query matches sender or recipient across all addresses in Google Chrome, with account selection, all-mail and dry-run options.
- Documented usage in [Local registrant email search](LOCAL_REGISTRANT_EMAIL_SEARCH.md). Offline checks confirmed all 63 addresses are represented and query URL encoding round-trips; browser results remain for owner verification. No mailbox or database records were changed.

## 2026-10-10 — Registrant incoming-message date export

- Added a private Google Apps Script beside the local 63-address instrument report. It exports exact matching incoming inbox sender addresses and message dates in WIB to a new private spreadsheet for Excel download and manual team review. No attendance classification or message-body extraction.
- Added setup/run instructions and updated [local email search documentation](LOCAL_REGISTRANT_EMAIL_SEARCH.md). Mocked checks passed for pagination, filtering, duplicate suppression, dates, no-match rows, timeout and report writing. Gmail authorization/execution and the downloaded Excel file require owner verification. No live mailbox/database changes, commits or pushes were performed.

## 2026-10-10 — Attendance export corrected to include names and evidence

- Added a replacement private Apps Script generating exactly five columns: registrant name, email, attendance candidate status, reply evidence and date. Summary covers all 63 email addresses, joining linked performers for shared contacts; detail retains incoming replies for review.
- Explicit first-person English attendance/performance commitments are recognized conservatively; conflicting, conditional and ambiguous signals are flagged. All historical inbox messages remain in scope, requiring team review of event context. No external AI, sending or mailbox mutation.
- Updated [local email export documentation](LOCAL_REGISTRANT_EMAIL_SEARCH.md) and private run instructions. Offline mock checks passed for classifications, quote stripping, evidence fidelity, names, five-column output, filtering and timeout; live export remains for the owner to run.
