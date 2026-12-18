# Court operations

**Administrator** · [Schedule → Bookings](https://tzhsports.vercel.app/admin/schedule?tab=bookings)

The contact shortcuts, drag controls, review search, month filter, inline fees and group assignment update are awaiting deployment.

<details>
<summary><strong>1 · Book a court</strong></summary>

1. Pick a date and check **Operating**. If the centre closes at 11 PM, bookings can end at 11 PM. To extend that day, use **Edit Operating Hours** first.
2. Choose **Add Booking** or **Add Recurring**. Select a member or enter guest details, then check the sport, court and time. For a series, choose the dates, repeat pattern and payment requirement.
3. Check payment before saving. Mark a booking paid only when you have received the money.

A one-off booking normally needs an hour. A [30-minute booking](30-minute-court-bookings.md) fits only between two occupied slots on the same court. Opening and closing boundaries don't count.

</details>

<a id="check-who-booked"></a>

<details>
<summary><strong>2 · Check who booked</strong></summary>

Click a one-off or recurring block. Check the name, **Member** or **Guest** tag, phone, date, time and payment. Tap the phone number to call.

Click a member’s name or **View member activity** to see bookings, lessons and payments. **← Back to schedule** returns to the same day. Guests have no activity page.

![Member name, phone and activity link above Change Time](../images/schedule-collection/booking-contact.png)

</details>

<a id="move-a-booking"></a>

<details>
<summary><strong>3 · Move a booking to another time</strong></summary>

1. On today’s timetable or a future date, drag the dotted handle on a confirmed booking up or down the same court. Release at the dashed **Start at** line. You can also tap the handle or focus it and press Enter.
2. Check **New start time**. Click **Save Time** or **Back** to leave the booking unchanged.

The court, date and duration stay the same. A one-off keeps its charge. For an unpaid recurring booking, the new rate applies to this date only. Check the fee under **Payment** before [recording payment](recurring-payments-points.md#recurring-court-bookings). Members can [check the new time](court-bookings.md#changed-times) in **My Bookings**. To change several dates, click the block and use **Change Time**.

![Dashed start guide on Court 1](../images/schedule-collection/move-court.png)

![Review the new time before saving](../images/schedule-collection/move-review.png)

</details>

<a id="review-search"></a>

<details>
<summary><strong>4 · Look up an approved, rejected or cancelled booking</strong></summary>

In **Court Booking Reviews**, choose **Approved** or **Rejected / Cancelled**. Pick a booking month or **All Dates**, then search by name or phone. Check the number under the customer’s name before opening **Details**.

![Approved court booking found by member name](../images/schedule-collection/review-search.png)

To check a new receipt, use [Approvals](approvals.md).

</details>

<a id="recurring-month"></a>

<details>
<summary><strong>5 · Find an active recurring booking</strong></summary>

**All Recurring Bookings** opens on this month. Find the member and click **View bookings**. December shows the November booking below because it continues into January.

Choose another **Month** to check that period. **This month** brings you back. **All months** shows current and upcoming bookings.

Narrow by **Day**, **Court**, **Payment** or **Search**, then open **View bookings**. Check the series total under **Payment**. Open **Occurrences** for the session limit, rates, changed times and individual dates. Click the member’s name to open their activity. Guests have no activity page. Each row shows its original start and end dates. Check the selected rows before a bulk action.

![December results include an earlier series that is still active](../images/schedule-collection/recurring-month.png)

**On a compact desktop** · Awaiting deployment

Find **Occurrences**, renew, payment and deactivate together on the right. Hover over an icon to check its action before clicking.

![Recurring court actions at a desktop width of 1024 pixels](../images/schedule-collection/compact-court-actions.png)

**On a phone** · Awaiting deployment

Choose a sort field above the contacts and tap the arrow to reverse the order. Tap **View bookings**, then **Occurrences** for individual dates. **Mark Paid** records a counter payment after confirmation. **Deactivate** stops the series. To cancel one date, use **Cancel** beside that date.

![Phone view of the court fee, booking actions and individual dates](../images/schedule-collection/mobile-recurring-court.png)

Renewing creates an unpaid cycle. See [Recurring payments and points](recurring-payments-points.md#recurring-court-bookings).

<a id="assign-guest"></a>

**Assign a guest to a member** · Awaiting deployment

Click **Assign User (5)** on the guest row, search for the member and check the phone number. The count includes every current and upcoming booking for that contact, even on other days or hidden by filters. For example, two Friday and three Sunday bookings move together.

Click **Assign 5 Bookings** to confirm. If any booking fails, none move. Past rules, payments, invoices and points stay unchanged.

![Review five bookings before assigning the guest](../images/schedule-collection/assign-all.png)

</details>

<a id="cancel-a-recurring-booking"></a>

<details>
<summary><strong>6 · Cancel a recurring booking</strong></summary>

1. Open a recurring block for today or a later date. Choose **Cancel**. The selected **Change Time** or **Cancel** tab is blue.
2. Check the scope and the list of dates.

| Choice | Dates removed from the timetable |
|---|---|
| **This occurrence** | The date you clicked |
| **This and upcoming occurrences** | That date and every later date |
| **All occurrences** | Every date, including earlier dates |

3. Click **Cancel Booking**. For multiple dates, confirm **Yes, Cancel These Dates** or **Yes, Cancel All Dates**. This frees the court. Members receive an email. Guests have no account email.

![Cancellation scope and affected dates](../images/schedule-cancel/recurring-cancel-scopes.jpg)

For paid dates, refund at the counter. Points and invoices stay unchanged. After the refund, choose **Occurrences** or **Past Recurring Bookings → Cancelled dates** and click **Mark Refunded** for that date.

![Cancelled dates with a recorded refund](../images/schedule-cancel/cancelled-dates-refunds.png)

</details>

<details>
<summary><strong>7 · Cancel a one-off booking</strong></summary>

Click the booking and choose **Edit → Cancel Booking**. Confirm to release the court. Cancellation reverses awarded points up to the available balance. Handle any refund at the counter.

</details>
