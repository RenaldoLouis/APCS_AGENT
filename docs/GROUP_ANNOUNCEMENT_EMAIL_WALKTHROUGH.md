# Finale Orchestra rundown email — approved attachment and dummy review

## Send to any email with a general greeting

Added 26 October 2026. Open **Session Assignment → Email Assigned Registrants → Send to Any Email**. Enter one email address, review the email/PDF in the confirmation, then choose **Send Rundown Email**. Both HTML and plain text start with **Hello,**. The existing subject, remaining body, APCS branding and approved rundown attachment are reused. No saved registrant row needs to be selected; the address is used for this send only and is not saved as a contact. Existing bulk emails and row-level resends stay personalized.

The action requires the current approved client PDF, its successful same-version approved dummy receipt and enabled client delivery. It can be used before any bulk campaign starts or after one finishes; active/blocked unfinished bulk work must finish first. If the backend is older, refresh after releasing/restarting the updated backend. The existing dummy still uses Alex Example; inspect the general preview in the new dialog as well.

Manual acceptance:

1. Open the new dialog and check that its address starts blank, its preview says **Hello,**, and its PDF matches the main preview. Cancel and reopen: the address must be cleared and no send occurs.
2. With an explicitly authorized test mailbox, enter one address and confirm once. It should receive one generally greeted message and the existing PDF. Double clicking must not send twice. Saved roster rows and campaign counts must stay unchanged.
3. Try an invalid address or a list of addresses. Validation must prevent sending. A disabled worker, missing/stale dummy, unapproved PDF or active bulk campaign must keep the action unavailable.
4. With a fake SMTP failure/lost acknowledgement, expect a warning to check delivery and no automatic retry. A repeat request UUID must not send again; a fresh request to the same normalized general address is blocked for three minutes.
5. Check that ordinary row resend still greets the saved performer, bulk still uses all saved recipients, and close/reopen/event switching clears the general draft. SMTP acceptance alone does not prove inbox receipt.

Agent verification uses fake database/mail and source/callback checks. Rendered UI, deployed authorization and real inbox delivery remain owner acceptance. No real email is sent by implementation or automated tests.

## Send once to a different email address

In the selected row's **Resend to this recipient only?** dialog, **Email** is now an editable field. It starts with the saved campaign address; replace it with the intended single mailbox and select **Resend to This Recipient**. The existing performer greeting and rundown PDF go only to that entered address for this request. The alternate address is not saved as a contact or written to Firestore; the row continues showing its historical campaign email afterward. Registrant Data, ticket purchases, bulk counts and original campaign delivery history are unchanged. Canceling or finishing successfully clears the typed draft. Errors retain it for review; no automatic resend runs.

The existing idempotent attempt records retain only the original saved contact and a SHA-256 destination fingerprint, not the entered address. This prevents replaying an accepted request as if it delivered to another destination. The per-row three-minute cooldown also covers a changed destination. SMTP acceptance is not inbox delivery; check the provider before retrying an uncertain outcome.

Release/restart the updated backend before or together with the frontend, then **Refresh Recipients / Progress**. An older backend lacks the capability flag and the new resend button remains disabled, preventing it from silently using the original address.

Owner checks:

1. Open a row and verify its registration/performer/PDF and prefilled saved email. Edit the email, cancel, then reopen: the saved email should be restored and no send should occur.
2. Try a blank/invalid address or address list. Expect a validation error with the dialog retained and no send. Confirm button/edit/close controls should be disabled during a send.
3. Only on an explicitly authorized test contact, enter another mailbox and confirm once. Verify that mailbox/provider receives one personalized copy and that the old address/other contacts receive no extra copy. Reopen the dialog: the original saved email should still prefill. Check saved registration/ticket/campaign data remains unchanged.
4. For fake transport only, replay an identical request and change its destination with the same request ID. Expect no second SMTP call and a destination-conflict error respectively. Check transport uncertainty retains the typed address with delivery-check guidance and no automatic retry.
5. Against an older backend, verify the editable resend stays disabled until the backend is restarted/released and recipients are refreshed.

