# Send today's WhatsApp messages

**Role:** Administrator · **Page:** [WhatsApp Reminders](https://tzhsports.vercel.app/admin/reminders)

Everything due today sits in four tabs. Each tab shows how many messages are ready. The page opens on **Courts** (awaiting deployment; until then it opens on **Lessons**, with Courts last).

| Tab | Messages |
|---|---|
| **Courts** | Court booking reminders (bookings today), court booking feedback (last 7 days), feedback received |
| **Lessons** | Class reminders (classes today), lesson feedback (last 7 days), lesson fee CSV tool at the bottom |
| **Social games** | Game reminders (games today), game feedback (last 7 days) |
| **Stringing** | Payment reminders, ready for pickup, paid confirmations, feedback requests, restring reminders |

Feedback and other after-the-event messages stay on the page for 7 days.

![Lessons tab with class reminders and a guest without a number](../images/daily-messages/lessons-desktop.jpg)

<details>
<summary>1. Send a section one by one</summary>

1. Open a tab and click **Send (n)** on a section, or **Send** on one person.
2. Check the language and message. You can edit it.
3. Click **Open WhatsApp** (or **Copy message**) and send it in WhatsApp.
4. Back on the page, click **Mark as sent & next**.

Opening WhatsApp does not record anything; only **Mark as sent** does. Sent people move to **Show sent**. If another admin already sent it, the window says so. Stringing checks the customer’s number and feedback link when you open WhatsApp and when you mark the message as sent. If prompted, close the window and reopen the message to get the current draft.

![Send window with language, message and buttons](../images/daily-messages/send-queue-desktop.jpg)

</details>

<details>
<summary>2. Add a missing WhatsApp number</summary>

A person marked **No valid WhatsApp number** has **Add number** (or **Edit number**). Choose the country code, enter the number and click **Save**. The number is saved on their account and they move into the list to send. A number already used by another account is refused.

Guests booked without an account cannot have a number saved here.

![Add number on a social game player, on a phone](../images/daily-messages/add-number-mobile.jpg)

</details>

<details>
<summary>3. Stringing messages</summary>

| Section | Shows |
|---|---|
| Payment reminders | Unpaid jobs with fees. A second reminder appears 3 days after the first. To send earlier, open **Message** on the job. |
| Ready for pickup | Ready jobs whose customer has not been told |
| Paid confirmations | Jobs paid in the last 7 days |
| Feedback requests | Jobs collected in the last 7 days. Revoked links show under **Needs attention**, even if previously sent. |
| Restring reminders | Restring reminders due in the last 7 days |

Messages open in the customer's saved language. If the wording needs a detail the job does not have (such as pickup time), add it on the job in Stringing first.

![Stringing tab with payment and pickup messages](../images/daily-messages/stringing-desktop.jpg)

</details>

<details>
<summary>4. Court booking reminders and feedback</summary>

Open the **Courts** tab. Each customer gets one message per day listing all their courts and times, for members and guests, one-off and recurring bookings.

| Section | Shows |
|---|---|
| Court booking reminders today | Customers booked today, until their last booking starts. If the booking changes after you sent it, the row shows **Booking changed since the reminder** so you can send again. |
| Court booking feedback | Booking days in the last 7 days, once the customer's last booking has ended |
| Feedback received | The latest replies with star ratings and comments |

To correct a guest's number, edit the booking in **Schedule**, then reopen the message to use the new number. A corrected guest number gets a new feedback link. If the booking or recipient changes while a message is open, close the draft and reopen it when prompted.

If a booking moves to another day, its earlier message stays on the old day and the new day starts unsent.

![Courts tab with reminders and a guest without a number](../images/daily-messages/courts-desktop.jpg)

The feedback link covers the original customer's bookings included when it was prepared. If one of those bookings is reassigned, the old link can become unavailable. The customer opens the feedback link, rates **Overall**, **Court condition** and **Cleanliness** (1–5 stars) and can add a comment. No login is needed and they can reply once.

![Court feedback form on a phone](../images/daily-messages/court-feedback-mobile.jpg)

![Feedback received on the Courts tab](../images/daily-messages/court-feedback-received.png)

</details>

<details>
<summary>5. Change the wording</summary>

Click **Edit wording** on a tab, choose the message and language, edit, then **Save**. Saving does not send anything. Court feedback wording cannot be saved without the feedback link. Stringing feedback wording shows a warning if you remove the feedback link. Use **Insert Feedback link** to put it back. Closing with unsaved changes asks first.

![Warning below the stringing feedback message](../images/daily-messages/feedback-link-warning.png)

</details>
