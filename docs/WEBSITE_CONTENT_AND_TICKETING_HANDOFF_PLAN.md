# APCS website content and ticketing handoff plan

Revised 6 December 2026 · Client handoff target Friday, 26 February 2027 · Contract ends Sunday, 28 February 2027

The client can edit and publish the APCS public site in English and Indonesian, then set up and operate the next ticketed event from the Admin Dashboard. APCS2027 exercises the competition flow. A Gala-style pilot exercises public general admission. One event can accept new purchases at a time.

## Scope for February

Keep the current public layouts, routes, Admin Dashboard, Firebase project and ticketing workflows. Add page-specific forms for content the client needs to edit and put event setup inside existing ticket settings. Reuse the existing authorization, media feeds, checkout, payment, customer reporting and redemption paths wherever they meet the requirement. Scope data changes to the new editable content and event settings. Treat a page builder, dashboard redesign, payment-provider change and bulk historical migration as work outside the February handoff.

## What the Admin Dashboard already controls

- System Settings already edits the homepage popup, the registration availability and closed notice, and the current event ID. Home sponsors and gallery media have data feeds. Achievers reads Firestore with bundled fallback content. Profile copy, images, links and list configuration still use a mix of source files, translations and external feeds.
- Ticketing already has Venue Settings, Ticket Settings, competition session planning, Seat Occupancy, Public Customers, Ticket Redemption, Orchestra Settings and Orchestra Assignments. Event records already hold much of the setup. Public checkout and the sale eligibility schedule still depend on global settings, and Ticket Settings contains APCS2026 fallbacks. A new event needs validated setup and an explicit sales changeover.
- The [content and ticketing inventory](WEBSITE_CONTENT_AND_TICKETING_INVENTORY.md) records current sources, admin controls and gaps. Verify it against the deployed site with the owner, including existing hidden pages, external embeds and linked policy documents.

## Company profile and public website

| Target delivery date | Page | Client controls and acceptance |
| --- | --- | --- |
| 18 Dec 2026 | All pages | Inventory every route and section, identifying each field's source, current English and Indonesian values, and any existing feed or editor. Record the fields the client can change and the source of truth for each. |
| 8 Jan 2027 | Shared header, footer and media | Edit branding and logos, navigation labels, order and visibility, social links, contact details, legal links and site metadata. Upload and replace assets with alt text using the existing media setup. |
| 8 Jan 2027 | Landing `/` | Manage the existing landing artwork where rendered and preserve the loading screen's automatic redirect to Home. |
| 8 Jan 2027 | Home `/home` | Edit hero copy and images, calls to action, featured events, announcements, sponsor logos/order/links and displayed jury or highlights. Reuse the existing popup control and sponsor feed where applicable. |
| 15 Jan 2027 | About `/about` | Edit the organisation story, headings, body copy, images, guest artists, notable jurists and contact calls to action. An editor can add, reorder or hide an entry. |
| 15 Jan 2027 | Contact Us `/contactUs` | Update public contact details, imagery, WhatsApp and social links, form instructions and confirmation copy. Verify a test enquiry still reaches the existing admin inbox. |
| 22 Jan 2027 | Gallery `/gallery` | Manage albums by event or year, cover images, photo/video links, captions, ordering and visibility. Connect existing media to the matching album. |
| 22 Jan 2027 | Achievers `/achievers` | Edit page text and public profiles, photos, videos and display order by event or year. Reuse the existing public Achievers data where suitable. Official awards and jury data follow their existing workflow. |
| 22 Jan 2027 | Registration `/register` and waiting payment | Edit headings, instructions, deadlines, linked rules or policy copy and payment help. Reuse the existing open/closed control and keep displayed totals tied to the actual registration. |
| 22 Jan 2027 | Remaining live screens and linked documents | Include published policy documents and public login/help copy found in the inventory. Verify Podcast availability in December and keep the existing visibility for the February handoff. |

Build these editors into the existing Admin Dashboard under **Website Content**. Use forms matching the existing page layouts, with simple list controls for adding, ordering and hiding entries. Reuse the current page renderer for preview. Let the editor update both languages, publish changes and restore the previous published version. Keep the current content available as a fallback as each editor rolls out. Verify that public pages read the published content, admin writes require authorization, and both languages render correctly on desktop and mobile.

## Reusable event ticketing

