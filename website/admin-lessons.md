# Lesson Management

[← Overview](../overview.md) · **Who:** Administrators

1. Open [Lesson Management](https://tzhsports.vercel.app/admin/lesson-fees). **Schedule** shows concrete lessons with court, time, fee and student count.
2. Choose **Create Lesson** or **Create Recurring Lesson**. Enter the schedule and students/assistants. Per-session lessons allow custom duration, fee and capacity; monthly-flat lessons use their configured values. A success message confirms the new lesson. If the date is before today, tick **I'm adding a past lesson on purpose** first, because past lessons are charged too. On [Schedule → Lessons](https://tzhsports.vercel.app/admin/schedule?tab=lessons), **Recurring Lessons** groups the series by start month; the current month opens first.

   ![Recurring lessons grouped by start month](../images/admin-quality/recurring-lessons-month-sections.jpg)

3. Click a lesson for settings, notes, students and assistants, then save. After **Save Changes**, choose **This lesson**, **This and upcoming lessons**, or **All lessons**, then **Apply changes**. A series save shows a warning about customized dates in scope, even when you only edit notes; choose **This lesson** to keep them.

   ![Series confirmation warning about a customized lesson date](../images/lesson-series-save-warning.jpg)

4. Use **Enrollment** for the selected date to add/remove students. Registered students need the student role; capacity and duplicates are checked. The bin button asks **Remove student from this lesson?** first; choose **Remove student** or **Keep student**. It cannot remove a student who has paid, sent a receipt, has attendance recorded or has replacement history: the message names the student, date and reason, and says "No changes were applied". Settle those through **Member Fees** or **Attendance** instead.
5. Use **Attendance** once a lesson ends. Record present, eligible absence or absence without replacement. If the centre cancels a class (before or after it), use **Centre cancelled**: see [Cancel a lesson because of the centre](#cancel-a-lesson-because-of-the-centre).
6. Work through **Attendance to review** using its period filters. A recorded row leaves the missing-attendance queue; **View account** opens Student Accounts.
7. Use **Member Fees** to search/sort accounts, open statements, review receipts or record an actually received offline payment. **Use outstanding** fills the current balance; the minimum payment is RM0.01 and amounts can have at most 2 decimal places.
   Use **Students** for student details, today's class reminders and class feedback: see [Lesson students](lesson-students.md).

8. Open [Replacement Tokens](https://tzhsports.vercel.app/admin/replacement-tokens) to find available live tokens or lifetime audit credits. Choose the replacement-booking action, select an eligible future lesson with space, and confirm the free replacement enrollment. Live tokens match the original lesson type and duration; audit credits follow their separate lifetime-credit workflow. Void a live token only after checking the reason.

**Expected:** Schedule, Enrollment and Attendance keep the selected date. The address bar keeps the tab and date (for example `?tab=attendance&date=2026-12-19`), so a refresh or a shared link opens the same view and date even on a device set to a different time zone; without a date the page opens on today in Malaysia time. On a phone, a small arrow at the right of the tabs shows there are more tabs to swipe to. Missing attendance is not proof of absence, and billing is based on enrollment. Eligible absence/centre cancellation can issue or restore replacement entitlements while retaining the original billable treatment. Replacement-funded sessions remain free.

For recurring lesson-fee payments and automatic loyalty awards, follow [Recurring payments and points](recurring-payments-points.md#recurring-lessons).

![Lesson management workspace](../images/features/lesson-management.png)

![Attendance review](../images/features/attendance.png)

![One-off lesson creation](../images/features/lesson-create.png)

![Replacement administration](../images/features/replacements-admin.png)

For external venues and times outside centre operating hours, see [Off-site lessons](offsite-lessons.md).


## Apply an action to a recurring series

**Awaiting deployment.** Open [Lesson Management → Schedule](https://tzhsports.vercel.app/admin/lesson-fees),
choose the date and click the lesson. The same window is available from
[Admin Schedule → Lessons](https://tzhsports.vercel.app/admin/schedule?tab=lessons).

Make your changes to settings, notes, students or assistants, then click **Save
Changes**. The window asks **Apply changes to which lessons?** Choose **This
lesson**, **This and upcoming lessons**, or **All lessons**, then click **Apply
changes**. **Back to editing** keeps your unsaved work. Each prompt requires a
fresh choice. Unrelated students and occurrence-specific assistants are kept.

To cancel instead, click **Cancel Lesson**. Choose the scope in **Cancel which
lessons?**, then click **Confirm cancellation**.
This releases the affected court times and keeps history. Cancelling upcoming or
all lessons also stops the series from generating more sessions; earlier lessons
remain when you choose upcoming. Cancellation does not save other pending edits.

If any lesson is full, conflicts or has protected payment, attendance, replacement
or salary history, the whole action is rejected. Nothing is partially saved.
Review the error and reopen a stale window before retrying. No refund or replacement
credit is created here; use **Attendance** for centre cancellations with replacement
entitlements.

![Recurring lesson action scope and confirmation on desktop](../images/lesson-scoped-actions-desktop.jpg)

![Cancellation confirmation on mobile](../images/lesson-scoped-actions-mobile.jpg)

## Cancel one lesson from the Admin Schedule list

**Awaiting deployment.** Role: admin. Open
[Admin Schedule → Lessons](https://tzhsports.vercel.app/admin/schedule?tab=lessons),
choose the date and find the lesson in the list. Click the red **Cancel lesson**
button (circle with a cross) at the end of its row.

The window **Cancel this lesson?** names the lesson type, date and time. Click
**Keep lesson** to leave it unchanged, or **Cancel lesson** to cancel it.

**Expected:** "Lesson cancelled" appears, the lesson leaves the list and its court
time is free. For a recurring lesson only that date is cancelled; to cancel more
dates, use **Details** and choose a scope as above.

The same rules as the lesson window apply. If a student has paid, sent a receipt,
had attendance recorded or holds a replacement credit from the lesson, the window
shows who and why, for example *Demo Mei has a paid lesson fee for the lesson on
Sat, 19 Dec 2026, so this change can't be made.* Nothing is cancelled. Sort out
the fee in Member Fees, or, if the centre is cancelling the class, click **Open
Attendance for this date** in the same window and use **Centre cancelled**.

![Cancel this lesson? confirmation on the Admin Schedule list](../images/schedule-cancel-lesson-desktop.jpg)

## Cancel a lesson because of the centre

**Awaiting deployment.** Role: admin. Use this when the centre cancels a class,
for example bad weather or the coach is unavailable, including classes students
have already paid for.

1. Open [Lesson Management → Attendance](https://tzhsports.vercel.app/admin/lesson-fees?tab=attendance)
   and choose the date (or follow **Open Attendance for this date** from the
   Admin Schedule cancel window).
2. On the lesson, click **Centre cancelled**.
3. Read **Centre cancel this lesson?**. It names the lesson, date and time and
   lists what happens: registered students are still charged and each gets a
   replacement credit (a student who booked with a credit gets it back instead),
   guests are removed with no charge, and the court time is released.
4. Click **Centre cancel lesson**, or **Keep lesson** to leave it unchanged.

**Expected:** "Lesson centre cancelled" appears with the number of replacement
credits issued and returned. The lesson leaves the day's list, each registered
student's attendance shows Centre cancelled, and their replacement credit
appears under Replacement Tokens. The action is recorded in the admin audit log.

![Centre cancel this lesson? confirmation in Attendance](../images/centre-cancel-lesson-desktop.jpg)
