# Paper.id checkout connection reset — 26 October 2026

Read-only investigation of production `apcs-profile`, requested for booking `1WTxXajgCFOz1DJoM9CJ`. Relevant records were read at approximately 14:35–14:37 UTC. No booking, provider, email or inventory action was performed. Private raw readbacks are Git-ignored under `apcs_service/.local/booking-diagnosis/`.

## Confirmed records

Two bookings match the buyer's exact saved email. Both are APCS2026 public orchestra purchases for Titan Theatre, 15 November 2026, 19:30–21:45, three Presto tickets at Rp 789,000 each, total Rp 2,367,000. These are separate attempts with different checkout keys.

| Booking | Created (26 October, WIB) | Failed (WIB) | Current payment status |
| --- | --- | --- | --- |
| `S7JgyQ45PMtyUQzprOv3` | 21:20:30 | 21:22:32 | `failed` |
| `1WTxXajgCFOz1DJoM9CJ` | 21:26:27 | 21:28:28 | `failed` |

Both persist the same `checkoutFailure`:

```json
{
  "reason": "Failed to initiate upload: read ECONNRESET",
  "cleanupStatus": "awaiting_cancellation",
  "quotaRefundStatus": "held",
  "reconciliationReasons": ["provider_cancellation_required"],
  "invoiceCancellationStatus": "unknown"
}
```

Neither has `invoiceId`, `paymentUrl`, `invoiceCreatedAt` or `emailSent`. An exact bounded `ticketPaymentReceipts.bookingId` query returned no receipts for `1WTxXajgCFOz1DJoM9CJ`. Its persisted checkout key points to that same booking. No claim is made about receipts on the other booking, which were not queried.

Each booking retains a three-Presto reservation. Their shared existing session counter reads Presto 12 / Allegro 4 with `capacityPolicy: staff_managed` and `capacityByTier: null`. The two failed attempts therefore account for six retained Presto reservations; these are free-seating orchestra records, not six locked numbered chairs. Orchestra's staff-managed policy does not impose a software sale ceiling.

## Traced behavior

1. `PublicTicketRepository.createPublicTicketBooking` commits the pending booking and reservation before invoking `PaperRepository.createInvoice`.
2. `PaperRepository.createInvoice` posts to Paper.id `/store-invoice`. Its generic error prefix says “upload,” although this operation creates an invoice. `read ECONNRESET` records a transport connection reset, not a provider validation response or payment result. Both saved attempts failed after approximately 121 seconds; which intermediary or remote process reset the connection is unverified.
3. While the first request remains unresolved, same-key replay returns the existing pending booking without its payment URL. `PublicTicketController` returns HTTP 202 and the screenshot's exact “invoice is still being prepared” message. That message describes a pending request at that moment; it does not establish that an invoice exists remotely. The screenshot is consistent with this path, but its original Network trace is unavailable.
4. Once the invoice call rejects, `failPublicTicketBooking` saves `failed`. Because invoice creation was attempted without an acknowledged invoice ID, it retains the reservation and records an unknown provider outcome. A transport reset does not establish that Paper.id never processed the request.
5. The controller reaches APCS's seat-hold email only after obtaining a payment URL. This error path exits first. The paid-confirmation email also requires confirmed payment. Paper.id invoice messaging is separately requested as part of invoice creation; no provider delivery evidence was obtained.
6. Public Customers uses one-shot `getDocs` reads, with a Refresh button, rather than a live subscription. Its APCS Email Status renderer maps any pending Paper.id booking to **AWAITING PAYMENT**, without checking invoice existence. With the currently saved failed record, the source renders **NOT APPLICABLE** for paid-confirmation email. A stale pending row is a supported explanation for the reported label; the deployed bundle/browser state was not inspected.

## Operational follow-up and limits

Refresh Public Customers and inspect both booking IDs. Reconcile both attempts against the correct production Paper.id account using the booking IDs as invoice numbers, including any active/paid invoice, before intentionally releasing their unresolved reservations or initiating another purchase. The owner's missing-invoice dashboard observation is relevant, but no independent provider lookup was possible without a saved invoice ID. Do not treat local expiry, absent invoice fields, absence of an APCS payment receipt, or the email-status badge as proof of remote cancellation or payment.

No local matching booking log events were found. No provider/dashboard request, live write, send, release, retry, restart, dependency installation, browser, start/build command, commit or push was performed. Application source remains unchanged.

