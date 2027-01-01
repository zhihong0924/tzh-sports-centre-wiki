# Approve requests and receipts in one place

**Role:** Administrator · **Page:** [Approvals](https://tzhsports.vercel.app/admin/approvals)

The new search, pickup time display and shop collection steps are awaiting deployment.

Choose a tab to see its waiting items. **Refresh** reloads all lists. You can bookmark a specific queue, such as [Recurring receipts](https://tzhsports.vercel.app/admin/approvals?section=recurring).

<details>
<summary>1. Approve a court booking receipt</summary>

1. Open **Court bookings** → **Booking receipts**.
2. Check the receipt, then click the green tick and confirm.

Approving confirms payment and awards the member’s points.

To find a previous decision, choose **Approved** or **Rejected / Cancelled**, select a booking month or **All Dates**, then search by name or phone. Check the number under the name.

![Cancelled guest booking found by phone number](../images/schedule-collection/review-cancelled.png)

</details>

<details>
<summary>2. Approve a recurring booking receipt</summary>

1. Open **Court bookings** → **Recurring receipts**. The list opens on **Receipt pending**.
2. Expand the customer, click **Review receipt**, check it and click **Approve**.

</details>

<details>
<summary>3. Receive a requested racket</summary>

1. Open **Stringing requests**. Each request shows the racket, the customer and the string they chose.
2. Click **Receive racket**. The string fee is filled in from **Strings & prices**. Change it if needed, add grommets if needed, check the received date and click **Receive racket**.

The job moves to the stringing workspace as received.

![Stringing requests tab on a phone](../images/approvals/stringing-requests-mobile.jpg)

</details>

<a id="pickup-time"></a>

<details>
<summary>4. Check today's racket pickups</summary>

1. Open **Stringing requests**, then **Pickup schedule**. It opens on today and shows each racket due for pickup, with its customer, string, payment and status.
2. Use the arrows, the date box or **Today** to change the day.
3. Change a racket's status, click **Mark Paid**, **Edit** its pickup or open **Messages**, just as on the Stringing page.

**Time** shows the pickup time in Malaysia, such as **6:00 PM**. A dash (—) means no specific time was entered. A date-only pickup still appears on that day.

![A date-only pickup and a 6:00 PM pickup](../images/schedule-collection/pickup-time.png)

</details>

<a id="shop-collection"></a>

<details>
<summary>5. Approve a shop order and record collection</summary>

1. Open [Shop](https://tzhsports.vercel.app/admin/approvals?tab=shop). Each order shows a short reference, such as **#K7M2Q9X4**, and when it was placed. Check the receipt and amount. To accept it, add any note, click **Approve** and confirm. This records payment and awards the member’s points once.
2. In **In progress**, find the order marked **Preparing for collection**. When the items are ready at the counter, click **Mark ready for collection**.
3. Verify the customer and hand over the items. Click **Mark as collected**. The order moves to **Completed**.

![Ready and collected actions for two different orders](../images/schedule-collection/orders-admin.png)

Members can follow progress in [My Orders](shop.md#collect-order). Earlier delivery orders keep their original steps.

</details>

<details>
<summary>6. Contact a new trial request</summary>

1. Open **Trial requests**. It opens on **New**.
2. Message the customer from their WhatsApp number.
3. Change the status to **Contacted** (or **Trial Scheduled** with a date, time and court) and click **Save**.

The request leaves the **New** list and the count goes down.

</details>

<a id="social-game-request"></a>

<details>
<summary>7. Approve a social game request</summary>

[Download the walkthrough video](https://github.com/zhihong0924/tzh-sports-centre-wiki/raw/main/videos/social-games-walkthrough.mp4) (2½ minutes, 8 MB)

1. Open [Social games](https://tzhsports.vercel.app/admin/approvals?tab=social), or click **Social game requests** in the bell.
2. Check the player's name, WhatsApp number, date and session. Each request says which account **Approve** will use, or that a new one will be created. An orange warning means the number belongs to an account with a different name, so check with the player first.
3. Click **Approve** or **Reject** and confirm. Approving adds the player to that game.
4. The WhatsApp reply opens. Choose the language, click **Open WhatsApp** and send it, then come back and click **Mark as sent**.

![A social game request waiting for approval](../images/approvals/social-requests-desktop.png)

![The WhatsApp reply after approving a request](../images/approvals/social-reply-desktop.png)

No time to send it now? Close the window and find it later under [WhatsApp Reminders → Social games → Request replies](daily-messages.md#game-request-replies). If the game is full or cancelled, the request stays waiting.

</details>
