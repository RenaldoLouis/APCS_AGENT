# Import fully paid orchestra customers

Implemented locally on 5 November 2026. Release both `apcs_service` and `apcs_web` and restart the backend through the normal workflow before use. No new collection, index, rules or migration is required. No production data or emails were changed during implementation.

## Excel layout

In **Public Customers**, select the correct event, click **Import Orchestra Excel**, and download the template. Replace its fictional example with the real buyers. Use the first worksheet and at most 100 data rows per file, with a maximum file size of 2 MB. `.xlsx` and `.xls` are accepted.

| Column | Meaning |
| --- | --- |
| Nama | Buyer name, required; maximum 200 characters |
| No Whatsapp | Required phone number, stored as **Text** in Excel to retain the leading zero; numeric cells are rejected |
| Email | Required single buyer email address |
| Jumlah Ticket | Whole ticket quantity, 1–1000 |
| Sesi | `1` or `2`, mapped explicitly to an existing orchestra session in the preview |
| Category | `Presto` or `Allegro`, case-insensitive; category must exist in the selected event |
| Notes | Optional administrative note, maximum 2000 characters; the column must still be present |
| Total Paid | Actual discounted total for the entire row in IDR, entered as a whole number without currency symbols or separators; zero is accepted for fully discounted tickets |

Headers are order-independent and tolerate case, surrounding spaces and a trailing colon. All eight must appear exactly once; extra columns are ignored. Empty records are ignored, subject to the worksheet's 100-data-row extent limit. Enter one buyer/category/session per row. For two different categories or sessions, use separate rows with their respective payment totals.

## Review and save

1. Choose the file and check every preview page. Invalid rows disable import; fix the workbook and choose it again.
2. Map each spreadsheet session number to the actual configured orchestra venue, date and time. The importer never assumes array position means Session 1 or Session 2. The two numbers must map to different sessions.
3. Review the selected event, contact details, category, ticket quantities, notes and actual totals. Confirm that every row has already been fully paid outside APCS, then choose **Import paid bookings**.
4. Saving creates real `PAID`, version-2 `public_orchestra` bookings, with free seating and no numbered seat assignment, extra complimentary ticket or performer allowance. Notes appear in the existing Note column; the Type column marks **Imported orchestra**. Existing ticket counts are updated transactionally.
5. Import sends no email or payment request. After reviewing the saved rows, use the existing **Resend** confirmation action. The existing confirmation uses the actual imported total, purchased category/quantity, orchestra venue/date/time and Booking ID. Notes remain internal.
6. On D-day, find the buyer or Booking ID in **Ticket Redemption** and redeem their orchestra category quantities through the existing paid-ticket workflow. No Orchestra Assignments step is required for these direct purchases.

## Repeated files and uncertain results

All rows and affected ticket counters commit in one transaction; an invalid/conflicting row prevents the whole batch. The backend rechecks whitelist authorization, event/session/category configuration and the preview's exact venue/date/time before writing. No existing checkout, Paper.id invoice or numbered seat is modified.

An imported booking's identity consists of event, actual orchestra session ID, normalized buyer name/email/phone, category and quantity. Repeating identical rows in a later upload skips them, including after a lost response or simultaneous submission. Exact duplicates within one file reject the batch. Price/note edits to an already-imported identity raise a conflict rather than overwrite data or create extra tickets. After submission, the preview and mapping stay frozen so retries use the same input.

If a response is uncertain, retry the same file/mapping, or close and refresh Public Customers to inspect saved bookings first. Do not change the session, category, contact identity or quantity just to retry: those can describe a different booking and create additional tickets. Deduplication covers prior imports, not ordinary online bookings or a person's intentional additional purchase. Review the customer list before importing outside sales that may already have been recorded. An intentionally separate identical purchase needs staff review rather than bypassing this guard. Existing note edits may cause a later reimport to report a conflict.

Orchestra counts follow the current staff-managed policy without a physical-capacity ceiling. Check venue suitability operationally; numbered competition layout capacity is not substituted for orchestra attendance.

## Manual acceptance walkthrough

Use a controlled test event and owned test email address. No browser was launched by the agent.

- Download the template, replace the example, and preview one Allegro row with a leading-zero Text phone, session 2, an administrative note and a discounted total. Verify every value and the selected event.
- Preview both session numbers and both allowed categories; verify explicit venue/date/time mapping, the same-session rejection and all preview pages.
- Check missing/duplicate headers, numeric phones, malformed email, missing payment total, fractional/zero quantity, unsupported category/session, an over-100-row worksheet and an oversized file. None should produce a saved booking.
- Save a test batch and refresh. Verify Paid, Imported orchestra, actual Total Amount, note/contact details and no missing-numbered-seat badge/action.
- Retry the same file and mapping. Expect skipped rows, identical Booking IDs and no second capacity increment. Change only its total or note and expect a conflict with no additional booking.
- If practical, change the configured timetable after opening the preview; the old preview must reject on save and require reload.
- Deliberately choose the existing confirmation action for the owned test mailbox. Verify recipient, amount, category/quantity, free seating, purchased venue/date/time and Booking ID; confirm no invoice/payment-instruction email was sent on import.
- Search the Booking ID in Ticket Redemption. Verify only the purchased orchestra allowance, test partial/full redemption and verify the existing remaining-quantity guard prevents over-redemption. Existing competition/online purchases should behave as before.

Offline regression covers the production repository, capacity helpers and redemption entitlement model using an in-memory database, plus spreadsheet parser validation and actual XLSX serialization checks. It does not prove live Firestore contention, SMTP delivery, deployed configuration or rendered UI; these remain manual acceptance.