Verification: the five existing offline checkout-failure boundary checks passed. Focused real repository tests for unknown invoice outcome and explicit provider verification passed (three checks). The older checkout-response probe could not execute because the existing frontend Babel installation is missing `@babel/core/lib/transformation/file/file.js`; no frontend probe pass is claimed. Live records plus the existing repository tests establish the saved failure/retained-hold behavior; they do not establish the upstream reason for the connection reset. Source self-review checked pending/failed/paid and manual/Paper.id branches against these findings.

## Follow-up — third failed attempt and generic response error

At 14:57 UTC a fresh exact-email production query found a third attempt, `avEeiOzIjiPVyQt3eFeo`: created 14:48:48.593 UTC (21:48:48 WIB), failed 14:50:49.743 UTC (21:50:49 WIB), again after approximately 121 seconds with `Failed to initiate upload: read ECONNRESET`. It has no saved invoice ID/link and retains the same three-Presto reservation with provider outcome unknown. The other two records remain failed and unchanged. A bounded projection query for all bookings created since 14:00 UTC returned exactly these three records; there is no contemporary successful comparison in that window. This does not prove the problem is buyer-specific or global.

The hosted API's read-only booking-status endpoint independently returned HTTP 200 with `paymentStatus: failed` and no payment link for this third booking. Short API requests therefore work; this does not test the hosted server's outbound Paper.id connection.

The second screenshot reads “We could not confirm your booking response. Your booking may already be reserved. Please retry with the same details or contact APCS before starting a new booking.” Executing the actual `apis.publicTicket.createBooking` method in isolation with a substituted transport reproduced this exact text for both a browser timeout and a gateway response lacking a JSON `message`. A backend response containing its error message preserves that message instead. All three assertions passed without dependencies, browser, network or source edits. The separate page response validator can also display the generic text for an incomplete response lacking a server message.

Current source gives checkout 90,000 ms. A client timeout can therefore surface around 90 seconds while the provider call continues until the saved reset around 121 seconds. This explains how the new generic error can accompany the same backend failure; absent the client's original HTTP trace, its precise transport trigger is unverified. Repeated nearly identical durations suggest a connection/time limit at the provider or an intermediary, but the exact terminating system requires production server/network logs. Local application logs contain no matching events for these booking IDs.

A fresh browser did not resolve this incident. Further blind checkout attempts are not a diagnosis; investigate the production backend-to-Paper.id invoice connection and reconcile all three unresolved attempts. Increasing only the frontend timeout would not repair the recorded upstream resets. No invoice retry, provider action, production write, application edit, restart or release was performed by this follow-up.

## Follow-up — supplied production error log

The owner supplied a production stack trace containing three distinct errors:

- `Previous checkout attempt is failed; start a new checkout attempt.` This comes from the existing checkout-key transaction guard, before another invoice request. The frontend retains its sessionStorage attempt after all errors and reuses the key when cart/contact details match, so a same-tab repeat can keep hitting this terminal booking. The instruction to retry with the same details is appropriate for an unresolved request but does not recover an already-failed attempt. Executing the actual repository against the existing offline fixture reproduced invoice failure followed by the exact same-key retry rejection, with one booking retained and no replacement booking. This is a confirmed recovery gap; application behavior was not edited.
- Paper.id HTTP 400 with `Field PostApiV1StoreInvoiceJSONRequestBody.Customer.Phone - must in number`. These invoice requests were rejected for the submitted customer phone. Current public checkout only removes the first `+` before passing the phone through to Paper.id; it does not remove spaces, parentheses or hyphens. This creates a possible format-rejection path. The provider's wording alone does not establish whether it requires a JSON numeric type or a particular digit-string format, so no number conversion was made. The buyer's previously read saved phone contains only a leading `+` and digits, which become digits under the current mapping. These log entries contain no booking IDs/timestamps, so they cannot yet be attributed to this buyer or used to explain her recorded connection resets.
- `read ECONNRESET`, independently consistent with the three saved buyer failures. The new phone-validation entries do not erase that direct per-booking evidence. The log also contains `venueId and sessionId are required` on seat-read requests; without request correlation, it is a separate error and not an established invoice failure cause.

No production write, provider retry, booking release or code change was made. A safe repair would need to distinguish pending/uncertain retries from terminal failure, communicate a recoverable terminal state, validate the provider phone contract, and preserve reconciliation of unresolved invoices before creating a replacement attempt.