| Target delivery date | Admin area | Work and acceptance |
| --- | --- | --- |
| 18 Dec 2026 | Existing ticketing and data | Trace the event identifier through eligibility, checkout, payment, expiry and cancellation, reporting, seating, emails and redemption. Confirm how much of the existing public checkout Gala can reuse. Agree the pilot capacity, expected launch traffic and payment setup. |
| 29 Jan 2027 | Event setup in existing settings | Add draft setup using two presets, competition and general admission. Copy approved configuration such as branding, tier names and venue blueprints. Each new event starts with a clean inventory and booking history. Validate event-specific sales dates, eligibility, prices, capacities, venue and buyer copy. |
| 5 Feb 2027 | APCS2027 competition and sales changeover | Reuse session planning, winner/public eligibility, numbered seating, staff seat assignment and orchestra flows. Add the readiness check and open/pause/switch controls around the existing public ticket link. A stale cart must refresh after a changeover. Existing bookings keep their original event for payments, confirmations, exports and redemption. |
| 12 Feb 2027 | Gala general admission | Use the existing checkout steps, configured with date, venue, price, ticket quantity and an admission cap. For this event type, skip performer and chair selection. Enforce available capacity during holds and purchases. Reuse Paper.id and manual bank transfer, with existing reporting and redemption paths adapted for Gala admission. Existing orchestra capacity policies stay in effect for orchestra sales. |
| 19 Feb 2027 | Rehearsal and fixes | Rehearse both presets in a test environment. Check that last-ticket or last-seat contention, duplicate checkout and payment notifications, delayed payments after changeover, totals, email and redemption behave correctly. Run load checks against the agreed launch volume. Provide the manual browser walkthrough for the owner. |
| 26 Feb 2027 | Client handoff and contingency | Use the client's account to rehearse publishing, event setup and changeover, test purchase and redemption, exports and recovery. Deliver guides, verify account access and use the final days for fixes that affect sign-off. |

Keep the existing single sales entry point and enforce one selling event on the server, including during checkout. Store each event's eligibility and sale schedule with its event configuration. Preserve compatibility for existing event records and keep prior events accessible for servicing and reporting. Use booking-time details for prices, venue and admission even when the client updates an event. Review any legacy booking with missing event data before changing its association.

Expose the event-specific text in existing ticket pages and email templates, including availability messages, event details, instructions, terms and help links. Show prices, seat counts, booking status and admission from validated transaction data. Preserve existing Paper.id invoice verification, manual payment verification, idempotency, seat ownership and audit history.

## Jury administration for the client

| Target delivery date | Existing admin area | Client acceptance |
| --- | --- | --- |
| 19 Feb 2027 | Scoring Management → Jury Management | Create a test jury account for APCS2027, assign its competition category and confirm the account can sign in. Show the client how to correct the event or category assignment. |
| 19 Feb 2027 | Scoring Management → Jury Deadlines | Add or change a deadline for the test category, save it, and confirm how the deadline affects scoring access. |
| 19 Feb 2027 | Scoring Management → Scoring Recap | Have the jury account save a test assessment, then use the client admin account to find that jury member's score and comments under the selected event and category. Check that historical event results remain available. |

Use the current jury screens and scoring workflow. Jury Deadlines currently stores one global deadline per category. Explain that behavior in the walkthrough and confirm the deadline works for APCS2027 in the rehearsal. Verify event and category assignments in Scoring Recap with a test jury account from each of two events.

## Timeline and acceptance

The schedule targets **feature completion by 12 February 2027**, rehearsal and fixes by **19 February**, and client sign-off by **Friday, 26 February**. This leaves the final working week for handoff and corrections before the contract ends on **28 February**. The schedule assumes one developer, existing infrastructure, December access to the content and current configuration, and timely owner review. Use December to confirm the deployed inventory, assets, account access, Gala requirements and expected launch volume. Treat Gala 2026 as a setup example until the owner confirms the rehearsal event. If the schedule tightens, keep the bilingual page editors, both ticketing presets and booking safeguards on the handoff checklist. Defer enhancements such as asset-library search, scheduled publishing and dashboard polish.

The handoff passes when a client admin can use their own account to do the following with the walkthrough and without a developer operating the dashboard.

1. Update the About page in both languages, replace a homepage image, add a gallery album, publish the changes and restore a previous revision.
2. Create an APCS2027 competition draft and a Gala general-admission draft, validate their configurations and open one for sales. Close it, switch to the other and retrieve a booking from the previous event.
3. Complete a test purchase and staff redemption for each template, verify payment and confirmation, and export the right event's bookings. Verify a delayed payment stays linked to the original event.
4. Create a jury account, set a category deadline and review the submitted jury score using the client's own login.
5. Use the handoff guide for content publishing, media, event setup, changeover, payment reconciliation, jury administration, reports and recovery. Confirm ownership or delegated access for the repository, hosting and domain, Firebase, media storage, payment provider and email accounts. Assign someone to maintain backups, billing and access.

Deliver the page field inventory, admin walkthrough, event launch checklist, and support and recovery guide. Rehearse content rollback and how to pause sales while leaving existing bookings serviceable. During implementation, update the project ticketing guides and architecture alongside the changes.

## Repository references

- [Public routes](../apcs_web/src/App.js) and [navigation paths](../apcs_web/src/constant/PathName.js)
- [Admin menu](../apcs_web/src/Pages/AdminDashboard/AdminDashboard.js) and [System Settings](../apcs_web/src/Pages/AdminDashboard/SystemSettings.js)
- [Public ticket repository](../apcs_service/src/repositories/PublicTicketRepository.js), [seat booking flow](SEAT_BOOKING_FLOW.md), [ticketing guide](TICKETING_SYSTEM_GUIDE.md) and [Firestore architecture](architecture.md)