Offline validation: **52 backend audits and 23 frontend checks pass**. Tests use only fake transport/database; rendered UI, deployed authentication/Firestore contention and real SMTP/inbox acceptance remain owner checks. No real email was sent by implementation.

## Search for a registrant

The **Search by registrant name or email** field above the recipient table filters loaded names and saved contact emails as you type. Matching ignores capitalization and leading/trailing whitespace; every entered word must appear in either the row's combined performer name or saved email. Partial names, partial/full addresses, domains and combined name/email queries work. Searching an ensemble member also finds the shared-address greeting containing that member. For a saved campaign, this searches the historical address shown in the table, not a later registrant edit or a one-time resend destination. Counts show matching recipient email rows out of the full list, rather than distinct registrations. Clear the input to restore every row. A query with no match displays **No registrants match your search.**

Changing/clearing the query returns pagination to page one. **Refresh Recipients / Progress** preserves the query and resets pagination. Closing/reopening the modal or changing events clears the query. Search performs no extra database/API request. **Resend Email** still targets the chosen row only. **Send to All Assigned Registrants** still targets the complete list, including rows hidden by search; its confirmation states this explicitly.

Owner UI checks: start on a later table page, search a partial performer name in different capitalization, and confirm matching rows appear on page one. Try a full email in different capitalization, an email fragment/domain, combined name/email words, one member of a combined greeting, then a nonexistent name/email. Clear the field and check the full count returns. Refresh and reopen to check the respective preserve/reset behavior. Open and cancel the selected-row resend confirmation to inspect its contact without sending. Search does not authorize or trigger any email. Code review and existing callback/API checks cover consistency; rendered UI remains manual verification.

## Individual resend after the campaign finishes

Added on 21 October 2026: the recipient list has an **Action → Resend Email** button on every row. A completed saved same-version campaign, current approved client PDF, successful same-version approved dummy receipt and enabled client delivery are required. The bulk button remains idempotent and does not resend the roster.

The confirmation shows registration, performer(s), the exact saved email address and PDF filename. **Resend to This Recipient** sends one additional personalized rundown/PDF for that row to the dialog's Email address, which defaults to the saved contact and can be replaced for one send. An ensemble row combines performers sharing an address; another address is another independently selectable row. Changed registration contact details do not rewrite the campaign snapshot. The later one-time Email input described above lets staff replace the destination without changing the saved row.

The authenticated `/resend` operation resolves the selected key against saved server chunks, reserves a UUID attempt and a three-minute per-recipient cooldown transactionally, then sends in the HTTP request. It records outcomes separately under `groupAnnouncementCampaigns/{campaignId}/resends`; parent counts, frozen chunks, original delivery evidence and worker state are untouched. Replaying the same request never sends again, even after restart. Another staff browser/new request for the same row is blocked during the cooldown. Refresh/close/dummy/bulk controls are disabled while the resend is pending. Other rows remain independent for subsequent manual selections.

A successful response means SMTP acceptance only. Explicit rejection is reported as failed; transport ambiguity is uncertain. If the connection breaks or the backend stops/result persistence fails, check the mailbox/provider before another manual confirmation. Such an attempt can remain `sending` in its audit record and is never automatically retried, recovered into a send, or resumed by the bulk worker. A fresh intentional request may be confirmed after the cooldown. Closing the browser does not necessarily stop an HTTP send already underway, but this single operation is not a durable queued bulk job.

Owner acceptance after releasing frontend/backend together and restarting the backend normally:

1. Reopen a completed APCS2026 campaign, or refresh after completion. Verify each saved contact has **Resend Email**; before completion/unapproved versions/disabled runtime the action stays disabled. Bulk remains disabled for the already-sent version.
2. On an explicitly authorized test recipient only, select **Resend Email**. Confirm the popup names the exact intended registration/contact/PDF. Cancel once and verify no send; reopen and confirm once only when ready for a real email.
3. Check that the selected inbox/provider gets one personalized copy with the existing rundown PDF. Check another recipient receives no extra copy, and saved bulk totals remain the same.
4. With fake transport, submit the same request concurrently/after restart: one SMTP call maximum. A different request ID for the same row during three minutes must reject; another contact remains selectable separately. The offline audits cover these cases without real emails.
5. With fake transport, reject/interrupt SMTP or fail the result write. Expect a delivery-check warning and no automatic resend. Existing auth/logout and polling behavior should remain unchanged.

