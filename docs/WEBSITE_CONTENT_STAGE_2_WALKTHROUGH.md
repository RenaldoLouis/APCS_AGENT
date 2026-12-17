# Website Content stage 2

## API contract

All paths are relative to `/api/v1/apcs/website-content`.

| Request | Access | Result |
| --- | --- | --- |
| GET / | Public | Only the current published content, with an empty object before the first publish. |
| GET /admin | Firebase admin whitelist | Draft, published snapshot, revision and previous-version availability. |
| POST /admin | Firebase admin whitelist | Save a draft, publish the submitted content, or restore the previous publish. Sends `action`, `revision` and `content` for save or publish. A stale revision returns 409. Invalid input returns 400. |
| POST /admin/image | Firebase admin whitelist | Upload a bounded JPEG, PNG or WebP image to S3 and receive its HTTPS URL. Sends `type` and base64 `data`. |

An empty value falls back to the current site content. The editor displays those inherited values in the inputs without saving them as overrides. The featured event and jury lists use stable bundled image keys when an editor customizes the list. The sponsor list reads the same feed as Home. A configured empty list hides the corresponding collection. Draft changes require a publish before they appear in the public document. Restore swaps the two published versions and preserves the saved draft.

## Owner walkthrough

Use an APCS test environment with the updated frontend, backend and Firestore rules. Sign in as a whitelisted admin and open **Admin Dashboard → Website Content**.

1. Open **Shared website**. Check that the current logo, copyright, contact values and navigation are already shown. Set a temporary header logo and alt text, add a test contact value and give one navigation item distinct English and Indonesian labels. Reorder two navigation items and hide one.
2. Open **Landing and homepage**. Set distinct desktop and mobile hero images and bilingual text. Open **Homepage popup** and add a test poster, button link and bilingual copy. Set visibility to **Show**.
3. Check that the existing featured events, jury highlights and sponsor logos are already listed. In **Sponsors**, select **Add sponsor**, then **Upload logos** and select several files at once. Confirm each successful upload appears in the modal and any failed file is identified by name. Select **Add sponsors** using the button with the uploaded count and confirm the new logos appear alongside the existing logos. Reopen the modal and cancel to confirm the list stays the same. Use **Move up**, **Move down**, or **Remove** to manage the order and membership. **Use existing content** restores the original list. Removing the last sponsor hides the list after publishing.
4. Select **Preview edits** and switch between English and Indonesian and between desktop and mobile. Check the layout, text, images and ordering. Confirm the public site still shows the current version in a separate tab.
5. Select **Save Draft**, reopen the editor and verify the draft is present. Select **Publish** and verify Home, Landing, navigation and footer in a separate public tab. Confirm Landing redirects automatically. On desktop and mobile, confirm the previewed visuals and public navigation match.
6. Select **Restore Previous** and verify the public site returns to the prior content while the saved draft remains available. Try saving from a second editor tab with an older revision and verify that it asks you to reload.
7. In **System Settings → Copyright Configuration**, verify the legacy copyright can be saved and reloaded. A published bilingual copyright in **Website Content** takes precedence on the public site.
8. Try a JPEG, PNG or WebP image up to 700 KB. Verify sponsor uploads return a URL under the S3 `sponsorlogo/website-content/` location and general website image uploads return an HTTPS URL under the APCS media bucket’s `apcs-media/website/` prefix. Check the image renders in the corresponding page after publishing. Try an invalid URL and an oversized image and verify they are rejected.

For a local general image upload, configure a separate test bucket using `APCS_MEDIA_S3_BUCKET`. Existing published or restored Firebase image URLs continue to load. See the [media configuration](architecture.md#apcs-public-media-on-s3).

For a local sponsor upload, run the API with `APCS_FIRESTORE_MODE=emulator` and the configured AWS upload credentials. The file goes to the real S3 bucket and its URL is publicly readable. Draft and publish actions update the local Firestore snapshot. Upload a large white logo with a transparent background and confirm it fits inside a 96 × 64 px thumbnail and is visible against black in both the modal and the sponsor list. Use **Save Draft** and **Preview edits** to check the uploaded logo. [Local development setup](LOCAL_FIRESTORE.md).

In the test environment, check that the preview iframe can load the same-origin Home route. Editable website title and description update in the browser after the app loads. The server still serves the existing static metadata to clients that only read the HTML shell.

The later milestones cover page-specific About, Contact, Gallery, Achievers, Registration and ticketing editors. Existing layouts and data remain the public fallback where this editor has no override.
