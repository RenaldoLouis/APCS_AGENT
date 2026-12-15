# Gala general admission and APCS rehearsal

The public ticket link sells one event at a time. A Gala buyer chooses admission quantity, enters contact details, and pays through Paper.id or bank transfer. They do not select a performer, orchestra session, seat or competition tier. Competition registration continues using the event in **System Settings**, independently of the selling event.

## Prepare a Gala

1. In **Ticket Settings → Event drafts**, create a **General admission** draft with a new ID. Set the venue, event date and time, Jakarta sale dates, price per ticket and total admission cap. Add the buyer message and branding if needed.
2. Save and choose **Prepare event** when the checklist clears. The venue, date and time define the admission pool for this event. To reschedule or change venue after preparation, pause sales and settle any existing bookings before preparing a replacement event ID. Sale dates, cap, price and buyer copy can still be edited. The cap cannot go below held and paid quantities. Price edits apply to new bookings.
3. Under **Ticket sales**, choose **Check readiness** and **Switch ticket sales** or **Open ticket sales**. A future start date still keeps purchases closed until that day in Jakarta.
4. After the first sale setup, review the competition event in **System Settings** and confirm registration and ticket sales have their intended event IDs.

## Run the two-event rehearsal

| Check | Expected result |
| --- | --- |
| Submit a competition registration while Gala is selling | The registration appears under the configured competition event. A stale registration form is rejected after the registration event changes. Turning off registration blocks further submissions. |
| Buy a numbered competition ticket before switching to Gala | The selected chair is held in the competition event and unavailable to another checkout. The still-pending competition invoice can settle after the switch. |
| Open the public ticket link after the switch | It displays the Gala venue, time and general-admission price. An old competition cart requests a refresh. |
| Buy Gala tickets via Paper.id | The amount matches the saved booking total. Confirmed payment changes the booking to paid and preserves the reserved quantity. A duplicate callback does not add tickets. |
| Buy via bank transfer | The buyer sees the booking reference and transfer instructions. Confirm receipt using **Public Customers → Mark Paid**. The ticket remains pending until staff confirm funds. |
| Check the last admission places | Pending and paid bookings count against the same cap. When no capacity remains, checkout refuses another purchase before issuing an invoice. Provider-confirmed cancellation releases reusable capacity. |
| Review reports and redemption | Choose Gala in **Public Customers** and **Ticket Redemption**. Confirm the export lists general-admission quantities, hand over one ticket, then verify that only the remaining quantity is available to redeem. Switch back to the competition and find its booking by its original event ID. |

APCS verifies the paid status, invoice number and total through the authenticated Paper.id invoice lookup before confirming a payment. [Paper.id invoice reference](https://open-api-paper-id.readme.io/reference/retrieve-single-sales-invoice-details-1)

If Paper.id reports payment after APCS already released a Gala hold, use the existing payment reconciliation queue to verify the payment and available capacity before resolving it. The automated payment path does not recreate released admission.

Local automated tests use isolated Firestore and substitute external payment, CAPTCHA and email. Browser review, real provider payment and email delivery require the owner’s test environment and credentials. See the [competition changeover walkthrough](TICKETING_SALES_CHANGEOVER_WALKTHROUGH.md) for numbered-seat setup.

## Automated results

| Suite | Passed | Coverage |
| --- | ---: | --- |
| Backend audits | 679 | Website content publishing, registration and ticket payment boundaries, event setup, checkout, seat inventory, expiry, reporting and redemption |
| Frontend unit tests | 612 | Registration helpers and content controls, checkout payloads and recovery, and ticket administration logic |
| Ticketing Firestore emulator | 26 | Concurrent seat and admission holds, old carts, event changeover, competition registration during Gala sales, delayed payments and receipt recovery |
| Redemption Firestore emulator | 9 | Concurrent claims, event-scoped Gala admission and deployed-rule candidates |
| Synthetic HTTP traffic checks | 3 | Registration and checkout retain their request budget during staff redemption traffic |

Run the offline backend suite from `apcs_service` with `node --test audit/*.audit.cjs` and the frontend suite from `apcs_web` with `CI=true ./node_modules/.bin/react-scripts test --watchAll=false --runInBand --forceExit`. The two emulator runners require a disposable Firestore emulator on port 8082 with the repository rules and `FIRESTORE_EMULATOR_HOST=127.0.0.1:8082`. They use separate demo projects. The synthetic traffic runner is `node audit/ticket-redemption-traffic.integration.cjs`.