Agent validation: **47 backend audits and 20 frontend callback/API checks pass** with fake database/transport only. Changed frontend files pass lint; the existing running compiler reports no errors, with unrelated existing warnings. Syntax, whitespace and standards/spec/hygiene/conditional-path review pass. No browser, real email, live write, backend restart or deployment was performed. Browser appearance, deployed auth/Firestore contention, SMTP and inbox receipt remain owner verification.

## Scope agreed on 18 October 2026

**Admin Page → Session Assignment → Email Assigned Registrants** opens the rundown preview for APCS2026 selected on that board. Other events reject this APCS2026-specific template. Only saved, published competition groups qualify. Published and ready schedules are supported, as are configured legacy performance sessions. Draft groups, unsaved edits, orchestra-attendance-only groups and unassigned registrations are excluded. Save/discard board edits before opening the action. An event change mounts a fresh campaign component, clearing its modal and preview. The dummy address is fixed by the server.

The backend reads `events/{eventId}`, then `sessionAssignments/{eventId}` only when the schedule permits. It traverses assignment keys for the event's configured venue/date/time, excludes saved `attendanceOnlyRegistrantIds` even if an inconsistent performance entry exists, and reads only the distinct assigned `Registrants2025` documents, at most six concurrently. Current `performers[].fullName` (or first/last name) and `performers[].email` supply contacts. Parent/teacher contacts are not an automatic fallback. A missing registration, invalid performer contact or source-event mismatch appears in the issue list. APCS2025 guests in APCS2026 require matching `sourceEventId` on their saved assignment entries.

Repeated membership does not create duplicate recipient rows. Performers sharing a case-insensitive email within one registration share a combined greeting and recipient row. Different registrations sharing an inbox remain separate rows. The recipient table ignores board search and attendance filters and displays registration, performer names, contact email and published session context in WIB.

## Attendance totals before sending

The first modal banner shows **Total not attending**, **Attending**, **Not imported**, **Unavailable** and total registrations. These count unique registrations from the same published-group scope, including registrations with contact issues. Multiple contacts, duplicate saved membership and ensemble members do not multiply the registration count. The current top-level `willAttend` field is authoritative: `true` = Attending; `false` = Not attending; everything else = Not imported. Missing registrations/unsupported source events show as Unavailable. If any not-attending/unknown/unavailable count is nonzero, the banner is a warning. An absent or internally inconsistent API summary rejects the preview rather than displaying a false zero.

For a new campaign the service reuses existing recipient-resolution reads. For a saved campaign it retains the frozen recipients and reads only the unique saved registrations, in batches of six, to show current attendance. These reads occur on modal opening or **Refresh Recipients / Progress**, not during progress-only polling. The attendance summary is transient display data: it changes no registration, group, campaign snapshot, content revision, recipient fingerprint or send eligibility. Existing dummy approval remains applicable. Counts do not automatically exclude non-attendees or prevent sending.

Owner checks after coordinated frontend/backend release/restart:

1. With a test published group containing two registrations, set one `willAttend: true` and the other `false`. Open the modal and confirm **Total not attending: 1**, Attending 1 and Registrations 2, even if an ensemble has several contact addresses.
2. For a test missing/null confirmation, verify Not imported increases separately and the warning remains visible even if Total not attending is zero. A missing registration should increase Unavailable alongside the existing contact/source issue.
3. Correct a test attendance status through the existing attendance workflow, then **Refresh Recipients / Progress**. Confirm the counts update while email recipients and group memberships are unchanged by this display feature.
4. Reopen an existing fake-transport campaign after a test attendance edit. Confirm the summary uses current flags for the saved registrations while recipient names/addresses and worker progress remain frozen/preserved. An SMTP dummy still goes only to the fixed owner mailbox and does not read attendance.
5. Test an old/incomplete preview response or failed attendance lookup. Expect an error/refresh path, not fabricated zero counts. No local browser or live database write was used for agent verification.

