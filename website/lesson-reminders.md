# Edit WhatsApp reminder messages

**Role:** Administrator. Scheduled sending needs approved server contact hours and WhatsApp setup.

> Awaiting deployment: WhatsApp Reminders becomes a daily send page with **Edit wording** on each tab. See [Send today's WhatsApp messages](daily-messages.md).

Open [WhatsApp Reminders](https://tzhsports.vercel.app/admin/reminders) and choose a message:

- **Lesson reminder**: sent on the day of class.
- **Lesson feedback**: sent after class ends.
- **Lesson fee reminder**: prepared from a CSV and opened in WhatsApp by hand.
- **Social game reminder** and **Social game feedback**: used by [Social Games](admin-social-games.md).

Each wording card shows **Customised: English** (or the languages you saved) or **Default wording**.

## Edit the lesson reminder

1. Choose **Lesson reminder**, then a language: English, 中文 or Bahasa Malaysia. Each language shows **saved**, **default** or **unsaved**.
2. Edit the **Message**. Tap a detail such as **+ Student name** to put it where your cursor is.
3. Check **What the student sees**, then click **Save English** (the button names the language you are editing).

**Discard changes** goes back to your saved wording. **Reset to default** puts the built-in wording back; click **Save** to keep it. If someone else saved first, click **Load latest wording** for that language and make your change again. Drafts in other languages stay on the page. If one of those languages also changed, saving it will show its own conflict. If saving fails (for example, no connection), your draft stays on the page; click **Save** again. Saving does not send a message or start a schedule. The Codex schedule uses the latest saved wording.

![Lesson reminder card, language tabs, detail buttons and fictional preview](../images/lesson-reminders/desktop.png)

![Load latest wording after another administrator saves a change](../images/lesson-reminders/template-conflict.png)

On a phone the cards and editor stack in one column. Your unsaved edits stay while you switch cards or languages on this page.

![Mobile lesson reminder editor](../images/lesson-reminders/mobile.png)

## Edit the lesson feedback request

Choose **Lesson feedback**, or [open it directly](https://tzhsports.vercel.app/admin/reminders?view=feedback). Edit and save it the same way. The message must include **Feedback link**; otherwise **Save** stays off. New requests from [Lesson students → Ask for feedback](lesson-students.md) use the saved wording; languages you have not saved keep the default.

![Lesson feedback editor with fictional preview](../images/lesson-students/feedback-template-desktop.jpg)

To send a reminder yourself from the website, see [Lesson students](lesson-students.md). For scheduled sending, see [Today's lesson reminders in Codex](../mcp/lesson-reminders.md).

## Prepare lesson fee reminders

Choose **Lesson fee reminder**, or [open it directly](https://tzhsports.vercel.app/admin/reminders?view=fees). Upload or paste the CSV, check the fee message preview, then open each WhatsApp chat by hand. This does not record payments or send automatically.

![Lesson fee reminder card with CSV preparation](../images/lesson-reminders/fees.png)
