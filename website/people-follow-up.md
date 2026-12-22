# People, trials, salary and follow-up

[← Overview](../overview.md) · **Who:** Administrators; assistants see their own salary

## Users

Open [Users](https://tzhsports.vercel.app/admin/users) as an administrator.

Search by name, email or phone number. You can enter phone digits with or without spaces. Select a filter such as **Coach** or **Missing phone** to narrow the list. Each filter shows how many accounts match your search. On a computer, select **Member**, **Phone**, **Points** or **Latest booking** to sort, and select the heading again to reverse the order. On a phone, use **Sort by**.

![Registered Users with search, role chips and sortable columns](../images/features/users-admin-stacked.jpg)

[See the phone layout](../images/features/users-admin-mobile.jpg).

<details>
<summary>1. Create a walk-in account with a phone number</summary>

1. Select **Add user**. Choose a country code and enter the phone number, or paste the full international number. Add the name and email if you have them.
2. Select **Create User**. A phone-only account appears as **Name pending** with "No email yet". Staff can select the account for bookings and enable the **Student** role for lesson assignment.
3. When the member wants website access, open their account, select **Edit**, add their email and name, and select **Save changes**. Ask the member to choose **Forgot password?** on the sign-in page. They can set a password through the email link and then sign in to the same account.

If you enter both a name and email when adding the user, the confirmation shows an initial password. Share it privately with the member.

</details>

<details>
<summary>2. Open an account to edit it, change roles or retire it</summary>

Select any row (or card on a phone) to open that person's panel.

- **Edit** changes the name, phone number and email.
- Tap a role to turn it on or off. It saves straight away.
- **Call** and **WhatsApp** open your phone or WhatsApp; nothing is sent automatically.
- **Recent activity** shows the latest records. **View all activity** opens their [Member Activity](member-activity.md).
- **Delete User** asks you to confirm. It retires a non-admin account's login and keeps its bookings, points and invoices.

![A member's panel with the Actions buttons](../images/member-panel/member-actions-mobile.jpg)

</details>

<a id="member-actions"></a>

<details>
<summary>3. Give points or vouchers, add stringing and record payment from one panel</summary>

Awaiting deployment. Open the member's panel and use **Actions**.

- **Points:** choose award or deduct, enter the points and a reason, then **Review**. Check the old and new balance and confirm.
- **Voucher:** choose an active voucher, add a note if useful, then **Give voucher**. Create vouchers first in [Vouchers](https://tzhsports.vercel.app/admin/vouchers).
- **New stringing:** the member's last string and tension are filled in. Enter the racket, choose a pickup day and **Save**. You return to the same panel.
- **Stringing & payment:** see the latest 10 jobs. **Mark Paid → Confirm payment received** records the money, awards points and prepares the invoice. Confirm only after receiving payment; it cannot be reversed.

The orange badge shows unpaid stringing. Select it to open the jobs.

![Unpaid stringing and Mark Paid in the member's panel](../images/member-panel/member-actions.jpg)

![Check the new balance before confirming points](../images/member-panel/points-review.jpg)

To change points for several members together, use [Points Management](commerce-rewards.md#points).

</details>

## Trial requests

Open [Trial Requests](https://tzhsports.vercel.app/admin/trial-requests). Review the answers, contact the applicant, and save status/notes. **Trial scheduled** requires date, exact time and active court; eligible applicants receive the scheduling email. Close requests that need no further action. This intake does not create a lesson seat automatically.

## Assistant salary

Open [Assistant Salary](https://tzhsports.vercel.app/admin/assistant-salary). Create an effective-dated hourly policy before assigning assistants in lesson details; avoid overlapping policies for the same scope. Choose a month to inspect assignments and totals. Assistants use [My Salary](https://tzhsports.vercel.app/my-salary). These are calculated assignment amounts, not evidence of salary payment.

For the country-code controls in preview, see [Enter a phone number](phone-numbers.md).

## Manual WhatsApp reminders

Open [WhatsApp Reminders](https://tzhsports.vercel.app/admin/reminders). Check the centre/bank settings, then upload CSV or paste rows with `user, phone number, total fee, lesson type` and optional `session count`. Review/fix flagged rows and each message; open WhatsApp and send manually. **Download enriched CSV** keeps the prepared output. This screen does not send automatically or mark fees paid.

![Admin task shortcuts](../images/features/admin-home.png)

![Assistant salary policies](../images/features/salary-admin.png)

![Trial request queue](../images/features/trial-admin.png)

![Manual reminder preview with fictional details](../images/features/reminders.png)
