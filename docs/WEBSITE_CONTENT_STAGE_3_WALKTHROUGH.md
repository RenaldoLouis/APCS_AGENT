# Website Content stage 3

Use an APCS test environment with the matching frontend and backend. Sign in with a whitelisted admin account and open **Admin Dashboard → Website Content**.

## About

1. Open **About**. Confirm the existing story, founder information, Achievers call to action and contact invitation show their current values. The Indonesian language option in preview uses Indonesian text or the current source value for copy that was previously shared.
2. Open **About guest artists**, **About guest ensembles** and **About notable jurists**. Confirm the existing names, portraits, flags, roles and jurist copy. Move an entry up or down, edit a role or quote, and upload a test replacement portrait. Remove an entry in the draft and use **Use existing content** to restore the original list.
3. In a profile's country field, choose a preset and type a custom label such as **New Zealand**, then press Enter. Save the draft and reload saved content to confirm both entries persist.
4. Select **Preview edits → About**. Confirm that the preset displays its flag and the custom label displays as text. Compare the edited draft in English and Indonesian and check the Achievers and Contact links. Verify a separate public tab still shows the currently published About page.

## Contact Us

1. Open **Contact Us**. Verify the existing background, form labels, submit and confirmation text, and WhatsApp destination. Make test changes and select **Preview edits → Contact Us**.
2. Switch between English and Indonesian and confirm the updated text. The preview disables enquiry submission.
3. Publish in the test environment and check the public About and Contact Us pages in a separate tab. Submit a synthetic enquiry through the real **Contact Us** route and confirm the message appears under **Admin Dashboard → Contact Form Submitted**. It uses the existing enquiry collection. Confirm the edited success message appears only after the save succeeds.
4. Use **Restore Previous** to return the test site to the previous published version.

The existing authenticated Website Content API accepts the new bilingual page fields and About profile lists. Existing portraits can be carried into edited lists by stable bundled references. Unset values use the current page sources. Contact submissions still write the same form fields to the existing enquiry collection.
