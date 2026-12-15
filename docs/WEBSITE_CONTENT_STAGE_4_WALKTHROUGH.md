# Website Content stage 4

Use a test environment with the matching frontend and backend. Open **Admin Dashboard → Website Content** with a whitelisted account.

## Gallery

1. In **Gallery albums**, verify the current album names, years, headings and subtitles. Edit a label and reorder an album. Renaming the album preserves the identity used by its existing media feed.
2. Use **Load current album media** if you want to edit its existing photos or direct video file URL. Verify the photos match the selected album. Add a caption in both languages, move a photo and preview the gallery. Captions appear when the photo is opened. **Use media feed** restores the automatic photo feed for that album. You can add a cover, add an album, or remove an album from the public list.
3. Save a draft, check that it is private, and verify that the published order and media appear on the public Gallery after publishing. Check an empty album and a failed media URL in test data.

## Achievers

1. Verify the existing headings, highlight artwork, Sapphire cards and Gold, Silver and Bronze links are present. Edit a Sapphire card and reorder it.
2. In **Diamond profiles**, select **Load current Diamond profiles** to start with the existing public directory. Editing and publishing that list creates a curated public list. **Use existing content** returns it to the live directory. Check the public event and city filters after publishing a test edit.
3. Verify photos, event labels, video links and grouped award links in both language previews. These editors update the website content snapshot. The scoring and award records keep their existing workflow.

## Registration and login

1. In **Registration**, review the current heading, artwork and closed notice. Test an English and Indonesian notice, an instructions paragraph, a displayed deadline and the support link. The displayed deadline is informational. Registration availability continues to use the existing System Settings toggle.
2. In **Registration rules and fee documents**, use a test link for one instrument category. Confirm its rules link matches the selected category. Enable **Show fee link on registration page** for a test category and verify publishing the option displays the fee PDF link. The PDF link does not supply prices to checkout.
3. Open the Registration draft preview and verify that it cannot submit. With test registration open, check the published instructions. With it closed, verify the published notice and legacy System Settings fallback. Use only a test registration when checking waiting-for-payment and success messages. Confirm the existing amount, invoice link and recorded status remain authoritative.
4. Open **Login** in preview and check editable portal headings. Existing sign-in and jury access rules still apply.
5. Restore the prior published snapshot.

The Playwright registration fixture covers the published closed notice and support link. Existing form selectors remain in place. Browser verification is assigned to the owner.