## Content and controls

The subject and body use the owner's exact final wording, with the shared `EmailTemplateService.brandedMessage` APCS logo header/footer. Personalization uses `Dear [Performer Name],` with the name in bold in HTML; the preview and dummy use fictional **Alex Example**, also bold. Names remain HTML-escaped, and the plain-text alternative keeps the same wording. This formatting changes the content revision and requires a fresh dummy before bulk.

The event sentence renders **14–15 November 2026** at **Titan Center, Bintaro**, with “at” in regular text. The closing keeps “Best regards,” regular and **APCS Team** bold on the next line. Preview, dummy and bulk share these styles; plain-text copy remains unchanged.

Subject: **APCS The Sound of Asia 2026 – Finale Orchestra Rundown**

> Dear [Performer Name],
>
> Thank you for confirming your participation in the APCS Stage!
>
> Please find attached the rundown for APCS The Sound of Asia 2026 – Finale Orchestra, taking place on 14–15 November 2026 at Titan Center, Bintaro.
>
> We look forward to welcoming you and celebrating your achievements at the APCS Gala Concert 2026!
>
> Best regards,<br>
> APCS Team

**Send Dummy to renaldolouis555@gmail.com** is fixed in both UI and backend. The `/test` endpoint ignores any supplied recipient, reads no registrant contacts and sends exactly one copy only to `renaldolouis555@gmail.com`. As of 19 October 2026, it attaches the byte-for-byte owner-supplied `apcs_service/src/services/attachments/RUNDOWN APCS THE SOUND OF ASIA 2026 - FINALE ORCHESTRA.pdf`. The preview download and future bulk sender resolve the same configured attachment. Dummy testing has no editable recipient field. Tests work even while the event remains draft. Success means SMTP acceptance, not inbox delivery; check inbox/spam/provider before retrying an uncertain response.

**Current approved attachment:** `RUNDOWN APCS THE SOUND OF ASIA 2026 - FINALE ORCHESTRA.pdf` (19 pages, 750,873 bytes, SHA-256 `96876fa74d534f37bdd83b2dd511acf7e54378c37928dc8182e3eaec99ccbefa`). Source: `/Users/renaldolouis/Documents/Personal/Work/APCS/RUNDOWN APCS THE SOUND OF ASIA 2026 - FINALE ORCHESTRA.pdf`. The original and bundled bytes/checksums match. The file was inspected across all pages, with pages 1–2 rendered for visual verification. Its overall schedule is 14–15 November 2026. **Remaining supplied-content issue:** awarding table headers on pages 2, 4, 5, 7, 8, 10, 12 and 14 still say “Awarding 15 November 2025.” This was reported to the owner; the PDF was not rewritten. Check those headers during the dummy review.

**Former attachment:** `Program Notes - Fixed.pdf` remains on disk as a dummy-only fallback if client approval is explicitly cleared. Its checksum `ac63e77c69d9c3b43bf56f4b5fc93a4488addf45c8d5afb657dd75984f36e94c` is still refused for client approval, even if renamed. With the new client configuration present, it is not selected for preview, dummy or bulk.

## Bulk approval and durable execution

The owner selected **Enable bulk after a successful dummy test**, and confirmed that the supplied 2025 PDF is **for dummy testing only**. These decisions are both enforced. The owner supplied `RUNDOWN APCS THE SOUND OF ASIA 2026 - FINALE ORCHESTRA.pdf` on 19 October and it is now configured by exact hash. This produces a new content revision: the former PDF's successful dummy does **not** unlock this file. A fresh dummy of this exact 2026 rundown is required; the existing worker, published-roster and manual-confirmation gates still apply.

