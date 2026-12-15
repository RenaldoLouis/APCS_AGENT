# Competition ticket sales and changeover

Step 6 supports competition events through the existing public ticket link. Use a test environment for this walkthrough with two event IDs, test registrations and a pending test booking on the first event.

## Prepare the new competition

1. In **Ticket Settings → Event drafts**, open the new competition draft, complete its checklist, and save. Choose **Prepare competition event**. The event starts with empty sessions and no seat inventory. Its public checkout remains closed until staff open sales.
2. In **Performer Sessions**, use **Work on event → Load event** to select the new ID and add the performance slots. Select the same ID in **Session Assignment**, build and link the groups from registrations already associated with the event, then publish. Choose **Generate numbered seats** and **Verify seats and mark ready**. The readiness check verifies the published performer assignments, session layout, numbered inventory and venue pricing.
3. Use the event picker in **Ticket Settings** for prices and the optional performance seat-selection add-on. Use **Orchestra Settings** for the venue, time and orchestra quota where the event offers orchestra attendance. Use **Seat Occupancy** with the same event ID to confirm the generated inventory. These pickers select the event within each screen.
4. Under **Event drafts**, the prepared event still lets you update its title, Jakarta sale dates, eligibility, branding and buyer message. The prepared venue blueprint stays tied to the competition plan. An empty eligibility schedule allows both buyer paths during the configured sale dates.

## Change over the public link

1. Under **Event drafts → Competition sales**, check the current public ticket event. Enter the new ID and choose **Check readiness**. Before the schedule is ready, confirm that the panel explains what remains and that opening is blocked.
2. From a buyer tab with an old cart open, note the old event and seat. In the admin tab choose **Switch ticket sales**. Opening can be done before the start date. Buyers will see the closed message until Jakarta reaches the start date.
3. Open a fresh buyer tab and check the new event title and the intended buyer types. Submit the old cart and verify it asks for a refresh and creates no new booking, hold or invoice. Test with an admin sale pause and then resume. Repeat a simultaneous change from two admin tabs and confirm the stale tab must refresh.
4. Complete or reconcile the old pending booking using its original booking ID. In **Public Customers** and **Ticket Redemption**, select the prior event and verify the paid booking, saved venue and ticket details, and correct export. No booking reassignment is needed.
5. To return the public link to a previously opened competition, enter its event ID, check readiness and confirm the switch. Use **Pause sales** to stop new purchases immediately while keeping the selected event visible in the controls. Historical bookings remain available for payment and staff servicing.

The registration and jury event continues to use the existing global event setting. Before the first explicit sale change, existing legacy checkout follows that setting. If you need to change the registration event while keeping an older sale available, first pin the current selling event by confirming **Open ticket sales** for it. If you wish to stop that sale, use **Pause sales** instead. Deploy the backend, Firestore rules and frontend together before exercising the changeover controls. See the [Gala walkthrough](GALA_GENERAL_ADMISSION_WALKTHROUGH.md) for the general-admission rehearsal.
