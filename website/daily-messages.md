# Send today's WhatsApp messages

**Role:** Administrator · **Page:** [WhatsApp Reminders](https://tzhsports.vercel.app/admin/reminders)

Everything due today sits in four tabs. The page opens on **Courts**. Inside each tab, a second row of sub-tabs shows one list at a time. Each tab and sub-tab shows how many messages are ready.

| Tab | Sub-tabs |
|---|---|
| **Courts** | **Reminders** (bookings today) · **Feedback requests** (last 7 days) · **Feedback received** |
| **Lessons** | **Reminders** (classes today) · **Feedback requests** (last 7 days) · **Fee reminders** (lesson fee CSV tool) |
| **Social games** | **Reminders** (games today) · **Feedback requests** (last 7 days) · **Request replies** (until the game starts) |
| **Stringing** | **Payment** · **Ready for pickup** · **Paid** · **Feedback** · **Restring** |

The page link keeps the tab and sub-tab, so you can bookmark or share a list, for example [Lessons → Feedback requests](https://tzhsports.vercel.app/admin/reminders?tab=lessons&section=feedback).

Feedback and other after-the-event messages stay on the page for 7 days.

![Stringing tab on the Payment sub-tab](../images/daily-messages/stringing-desktop.jpg)

![Stringing sub-tabs on a phone](../images/daily-messages/subtabs-mobile.jpg)

<details>
<summary>1. Send a section one by one</summary>

1. Open a tab and a sub-tab, then click **Send (n)**, or **Send** on one person.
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
<summary>3. Lesson reminders and feedback requests</summary>

**Lessons → Reminders** lists today's classes. Today's date shows once above the list, and each student shows the class time and lesson type, for example **6–7pm · Small Group Kids**.

![Lesson reminders with today's date shown once](../images/daily-messages/lesson-reminders-desktop.jpg)

**Lessons → Feedback requests** lists classes that ended in the last 7 days, one block per class day, newest first. Each student shows the class time and lesson type, for example **6–7pm · Small Group Kids**.

1. Only the newest day with messages to send is open; tap a day to open or close it.
2. Click that day's **Send (n)** to send only that day's students. The number is how many are ready.
3. A grey **n can't send** means some students on that day need a fix first, usually **Add number**.

**Send (n)** at the top still sends every day in turn.

![Lesson feedback requests in day blocks, newest day open](../images/daily-messages/lesson-feedback-by-date-desktop.jpg)

![Lesson feedback day blocks on a phone](../images/daily-messages/lesson-feedback-by-date-mobile.jpg)

</details>

<details>
<summary>4. Social game reminders and feedback requests</summary>

**Social games → Reminders** lists players in today's games. Today's date shows once above the list, and each player shows the game time and venue, for example **9pm–12am · Demo Hall**.

**Social games → Feedback requests** lists games that ended in the last 7 days, one block per game day, newest first.

1. Only the newest day with messages to send is open; tap a day to open or close it.
2. Click that day's **Send (n)** to send only that day's players. The number is how many are ready.
3. A grey **n can't send** means some players on that day need a fix first, usually **Add number**.

**Send (n)** at the top still sends every day in turn.

![Social game reminders with today's date shown once](../images/daily-messages/social-reminders-desktop.jpg)

![Social game feedback day blocks on a phone](../images/daily-messages/social-feedback-by-date-mobile.jpg)

<a id="game-request-replies"></a>

**Social games → Request replies** (awaiting deployment) lists players whose website request you approved or rejected but have not told yet. Click **Send**, then **Open WhatsApp**, send the message and click **Mark as sent**. To change the message, choose **Edit wording** → **Request approved** or **Request rejected**.

![Replies waiting to be sent](../images/daily-messages/social-request-replies-desktop.png)

</details>

<details>
<summary>5. Stringing messages</summary>

| Sub-tab | Shows |
|---|---|
| **Payment** | Unpaid jobs with fees. A second reminder appears 3 days after the first. To send earlier, open **Message** on the job. |
| **Ready for pickup** | Ready jobs whose customer has not been told |
| **Paid** | Jobs paid in the last 7 days |
| **Feedback** | Jobs collected in the last 7 days. Revoked links show under **Needs attention**, even if previously sent. |
| **Restring** | Restring reminders due in the last 7 days |

Messages open in the customer's saved language. If the wording needs a detail the job does not have (such as pickup time), add it on the job in Stringing first.

</details>

<details>
<summary>6. Court booking reminders and feedback</summary>

Open the **Courts** tab. Each customer gets one message per day listing all their courts and times, for members and guests, one-off and recurring bookings.

| Sub-tab | Shows |
|---|---|
| **Reminders** | Customers booked today, until their last booking starts. Today's date shows once above the list, and each customer shows one court and time per line (back-to-back bookings on one court show as one time). If the booking changes after you sent it, the row shows **Booking changed since the reminder** so you can send again. |
| **Feedback requests** | Booking days in the last 7 days, once the customer's last booking has ended. Each customer shows one court and time per line, as on **Reminders**. One block per booking day, newest first. Only the newest day with messages to send is open; tap a day to open or close it. Each day has its own **Send (n)** for that day only; the number is how many are ready. A grey **n can't send** means some rows on that day need a fix first; open the day to see why. **Send (n)** at the top sends every day in turn. |
| **Feedback received** | The latest replies with star ratings and comments |

To correct a guest's number, edit the booking in **Schedule**, then reopen the message to use the new number. A corrected guest number gets a new feedback link. If the booking or recipient changes while a message is open, close the draft and reopen it when prompted.

If a booking moves to another day, its earlier message stays on the old day and the new day starts unsent.

![Courts tab with its three sub-tabs, reminders listing one court and time per line](../images/daily-messages/courts-desktop.jpg)


![Court feedback requests in day blocks, newest day open](../images/daily-messages/court-feedback-by-date-desktop.jpg)

![Court feedback day blocks on a phone](../images/daily-messages/court-feedback-by-date-mobile.jpg)

The feedback link covers the original customer's bookings included when it was prepared. If one of those bookings is reassigned, the old link can become unavailable. The customer opens the feedback link, rates **Overall**, **Court condition** and **Cleanliness** (1–5 stars) and can add a comment. No login is needed and they can reply once.

![Court feedback form on a phone](../images/daily-messages/court-feedback-mobile.jpg)

![Feedback received on the Courts tab](../images/daily-messages/court-feedback-received.png)

</details>

<details>
<summary>7. Change the wording</summary>

Click **Edit wording** on a tab. It opens on the message for the sub-tab you are on. Choose the message and language, edit, then **Save**. Saving does not send anything. Court feedback wording cannot be saved without the feedback link. Stringing feedback wording shows a warning if you remove the feedback link. Use **Insert Feedback link** to put it back. Closing with unsaved changes asks first.

![Warning below the stringing feedback message](../images/daily-messages/feedback-link-warning.png)

</details>
