# USB label CSV import walkthrough

1. Open Registrant Dashboard, choose **Print Label (USB)**, then **Import CSV Labels**.
2. Choose a UTF-8 CSV with headers `Name,Phone,Address,City,Zipcode`. Extra columns are ignored; quoted commas and multiline fields are supported. Keep phone and ZIP values as text when preparing the CSV.
3. Review the preview, including all pages. No rows are selected initially. Incomplete records show the missing fields and cannot be selected or test printed. Correct them in the CSV and choose the file again.
4. Choose **Test Print** on a complete row and select the USB printer. Check the single physical label. The preview and selection remain unchanged; if that row is later selected, it will be printed again as part of the batch.
5. Select the desired records using the checkboxes across pages. Check the selected count, then choose **Print Selected** and select the USB printer. Only selected complete records are sent. If printing fails, check the printer before retrying to avoid duplicates.
6. Close the CSV preview to discard it. Imported data is only held in the current page and is not saved to the database.

For the supplied national CSV, expect 124 records and one record with a missing phone number. Verify the preview and the actual printer output in your browser; automated checks did not exercise a USB device.