A content revision binds the exact subject/body/branded HTML prototype, attachment filename/SHA-256 and test-only/client-approved classification. Dummy SMTP acceptance is saved on the server for that exact revision. Client request fields cannot approve an attachment or forge a receipt. An approved client PDF plus a same-version successful dummy, an enabled worker, eligible recipients and no contact issues enable the manual bulk confirmation. The confirmation asks staff to review the dummy in their inbox; SMTP acceptance by itself does not certify its appearance or inbox arrival.

**Send to All Assigned Registrants** creates one deterministic campaign for that event/content revision and returns HTTP 202 after an atomic snapshot commit. It does not send client mail in the HTTP request. The saved recipient list is immutable. A repeat click, another browser or retry after a lost response returns that same campaign; it cannot start the same version over again. A different email version cannot start while the latest campaign still has unfinished recipients. Every contact issue blocks a new campaign instead of silently skipping clients.

The background worker scans saved runnable campaigns. It sends sequentially with a durable minimum one-second gap, transactionally claiming a three-minute lease for each recipient. It records SMTP acceptance, explicit rejection or uncertainty, plus a stable message ID and safe review reason. These are transport outcomes, not proof of reading or inbox delivery. Failed/uncertain deliveries are never automatically retried. The later 21 October individual resend action requires an explicit row confirmation and provider verification for uncertain deliveries; see the individual resend section above.

A crash after a send begins may leave its result unknown. When the lease expires, another worker marks that recipient uncertain and advances to pending recipients **without resending**. Fenced attempt IDs prevent a late old worker from overwriting recovery or advancing the cursor twice. Pending work survives backend restart. Missing/unapproved/changed content pauses the campaign; restore the exact approved version and explicitly resume its saved recipient list. Never overwrite a snapshot or manufacture a new version just to retry uncertain sends.

## Login and progress

`DataContext.js` still expires sessions after 60 minutes of inactivity, and the shared HTTP client still redirects on HTTP 401. The feature does not weaken these controls. Worker execution uses backend credentials and the already-authorized saved job, never a browser token. Closing the page, signing out or losing the browser connection does not cancel a saved campaign. Staff may need to sign in again to read progress.

The modal polls only the campaign status every ten seconds while queued/running, without another send request. It shows processed/total, mail-server accepted, rejected, uncertain and up to 20 recent issue summaries. Poll failures stop browser polling with reconnect guidance while the saved job remains on the server. Closing/unmounting stops polling and ignores late responses. Reopening loads the event's latest campaign; progress is still retrievable if the current artifact cannot load. A same-version queued campaign displays its frozen recipients and separately reads unique saved registrations for the current attendance summary; progress polling itself performs no attendance reads.

## 19 October 2026 — Backend worker enabled

At the owner's request, `apcs_service/.env` now sets `APCS_GROUP_EMAIL_WORKER_ENABLED=true`. This environment file is ignored by Git: the flag must also be configured explicitly on any separate hosted backend. The existing local backend on port 8080 was restarted directly with `node index.js`, preserving its inherited environment and existing production Firestore target. No emulator or frontend configuration was changed. The worker's explicit environment flag, emulator refusal, exact-version dummy receipt, approved attachment, published-recipient review and final manual confirmation remain enforced.

Before activation, a read-only production check found a successful dummy receipt for the exact current email/PDF and zero runnable campaigns. The live Firestore rules were missing campaign protection. Only the `groupAnnouncementCampaigns` recursive deny and its exclusion from the general whitelist fallback were added to the then-current live rules. Unrelated local rules changes were not deployed. The Rules API accepted the new ruleset and the active release reference was verified. No campaign was created and no dummy or client email was sent by the activation work.

Post-restart read-only preview returned `workerEnabled: true`, `bulkEnabled: true`, exact-version dummy accepted, 254 recipient email rows, zero contact issues and campaign status `tested` (no campaign started). Attendance covered 250 distinct registrations: 249 attending, **one explicitly not attending**, zero Not imported and zero Unavailable. Attendance remains informational; that one registration is not automatically filtered out. The owner was told to review it before confirming. The full preview took 47 seconds; an initial 30-second diagnostic limit expired, so the check was repeated with a 90-second limit. The protected HTTP endpoint still returned 401 without authentication, the backend listened on port 8080, and no group-worker error appeared in its startup log. All 40 offline backend audits passed. No frontend source was changed or browser used; rendered UI/inbox acceptance remains owner verification.

