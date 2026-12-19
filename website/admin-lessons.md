# Lesson Management

**Administrator** · [Lesson Management](https://tzhsports.vercel.app/admin/lesson-fees) · [Schedule → Lessons](https://tzhsports.vercel.app/admin/schedule?tab=lessons)

<a id="create-a-lesson"></a>

<details>
<summary><strong>1 · Create a lesson</strong></summary>

1. In **Lesson Management → Schedule**, choose a date. **Schedule**, **Enrollment** and **Attendance** keep that date when you switch or refresh. On a phone, swipe the tabs for more options.
2. Choose **Create Lesson** or **Create Recurring Lesson**. Add the time, venue, students and assistants. Per-session lessons allow custom duration, fee and capacity. Monthly-flat lessons use their configured values.
3. Check the fee and save. Past lessons also incur charges, so tick **I'm adding a past lesson on purpose** only if the date is correct.

![One-off lesson creation](../images/features/lesson-create.png)

**From the timetable** · In [Schedule → Lessons](https://tzhsports.vercel.app/admin/schedule?tab=lessons), click an empty slot. **Add Lesson** opens with that court and start time. Court bookings show on this tab for reference only.

![Add Lesson opened from an empty slot](../images/schedule-quick-fixes/add-lesson-from-slot.jpg)

A guest name you typed but did not **Add** is still enrolled when you save. If the lesson is full or the phone has no country code, a message names the guest and nothing is saved.

For external venues or times outside centre hours, see [Off-site lessons](offsite-lessons.md).

</details>

<a id="find-recurring-lessons"></a>

<details>
<summary><strong>2 · Find a recurring lesson</strong></summary>

**Schedule → Lessons → Recurring Lessons** opens on this month. A series that started in November and continues into January appears in December. Pick another **Month**, use **All months** for current and upcoming lessons, or choose **This month** to return.

Use **Day**, **Enrollment payment** and **Search** together. Search by student name or phone, lesson type, court, venue, repeat pattern, time or note. **Member fees** means the student is billed separately. A series can match several payment filters. Changing filters clears hidden selections.

Check the fee, capacity and period in the row. Click **Occurrences** for the duration, limit, full notes and students on each available date, including dates outside the selected month.

**On a phone**

Choose a sort field above the lessons and tap the arrow to reverse the order. Tap **Occurrences** on a lesson card to see the dates and students. **Renew** and **Deactivate** apply to the whole series.

![Mobile lesson card with fee, capacity, dates and students](../images/schedule-collection/mobile-recurring-lesson.png)

![December shows a November series with session dates and students expanded](../images/schedule-collection/recurring-lessons.png)

</details>

<a id="move-a-lesson"></a>

<details>
<summary><strong>3 · Move one lesson</strong></summary>

1. Open **Schedule → Lessons** for today or a future date. Drag the dotted handle of a scheduled lesson within its court. Release at **Start at** or tap the handle to choose a time.
2. Check the time, then choose **Save Time** or **Back**.

Only this session moves. The date, court, duration and fee stay the same. A dashed preview needs a scheduled lesson first. A paid enrollment or a linked receipt can prevent a time change.

![Dashed start guide below a lesson on Court 2](../images/schedule-collection/move-lesson.png)

</details>

<a id="apply-an-action-to-a-recurring-series"></a>

<details>
<summary><strong>4 · Edit a lesson or cancel several dates</strong></summary>

Click the lesson in **Lesson Management → Schedule** or **Schedule → Lessons**.

- To edit settings, notes, students or assistants, click **Save Changes**. Check the warning about customized dates, choose **This lesson**, **This and upcoming lessons** or **All lessons**, then **Apply changes**. **Back to editing** keeps your draft.
- To cancel, click **Cancel Lesson**, choose the scope and click **Confirm cancellation**. This discards unsaved edits. Cancelling upcoming or all lessons stops new sessions for that series.

Check the dates first. One conflict or protected record blocks the whole action. Apply the [counter refund steps](#cancel-one-lesson-from-the-admin-schedule-list) for any paid dates.

![Lesson scope and confirmation](../images/lesson-scoped-actions-desktop.jpg)

</details>

<a id="cancel-one-lesson-from-the-admin-schedule-list"></a>

<details>
<summary><strong>5 · Cancel a lesson and handle a counter refund</strong></summary>

1. Open [Schedule → Lessons](https://tzhsports.vercel.app/admin/schedule?tab=lessons). Pick the date and click **Cancel lesson** at the end of the row.
2. Check the lesson, date and time. Choose **Keep lesson** to go back or **Cancel lesson** to release that court time. For a recurring lesson, only this date is cancelled.
3. If paid, handle the refund at the counter. The website keeps the payment history, points and invoices unchanged. It issues no automatic refund or replacement credit. Affected members can check [My Lessons → Cancelled lessons](lessons.md#cancelled-lessons).

![Single lesson cancellation and counter refund instructions](../images/schedule-collection/cancel-lesson.png)

An unresolved receipt, attendance, replacement credit, recorded revenue or accrued salary can block cancellation. Read the reason before trying again.

</details>

<a id="cancel-a-lesson-because-of-the-centre"></a>

<details>
<summary><strong>6 · Cancel a class and issue replacement credits</strong></summary>

Use this separate option when the centre cancels a class and registered students should keep the charge and get a replacement.

1. Open [Attendance](https://tzhsports.vercel.app/admin/lesson-fees?tab=attendance) and choose the date.
2. Click **Centre cancelled**, check the lesson and choose **Centre cancel lesson** or **Keep lesson**.

The court is released. Registered students get a replacement credit or their original credit back. Guests leave without a charge. The confirmation shows the credits issued and returned.

![Centre cancellation confirmation in Attendance](../images/centre-cancel-lesson-desktop.jpg)

</details>

<a id="manage-fees"></a>

<details>
<summary><strong>7 · Manage students, attendance and fees</strong></summary>

- **Enrollment** → add students for the selected date. Registered students need the student role. Use the bin button and **Remove student** or **Keep student**. A payment, receipt, attendance record or replacement history can prevent removal.
- **Attendance** → after the lesson, record present, eligible absence or absence without replacement. Use **Attendance to review** and **View account** for missing records. Billing follows enrollment.
- **Member Fees** → **Outstanding** is the full unpaid balance, including lessons already scheduled. **Classes** and **Charges** cover the month in their headings, such as *Dec 2026*. On a phone, each member is a card with **Record payment** on screen. Review statements and receipts. For money received offline, enter the amount or **Use outstanding** for the balance. Confirm only after payment. The minimum is RM0.01.

![Attendance review](../images/features/attendance.png)

![Member Fees with the month in the Classes and Charges headings](../images/schedule-quick-fixes/member-fees-month.jpg)

See [Lesson students](lesson-students.md) for reminders and feedback, and [Recurring payments and points](recurring-payments-points.md#recurring-lessons) for payments.

</details>

<details>
<summary><strong>8 · Book a replacement</strong></summary>

Open [Replacement Tokens](https://tzhsports.vercel.app/admin/replacement-tokens). Choose a live token or lifetime audit credit, select an eligible future lesson with space and confirm. Live tokens match the original type and duration. Replacement-funded sessions remain free.

![Replacement administration](../images/features/replacements-admin.png)

</details>
