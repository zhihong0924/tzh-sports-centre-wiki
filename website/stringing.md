# Stringing · quick guide

**Administrator**
[Open Stringing](https://tzhsports.vercel.app/admin/stringing)

For a complete example, follow [one customer visit from request through collection, feedback and follow-up](stringing-complete-visit.md).

<details>
<summary><strong>Receive customer requests</strong></summary>

**Incoming rackets.** Open **Requests**, find the customer and racket, then choose **Receive racket**. Check the actual received date, string fee and grommet fee. A matching catalogue string supplies a suggested price. Check the racket to determine the quantity. Choose **Grommet type** and enter **Grommet quantity** to fill the fee. The dropdown shows **Standard · 4 for RM1** and **High-quality · 2 for RM1**. Partial packs round up. You can enter the actual fee directly. Confirm with **Receive racket**. The job leaves Requests and appears under Received in Customers. Payment is still outstanding.

![Receipt with catalogue price and calculated grommet fee](../images/stringing/receive-racket-quantity.jpg)

</details>

<details>
<summary><strong>Publish pickup availability</strong></summary>

**Admin → Stringing → Pickup availability.** The page shows today's date and current week number. Choose a **WW** card. **Not set** means the week has no upcoming published slots. A **Set** card shows how many slots are published. **Editable through** shows the last Sunday inside the rolling 60-day window. The next week appears when its Sunday is inside the window. Publish an initial schedule here so customers can choose pickup slots.

![The calendar shows the last fully covered week](../images/stringing/pickup-availability-cutoff.jpg)

Under **Open a range**, choose the weeks and days, then pick a start and end time. The grid previews the openings immediately.

![A time range selected and ready to save](../images/stringing/pickup-availability-grid.jpg)

Under **Individual slots**, select a cell to open or close it. On a phone, swipe sideways to reach later days. **Closed · booked** keeps the existing appointment and prevents reuse when the racket is marked ready.

Select **Save changes** to apply the range and any cell edits. Use **Discard changes** to clear the draft. To close all unbooked slots for one week, select its **WW** card, then choose **Clear open slots → Save changes**. Booked slots stay booked.

![Clear the open slots for the selected week](../images/stringing/pickup-availability-clear-week.jpg)

![An unsaved cell edit and the Save changes button](../images/stringing/pickup-availability-cell-mobile.jpg)

To free a slot early, choose **Ready for pickup → Confirm change** on the completed racket. An upcoming slot reopens for another stringing request if it is still open. The original customer's pickup time stays on their job.

![Confirm Ready for pickup to free an upcoming slot](../images/stringing/ready-releases-stringing-slot.jpg)

</details>

<details>
<summary><strong>1 · Choose a customer</strong></summary>

**Add stringing → search member → select.** Search by name, email or phone.
The customer must have a registered account. Continue with the racket details in
the same form; selecting a member or cancelling does not create a record.
A red customer field means no account matched or a search result still needs
to be selected. Correct the search and choose a result to enable Save.

![Customer selection error](../images/stringing/invalid-customer-desktop.png)

![Search and select a registered customer](../images/stringing/direct-stringing-member-picker.png)

<a id="walk-in-without-name"></a>

**Don't know the name?** (awaiting deployment) Type the WhatsApp number → **Create account for "…"** → leave **Name** blank → **Create account**. The customer shows as **Name pending** and can receive WhatsApp updates. Add the name later in [Admin → Users](https://tzhsports.vercel.app/admin/users): search the number, open the customer and edit the name.

![Create a walk-in customer from a WhatsApp number](../images/stringing/walk-in-phone-only.png)

</details>

<details>
<summary><strong>2 · Add stringing</strong></summary>

<a id="add-stringing"></a>

**Add stringing → select a member → enter the racket name and tension.** Choose the model from **String**, then its **Colour**. White is selected first when that model has it. The catalogue price fills **String fee (RM)** and can be adjusted. Choose a **Grommet type** by its pack quantity and price, then enter the number used to calculate the fee.

For a returning customer, the string and tension from their last job are filled in. Change them if needed.

![Separate model and colour choices](../images/stringing/model-and-colour.png)

**String not listed?** Select **+ New string**, fill in **Model**, **Colour** and **Price (RM)**, then **Add string**. It is selected and its price fills the fee. Customers can also choose it.

![Add a new string without leaving the form](../images/member-panel/new-string.jpg)

Under **Pickup schedule (optional)**, select **Today**, **Tomorrow** or **In 3 days**, or enter a **Date**. Add any **Time (optional)**, such as 5:45 PM. Staff times never use a customer pickup slot, so they can fall outside published slots. Leave the date blank to save as **Unscheduled**. Select **Save**. Choose **View customer** in the confirmation to see all their jobs.

![Choose a pickup day in one click](../images/member-panel/pickup-buttons.jpg)

![Grommet pack price and calculated fee when adding stringing](../images/stringing/admin-grommet-pack-price.jpg)

![Saved date-only pickup on a phone](../images/stringing/staff-date-only-saved.jpg)

</details>

<details>
<summary><strong>3 · See all jobs under a customer</strong></summary>

**Customers → View stringing.** Each racket visit has its own row, including
completed jobs. **Total spent** at the right above the job rows adds all confirmed
stringing and grommet payments, including paid jobs removed from the list. Unpaid
jobs are excluded. Check string/tension, separate fees, payment, received date,
and status. The **Feedback** column shows **No feedback** or an underlined **View feedback**
action to read that visit’s response. **Message** and **Details** have
separate columns. Use **View feedback** on the customer header to read all their
responses, with racket details and service dates. Use **Message** on a row to prepare a message
for that job; opening the composer does not send it. Open **Details** for that specific job; **Edit stringing**
can correct its racket name while it is unpaid and open.
In **Edit stringing**, change the pickup date or time, clear the time to keep the date only, or select **No pickup date** to remove it.

**Set or change timing later:** open **Details → … → Edit dates**, update the date or time and **Save**. Paid open jobs can be rescheduled here. For a collected or cancelled job, keep the original time or make a date-only correction. A blank received date keeps the recorded date.

For paid or completed jobs, use **Details → … → Edit**, enter the
correct racket/string names and a reason, then **Save correction**. The change
is audited; payment amounts and issued invoices stay unchanged. A typo stops
appearing in suggestions once no other job uses it.

![Correct names on a paid or completed job](../images/stringing/correct-job-names-desktop.png)

![Name correction on mobile](../images/stringing/correct-job-names-mobile.png)

![Each stringing visit listed directly under its customer](../images/stringing/job-feedback-customer-jobs-desktop.png)

![Stringing jobs on mobile](../images/stringing/job-feedback-customer-jobs-mobile.png)

![Read the feedback for one job](../images/stringing/job-feedback-response-desktop.png)

</details>

<details>
<summary><strong>4 · Change status</strong></summary>

**Details → status dropdown → choose → confirm.**

Received → In progress → Ready for pickup → Collected.
Status changes do not send WhatsApp or record payment.

<a id="ready-for-pickup"></a>

**Ready for pickup** without a pickup date: choose the day and time in the same box, then **Confirm change**. Keep **Open the WhatsApp message next** ticked to see the message with that date. Select **Open WhatsApp** and send it yourself.

![Set the pickup date while marking a racket ready](../images/member-panel/ready-pickup-date.jpg)

![Job details with status and payment controls](../images/stringing/job-first-details.png)

</details>

<a id="pickup-time"></a>

<details>
<summary><strong>5 · Daily routine</strong></summary>

- Open **Timetable → Today**. **Time** shows the pickup time in Malaysia, such as **6:00 PM**. A dash (—) means no time was entered. A date-only pickup stays on the selected day.
- The [Approvals pickup schedule](approvals.md#pickup-time) shows the same list.
- Use **Mark Paid** for unpaid jobs. Paid jobs show their invoice link.
- Update status as work finishes and use **Messages** for customer updates.
- Check **Feedback** for replies and **Follow-ups** for due reminders.

<a id="record-full-payment"></a>

**Reset filters** clears the customer search and all three filters. Paid invoice
links show the reference only, such as **TZH-0060**.
Invoice links align with **Mark Paid** in the Payment column.

**Payment received?** In the timetable Payment column, choose **Mark Paid** →
review the fees and payment date → confirm full payment. The same button is on
mobile job cards and in job Details. Confirming records money received and awards
points. A brief confirmation appears and the row shows its invoice link. Progress
stays unchanged. Cancel records nothing. If the invoice is unavailable, use
**Retry invoice**.

<a id="payment-name-required"></a>

**Customer shows as Name pending?** (awaiting deployment) Enter **Customer name** → **Save name** before confirming, and the invoice is created as usual. You can also confirm the payment first, then choose **Retry invoice** and add the name.

![Add the customer's name while confirming payment](../images/stringing/payment-name-required.png)

![Date-only and timed pickups on a phone](../images/schedule-collection/pickup-mobile.png)

![Paid jobs show the invoice link](../images/stringing/timetable-paid-invoice-desktop.png)

</details>

<details>
<summary><strong>6 · Calendar</strong></summary>

Choose a date in the daily date box to update the schedule immediately, or use
the arrows / **Today**.
The daily date controls appear together; the month grid below provides an overview.
**Monthly collected** counts jobs actually collected in the displayed month, using
Malaysia time. Today and Next 7 days show scheduled pickups.

![Monthly collected summary](../images/stringing/monthly-collected-desktop.png)

![Monthly collected on mobile](../images/stringing/monthly-collected-mobile.png)
Scroll below the daily list. **Click a date or any job inside it** to select that
day and return to its table; red shows overdue work. Use the table’s **Edit**
button to edit a job.
Completed pickups stay visible. On desktop, **drag an unpaid open item → review →
Save** to reschedule; on mobile, use the daily **Edit** action.

![Monthly overview with overdue and completed pickups](../images/stringing/quick-calendar.jpg)

![Single daily date toolbar](../images/stringing/timetable-date-toolbar.png)

![Calendar job selection returns to that day's table](../images/stringing/calendar-open-day.png)

</details>

<details>
<summary><strong>7 · WhatsApp updates, stage by stage</strong></summary>

**Details → Message → Stage:**

| When | Choose |
| --- | --- |
| Received / in progress, payment pending | First payment reminder |
| Still unpaid, another reminder needed | Second payment reminder |
| Payment recorded | Paid confirmation |
| Racket ready | Ready for pickup |

Choose language → review preview → **Open WhatsApp → send → Mark as sent**.
Language is remembered per customer. Sent stages can be resent.

![Choose message stage, language and preview](../images/stringing/quick-whatsapp-stage.jpg)

WhatsApp needs a valid account phone; **Copy message** also works without one.

</details>

<details>
<summary><strong>8 · WhatsApp feedback request</strong></summary>

For a collected job: **Message → Stage: Feedback request → Prepare feedback link**.
Expand **Prepare feedback message**, review it, then copy or open WhatsApp.
After sending, use **Mark as sent**. Opening the composer does not send anything.

Each job accepts one response. Retrying uses the same link; an old response cannot
make a later job look reviewed. Racket name remains part of the job.

**View feedback** on the customer header opens all responses, newest first, with
racket/string/tension and service dates. This window is for reading only; it has
no invitation creation or link-management actions. Earlier responses whose job
was not recorded remain labelled as earlier feedback.

![All feedback from one customer](../images/stringing/job-feedback-history-desktop.png)

![Feedback history on mobile](../images/stringing/job-feedback-history-mobile.png)

**Feedback → Received** also lists responses. **Awaiting → Message** opens the
specific job's composer. Removing a job retains its response in admin history.

</details>

<details>
<summary><strong>9 · WhatsApp reminder for the next stringing</strong></summary>

**Follow-ups → Send reminder → Message → Open WhatsApp → send → Mark as sent.**
Or open **job Details → … → Restring reminder**.

Default: **45 days after collection**. Change the interval or disable it in
**Settings**. Each job has its own reminder; a newer job does not replace it.
Marking the reminder sent closes only that job’s follow-up.

Disabled reminders show **Reminder settings** so you can enable them again.

Filter by **Due** (today or overdue), **Upcoming** (future reminders),
**Contact done** (manually marked as sent), or **Disabled** (switched off).
Opening WhatsApp alone does not mark contact done.

![Stringing follow-up filters](../images/stringing/follow-up-filters.png)

![Reminder settings for one stringing job](../images/stringing/job-first-reminder.png)

</details>





Customer requests may leave string model and tension blank and show **Needs advice**.
Discuss the setup with the customer, then use **Details → Edit stringing** to save the agreed
string, tension and fees before starting work or recording payment.

Stage, Payment and Feedback filters narrow the jobs shown inside each customer.
For example, **Stage → Requested** shows only requested jobs; **Reset filters**
restores all visits. **Total spent** remains the customer’s lifetime paid total.

![Only jobs matching the selected stage](../images/stringing/customer-stage-filter.png)

<details>
<summary>Open stringing work from Admin actions</summary>

**Role: Admin.** Open the bell in the navbar, then choose:

- **New stringing requests** to review incoming jobs.
- **Stringing work due / overdue** for jobs still to string with pickup today or earlier.
- **Unsent stringing feedback** to prepare a collected job’s feedback request with **Message**.
- **Stringing follow-ups due / overdue** to open **Follow-ups → Due**.

Resolve the work in the linked screen and the bell count updates on refresh.
After sending in WhatsApp, click **Mark as sent**. A reminder then shows **Contact done**. Opening
WhatsApp alone does not mark a message sent. Feedback already sent and waiting
for the customer does not appear as unsent.

![Stringing queues in Admin actions](../images/stringing/admin-actions.png)

![Admin actions on mobile](../images/stringing/admin-actions-mobile.png)

</details>

<details>
<summary><strong>Manage string models, colours and prices</strong></summary>

<a id="manage-strings"></a>

**Admin → Stringing → Strings & prices.** View each string’s photo, model, colour
and price together. Missing photos show **Image unavailable**. Previous shop
stringing choices are now in this catalogue.
Create service choices here; create merchandise listings in Shop. Past shop
orders remain in their order history.

1. Choose **Add string**.
2. Enter the **Model**, for example **Yonex BG80**, its **Colour**, for example
   **White**, and **Price (RM)**. Add each colour as its own entry.
3. Choose a **Catalogue photo** (up to 4 MB) to show it in the customer photo picker. Use the same field in **Edit** to replace it.
4. Leave **Available to customers** checked and choose **Save**.

![Manage the string catalogue](../images/stringing/admin-catalog-desktop.png)

Use **Edit** to change the name or price. Uncheck **Available to customers** and
save to hide a choice; check it again to make it available. Customers see updates
when they refresh their request form. Saved jobs and invoices keep their recorded
details. Staff still confirms the final fee and any grommet charges after inspection.

![Edit or hide a string on mobile](../images/stringing/admin-catalog-photo-editor.png)

![String catalogue on mobile](../images/stringing/admin-catalog-mobile.png)

</details>


<details>
<summary><strong>Check Codex reminder sent status</strong></summary>

**Scheduled sending requires supervised WhatsApp setup.**
Codex uses the existing **Mark as sent** status in **Message**. It skips messages
already marked sent. If a send was not recorded, a later run can retry; check
WhatsApp when unsure because this may produce a duplicate. There is no separate
recovery panel. Run one sender at a time.

![Existing message and sent status](../images/stringing/reminders-sent-status-desktop.jpg)

See [Stringing reminders with Codex](../mcp/stringing-reminders.md) to put waiting periods in the scheduler prompt and arrange supervised setup.

</details>
