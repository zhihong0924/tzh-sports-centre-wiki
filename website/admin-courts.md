# Court operations

[← Overview](../overview.md) · **Who:** Administrators

1. Open [Schedule → Bookings](https://tzhsports.vercel.app/admin/schedule?tab=bookings), pick a date and inspect the timetable. Create a one-off booking through its booking-creation control; check the member/guest, court, sport and time before saving. Admin-created settled bookings record payment already received.
2. In **Court Booking Reviews**, review pending receipts. Check the detail/receipt and displayed points before confirming approval or rejection.
3. Use **Approved**, **Rejected / Cancelled** and their booking-month filters to find records. For an agreed test booking, open **Details → Edit → Cancel Booking** and review the Yes/No confirmation. Cancellation releases slots, reverses awarded points up to the available balance and records no refund.
4. In recurring bookings, create a rule with its dates, recurrence, court, time and payment requirement. Expand a member with **View bookings** for rule actions and **Occurrences**. Bookings are grouped by start month (**Starts Dec 2026**, with a count); the current month opens first. Use **Day** to show only the rules that run on, for example, Monday.

   ![Recurring bookings grouped by start month](../images/admin-quality/recurring-bookings-month-sections.jpg)

   ![Day filter set to Monday](../images/admin-quality/recurring-bookings-day-filter.jpg)

5. Click a recurring timetable block. Check who booked on the card at the top (see [Check who booked](#check-who-booked)), then choose **Change Time** or **Cancel**, then pick **This occurrence**, **This and upcoming occurrences**, or **All occurrences** and confirm. See [Cancel a recurring booking](#cancel-a-recurring-booking).
6. Use renewal/deactivation or selected bulk actions as needed. Renewals create a new unpaid cycle. **Assign User** links the latest active guest cycle to a chosen account; it does not transfer older history or backfill points.

**Expected:** Conflicts and operating-hours checks can prevent saving. Deactivation stops the rule; cancelling one occurrence affects the selected date/scope. Review scope and payment state before confirming.

**Closing-time selection (awaiting deployment):** Check the schedule's
**Operating** line before creating a booking. An 11:00 PM close allows
11:00 PM as the end time, but excludes 11:30 PM and midnight. To book later,
use **Edit Operating Hours** to extend the selected date's closing time first.
A midnight close offers 11:00 PM, 11:30 PM and 12:00 AM as end times.

For receipt approval, counter settlement and automatic loyalty awards, follow [Recurring payments and points](recurring-payments-points.md#recurring-court-bookings).

![Approved booking review](../images/2026-10-12-13/booking-reviews.png)

## Check who booked

**Awaiting deployment.** [Schedule → Bookings](https://tzhsports.vercel.app/admin/schedule?tab=bookings), administrators.

Click any booking on the timetable, one-off or recurring. The card at the top shows:

- the name, with **Member** or **Guest**
- the phone number (tap to call); **No phone** or **No name** when the booking has none
- court, **One-off** or the repeat (for example **Every Sunday**), date and time
- **Paid**, **Unpaid**, **Exempt** or **Cancelled**

For a member, **View member activity** opens their bookings, lessons and payments. **← Back to schedule** returns to the same day. Guests have no activity page.

![One-off booking card with phone and View member activity](../images/schedule-cancel/one-off-booking-card.jpg)

## Cancel a recurring booking

[Schedule → Bookings](https://tzhsports.vercel.app/admin/schedule?tab=bookings), administrators.

1. Click the recurring block on the timetable, then **Cancel**.
2. Choose what to cancel:

   | Choice | Cancels |
   |---|---|
   | **This occurrence** | Only the date you clicked |
   | **This and upcoming occurrences** | That date and every later date |
   | **All occurrences** | Every date of the booking; past dates also leave the schedule |

3. Check the dates listed under the choices, then click **Cancel Booking**. For more than one date, confirm with **Yes, Cancel These Dates** or **Yes, Cancel All Dates**. The court time becomes free. Members get a cancellation email; guests have no account, so no email is sent.

Only today and later dates can be cancelled. If you open a past day, the dialog says the date has passed.

![Cancelling all dates, with the dates listed and the confirmation](../images/schedule-cancel/recurring-cancel-scopes.jpg)

**Paid bookings:** no refund is made automatically and points and invoices do not change. The member is asked to collect the refund at the counter. After refunding, open the booking's **Occurrences** (or **Cancelled dates** under **Past Recurring Bookings**) and click **Mark Refunded** for that date. Unpaid bookings have nothing to refund.

![Cancelled dates with one refunded](../images/schedule-cancel/cancelled-dates-refunds.png)

One-off bookings keep a single cancel: click the booking, then **Edit → Cancel Booking**.

## 30-minute bookings

**Available:** One-off court bookings require at least one hour for
either sport unless the selected half-hour is surrounded by occupied slots on
the same court/date. This check also applies to admin creation. Check the
schedule before saving; opening and closing boundaries do not qualify. A paid
half-hour member booking earns points from its actual half-hour payment.

Try the [30-minute court booking test guide](30-minute-court-bookings.md).
