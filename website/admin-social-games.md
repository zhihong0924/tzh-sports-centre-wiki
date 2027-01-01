# Social games: players, attendance, reminders and feedback · quick guide

**Administrator**
[Open Admin → Social Games](https://tzhsports.vercel.app/admin/social-games)

[Download the walkthrough video](https://github.com/zhihong0924/tzh-sports-centre-wiki/raw/main/videos/social-games-walkthrough.mp4) (2½ minutes, 8 MB): create a game, receive requests, approve or reject, and reply on WhatsApp.

Open the step you need. Screenshots use fictional players.

![A game with its players, payments and reminders](../images/social-games/game-desktop.jpg)

<details>
<summary><strong>1 · Create a game</strong></summary>

**Games → New game.** Players can request a place on the website only after you create the game. The date starts on the next weekly game without a game yet, and times, fees, player limit, level and venue fill in from the weekly schedule. Change anything you need, then **Create game**.

Each game has a shorter session and a full session, each with its own fee. **Edit** changes a game later; new fees apply only to players who have not paid. **Cancel game** can be undone with **Restore**. **Delete** appears only while a game has no players; approve or reject any waiting requests first. Cancelling and deleting ask you to confirm first.

![New game filled in from the weekly schedule](../images/social-games/new-game-desktop.jpg)

**Same game next week:** open a game and choose **Duplicate**. The date moves one week on (or the next free week), with the same time, fees and venue. **Create game** adds all its players as **Joined** and unpaid, with no reminders or feedback sent. Archived players are left out.

![Duplicate a game for next week](../images/social-games/duplicate-desktop.jpg)

</details>

<details>
<summary><strong>2 · Add players</strong></summary>

Every player has a member account, so their name and WhatsApp number are the same as in **Admin → Users**. In the game, type a name or phone number in **Add a player**, then choose **+ Add** next to the person. Accounts that have never played show **First social game**.

If nobody matches, choose **Create account for "…"**, enter their WhatsApp number (with country code), name and level, then **Create account & add**. You can leave the name blank if you don't know it; the player shows as **Name pending** with their number. The account is created when the player is successfully added. They can't log in until you add their email under **Admin → Users**. If that number already has an account, nothing new is created. Choose **Add … instead** to add that person. Each number belongs to one person only.

Players are reused for every game, so their history and feedback follow them. You can add players past the player limit; the count turns orange.

To take someone off a game, choose **×** on their row, then **Remove player**. Their account and history stay. A player who has paid or has a feedback link can't be removed; set them to **Cancelled** instead.

![Confirm before removing a player](../images/social-games/remove-player-desktop.jpg)

</details>

<details>
<summary><strong>3 · Record attendance and payment</strong></summary>

For each player choose **Attendance** (**Joined**, **Attended**, **No-show**, **Cancelled**) and the **Session**. Choose **Mark paid RMxx** when they pay; it turns green with a tick. Choose it again to undo. Once the game starts, **Mark everyone attended (n)** records all joined players at once.

Clearing **Paid** brings back the current session fee. Paid is a record for the organiser only. It does not create an invoice, revenue, points or a receipt.

</details>

<details>
<summary><strong>4 · Send reminders before the game</strong></summary>

**Send reminders (n)** opens each player in turn. Choose the **Message language**, check or edit the message, then the green **Open WhatsApp** button and send it. Come back and choose **Mark as sent & next**. Opening WhatsApp does not record anything. If the game details or player’s contact changed while the reminder was open, close and reopen it to get the updated draft. To stop, close the window; next time it offers only the players not yet marked sent.

![Reminder closed to sending after the game details change](../images/social-games/stale-reminder-desktop.jpg)

![Reminder ready to open in WhatsApp](../images/social-games/reminder-desktop.jpg)

| Badge | Meaning |
|---|---|
| **Reminder not sent** | Ready to send |
| **Reminder sent** | Already reminded for this game |
| **No valid WhatsApp number** | Edit the player under **Players** first |

If you **Edit** the game's date, time or venue after sending reminders, every player goes back to **Reminder not sent** so you can send the new details. Changing only fees, player limit or notes keeps them as sent.

</details>

<details>
<summary><strong>5 · Ask for feedback after the game</strong></summary>

After the game ends, **Ask for feedback (n)** works the same way. Each player gets one private link for the game; **Resend link** sends the same link. Players recorded as **No-show** or **Cancelled** are not asked, and their link stops working.

![Feedback request with the private link](../images/social-games/feedback-request-desktop.jpg)

The player opens the link on their phone without logging in and picks one card for each of four questions:

| Question | Choices |
|---|---|
| 对局强度 · Game intensity | 偏轻松 · 刚刚好 · 偏吃力 |
| 轮场等待 · Waiting for a court | 偏短 · 刚刚好 · 偏长 |
| 搭档与对手的变化 · Partners and opponents | 大多相同 · 偶尔更换 · 经常更换 |
| 双方实力是否接近？ · Evenly matched? | 多数接近 · 一半接近 · 少数接近 |

They can add what they'd most like changed next time, then tap **提交反馈**. All four questions must be answered before sending. The form opens in the WhatsApp message's language; **EN / 中文 / BM** at the top switches it.

![Player feedback form on a phone](../images/social-games/feedback-form-mobile.jpg)

</details>

<details>
<summary><strong>6 · Use feedback to plan games</strong></summary>

Answers appear on the player's row in the game, with their games played, no-shows and level-fit history. The top of the game counts everyone's answers for **Level fit**, **Waiting time**, **Partners and opponents** and **Evenly matched** (for example **Too long ×1**), so you can see at a glance whether the session ran too slowly or the sides were uneven.

![Answer counts on the game and feedback on a player's row](../images/social-games/roster-feedback-desktop.jpg)

The **Feedback** tab lists the latest answers. Use the four filter rows (**Level fit**, **Waiting time**, **Partners and opponents** and **Evenly matched**) on their own or together: for example **Too easy** with **Too long** shows only players who found the games too easy *and* waited too long. The number beside each choice counts all answers. If the search fails, select **Try again**. **Clear filters** shows every response again. Answers are green when fine and amber when worth acting on. Click the game date on an answer to open that game. **Players** shows each player's details and recent games. **Edit** there changes their name and number on their account too.

![Feedback tab with level, waiting time, partners and evenly matched filters](../images/social-games/feedback-tab-desktop.jpg)

</details>

<details>
<summary><strong>7 · Change the message wording</strong></summary>

In a game, choose **Edit reminder wording** or **Edit feedback wording** under the send button, or open [WhatsApp Reminders](https://tzhsports.vercel.app/admin/reminders) and choose **Social game reminder**, **Social game feedback**, **Request approved** or **Request rejected**. Edit each language and **Save**. The feedback message must keep the feedback link.

![Social game feedback wording](../images/social-games/wording-desktop.jpg)

</details>

<details>
<summary id="arrange-doubles"><strong>8 · Arrange doubles and share the courts live</strong></summary>

[Download the court arrangement video](https://github.com/zhihong0924/tzh-sports-centre-wiki/raw/main/videos/arrange-courts-walkthrough.mp4) (under 2 minutes, 21 MB, no sound): from creating a game to the next rotation, with a player's view alongside.

1. Open a game and choose **Courts**. Under **Not here yet**, tap each name as they arrive.
2. Choose the **Courts in use**, up to 4, then **Fill every free court**. Longer waits play first, with balanced teams and fewer repeat partners.
3. To change a seat, tap it and choose a player, or drag a name from the **Bench**. Choosing someone already in the match swaps the two. Then **Start match**.

![The bench and courts, with each player's level under the name](../images/social-games/arrange-courts.png)

4. While a match is on, open **Next game** and use **Auto arrange** or fill the seats yourself.
5. **Finish and put on court** ends the match and starts the next one. **Finish match** only ends it.
6. Someone leaving? Tap the house beside their name. The arrow under **Gone home** brings them back.

Changes save as you make them, and other organisers see them within a few seconds.

### Let players follow on their phones

1. Choose **Player display**, type a 6-digit code or press the dice, then **Save**.
2. Choose **Copy link and code** and paste it into your WhatsApp group.

![Set the code and copy the players' link](../images/social-games/player-display-code.png)

Players open [the live courts link](https://tzhsports.vercel.app/social-games/live) and enter the code. No account is needed. The link never changes and always shows today's game, or the date of the next one.

Save a new code to close the page for everyone until they enter it. Players see names and courts only. Those without a name appear as **Name pending**, so add names first.

The bell on a court card shows **Ending soon** to players. For a screen at the venue, choose **Show this game on this screen** and keep that signed-in device with staff.

![Player display showing the current matches and the next teams](../images/social-games/player-display.png)

Court numbers organise play at the venue. Booking and payment stay separate.

</details>