The backend is running independently of the old terminal command; diagnostic log/PID are `/tmp/apcs-group-email-activation/backend.log` and `backend.pid`. Normal backend availability is still required for delivery. Browser closure or login expiry does not stop a saved campaign. Refresh/reopen **Email Assigned Registrants**, review attendance/recipients, then use the final bulk confirmation when ready.

Rollback: set `APCS_GROUP_EMAIL_WORKER_ENABLED=false` and restart the backend; this stops future claims without erasing durable delivery records. Already-started SMTP attempts may still complete. Campaign protection should remain in place. For an exceptional rules rollback, the previous immutable ruleset is `projects/apcs-profile/rulesets/5026ffe6-cf65-4e1c-b385-4e9fdc5e6907`; the activated ruleset is `projects/apcs-profile/rulesets/b73f001c-a66e-4c0a-902a-b77f75364ab8`. Restore a rules release only after checking for intervening changes. The original source and environment backup are in the restricted temporary directory `/tmp/apcs-group-email-activation/`; do not copy its environment file into documentation or Git.

## Release configuration

1. Release backend/frontend together and deploy the updated campaign protection in `apcs_web/firestore.rules` (or the reviewed merged production-rule candidate). `groupAnnouncementCampaigns` and all subcollections explicitly deny client reads/writes and are excluded from the existing broad whitelist fallback. Staff use authenticated backend APIs. Do not enable the worker against rules that still grant clients writes to this collection.
2. Deploy the bundled `RUNDOWN APCS THE SOUND OF ASIA 2026 - FINALE ORCHESTRA.pdf` together with `apcs_service/src/configs/groupAnnouncementEmailConfig.js`, which pins SHA-256 `96876fa74d534f37bdd83b2dd511acf7e54378c37928dc8182e3eaec99ccbefa`. Keep the old dummy file unchanged. For future owner-approved replacements, update the configured filename/hash together and require another dummy test. No HTTP body can approve an attachment, and the known 2025 PDF checksum remains refused even if renamed. PDFs must have header/end markers and be at most 8 MB. A mismatch blocks the configured artifact rather than silently falling back.
3. In the intended backend server only, set `APCS_GROUP_EMAIL_WORKER_ENABLED=true` and restart through the normal owner workflow. Bulk is always refused in Firestore emulator mode even if this flag is set; offline tests inject their own transport and database. SMTP credentials/settings use the existing email configuration. The local environment and backend were enabled on 19 October as recorded above; a separate hosted backend still needs its own explicit flag and restart.
4. Send a dummy for the newly configured exact client PDF/email version, inspect it in `renaldolouis555@gmail.com`, refresh/review the client preview and manually confirm bulk. A dummy with the old 2025 document never satisfies the final PDF's version gate. Setting the worker flag alone does not enqueue any clients.

The new `groupAnnouncementCampaigns` collection stores an event pointer, versioned campaign/dummy receipt, immutable recipient chunks of 100 and per-recipient delivery records. Full schema is in [architecture](architecture.md). The snapshot transaction supports up to 10,000 recipients and 8 MB serialized roster with individual chunk guards; oversized requests reject before enqueueing. Single-field runnable lookup needs no composite index, and no existing data migration is required. No event, registrant, booking, ticket, payment, seat, capacity, assignment, orchestra or redemption document is written.

## Owner acceptance

