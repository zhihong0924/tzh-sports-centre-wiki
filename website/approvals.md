# Approve requests and receipts in one place

**Role:** Administrator · **Page:** [Approvals](https://tzhsports.vercel.app/admin/approvals)

Four tabs hold what is waiting for an admin. The page opens on **Court bookings**. Each tab shows how many items are waiting, and the counts update every minute and after every action.

| Tab | What you do there |
|---|---|
| **Court bookings** | **Booking receipts** (one-off bookings) · **Recurring receipts** (recurring bookings) |
| **Stringing requests** | **Requests** (receive requested rackets) · **Pickup schedule** (rackets due for pickup each day) |
| **Shop** | Approve or reject order receipts |
| **Trial requests** | Contact new enquiries and update their status |

Each tab uses the same buttons and confirmations as its usual page (Schedule, Stringing, Shop, Trial Requests), and those pages still work. The admin bell opens this page for these items.

Every list looks the same: a title with its waiting count, a one-line description, status buttons such as **Pending Review** or **New**, then the items. **Refresh** at the top of the page reloads every list; on Schedule, Stringing, Shop and Trial Requests each list has its own refresh icon instead. *This layout is awaiting deployment.*

The page link keeps the tab, so you can bookmark it, for example [Court bookings → Recurring receipts](https://tzhsports.vercel.app/admin/approvals?section=recurring).

![Court bookings tab on Booking receipts](../images/approvals/court-receipts-desktop.jpg)

<details>
<summary>1. Approve a court booking receipt</summary>

1. Open **Court bookings** → **Booking receipts**.
2. Check the receipt, then click the green tick and confirm.

Approving confirms the booking, marks it paid and awards the member's points. Approved and rejected receipts stay under **Approved** and **Rejected / Cancelled**.

</details>

<details>
<summary>2. Approve a recurring booking receipt</summary>

1. Open **Court bookings** → **Recurring receipts**. The list opens on **Receipt pending**.
2. Expand the customer, click **Review receipt**, check it and click **Approve**.

</details>

<details>
<summary>3. Receive a requested racket</summary>

1. Open **Stringing requests**. Each request shows the racket, the customer and the string they chose.
2. Click **Receive racket**. The string fee is filled in from **Strings & prices**; change it if needed, add grommets if needed, check the received date and click **Receive racket**.

The job moves to the stringing workspace as received.

![Stringing requests tab on a phone](../images/approvals/stringing-requests-mobile.jpg)

</details>

<details>
<summary>4. Check today's racket pickups</summary>

1. Open **Stringing requests**, then **Pickup schedule**. It opens on today and shows each racket due for pickup, with its customer, string, payment and status.
2. Use the arrows, the date box or **Today** to change the day.
3. Change a racket's status, click **Mark Paid**, **Edit** its pickup or open **Messages**, just as on the Stringing page.

Pickup schedule has no waiting count. *This tab is awaiting deployment.*

![Pickup schedule tab on a computer](../images/approvals/stringing-pickups-desktop.jpg)

</details>

<details>
<summary>5. Approve a shop order</summary>

1. Open **Shop**.
2. Check the receipt, add an optional note, click **Approve** and confirm.

Approving confirms the order and awards its points.

</details>

<details>
<summary>6. Contact a new trial request</summary>

1. Open **Trial requests**. It opens on **New**.
2. Message the customer from their WhatsApp number.
3. Change the status to **Contacted** (or **Trial Scheduled** with a date, time and court) and click **Save**.

The request leaves the **New** list and the count goes down.

</details>