1. Release through the normal workflow. Open APCS2026's preview and confirm the attachment is `RUNDOWN APCS THE SOUND OF ASIA 2026 - FINALE ORCHESTRA.pdf`. Before this revision's new dummy, bulk remains disabled. Other events reject this APCS2026-specific template.
2. Click **Send Dummy to renaldolouis555@gmail.com** once. Verify only that mailbox receives Alex Example content with exactly one `RUNDOWN APCS THE SOUND OF ASIA 2026 - FINALE ORCHESTRA.pdf` attachment, the exact requested subject/body and APCS header/footer. Check the remaining awarding-header typos. Check inbox/spam before repeating an uncertain test. Confirm same-version dummy acceptance is saved and visible after reopening; bulk only unlocks when all existing worker/roster gates also pass.
3. In an approved non-production test setup using a fake/test mail transport, configure a suitable approved fixture PDF, enable its worker and perform that version's dummy. Confirm the button enables only with that successful version, a published/ready roster and zero contact issues. Replacing the PDF/body or changing its approval classification requires a fresh dummy. Verify source-event guests and shared-address handling against saved groups.
4. Start the test campaign and verify a quick queued acknowledgement with no browser send loop. Close the page, sign out, then reopen/sign in: the test worker continues and saved progress is recovered. Change a live fixture contact/group after start and confirm the saved snapshot remains unchanged.
5. Repeat Start/retry a lost acknowledgement from another staff browser. Confirm one campaign and one attempt per saved recipient. Two worker processes must share leases instead of double-sending.
6. Simulate SMTP rejection, a transport failure after acceptance, a backend restart and a failed result-persistence write using fake transport. Rejected/uncertain rows must not resend automatically; untouched pending rows resume. An expired old worker result must not alter the recovered counts.
7. Remove/change the approved fixture PDF while pending work exists. Confirm the worker pauses without sending another version. Restore the exact approved bytes and explicitly Resume. Confirm latest progress remains accessible when preview content cannot load.
8. Check expired staff authentication and a progress-network error: controls must show an error/reconnect path, while the worker operates from the saved job. No UI, API or rules path may forge a dummy gate, mutate campaign state directly or approve the test-only 2025 PDF.

## Offline verification

**36 backend and 14 frontend checks pass (50 total).** Changed-file frontend lint is clean, the running compiler reports no errors with existing warnings, and backend syntax/whitespace/self-review checks pass. Focused backend audits cover recipient scope/provenance, exact wording/branding, the fixed dummy recipient, artifact/version gates, atomic snapshots, idempotent starts, concurrent leases, persistence failure, restart recovery, late-worker fencing, pacing, content-change pauses, runtime/emulator guards and protected rules. Frontend callback/effect tests run the actual handlers without a browser and cover double clicks, uncertain acknowledgements, test-only/version gates, polling, login failures, cleanup and reopening with a missing artifact. Frontend API tests cover current authentication, acknowledgement propagation and server/network errors. Source/self-review covers declared state/imports, all conditional branches, busy guards, status validation, modal reset and polling cleanup. The new 19-page PDF was checked for schedule/date references, pages 1–2 were rendered and visually inspected, and original/bundled checksums were compared. The older 14-page PDF inspection remains historical evidence only. All transport/database dependencies in tests are fake. No local browser, real email, live database mutation or deployment was performed. Rendered UI, deployed rules/authentication, real Firestore contention, provider quotas, SMTP/inbox behavior and actual server-restart acceptance remain owner checks; offline success does not certify these.

### 19 October 2026 attachment replacement verification

The focused 36 backend checks pass with the actual configured 2026 PDF. The fake-transport dummy check verifies its exact filename and byte-for-byte attachment content. A seeded old-version dummy receipt and forged client approval fields cannot unlock bulk for the new revision; a fresh same-version dummy is still required. The known 2025 checksum rejection remains covered. No SMTP, live Firestore, browser, worker activation or deployment was performed for this replacement.

### Attendance-summary verification

**40 backend and 16 frontend checks pass (56 total)**, covering distinct-registration counting, true/false/unknown/missing/source-event classification, refreshed totals, unchanged recipient hashes, queued snapshot preservation, no preview writes, exact banner labels and rejection of absent/inconsistent summaries. Changed-file lint and syntax/whitespace checks pass. The running frontend compiler reports no errors and one existing Public Customers hook-dependency warning. Rendered appearance remains owner verification; no browser or real email was used.
