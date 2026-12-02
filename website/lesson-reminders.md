# Edit today's class reminder

**Role:** Administrator. **Availability:** Live. Scheduled sending needs approved server contact hours and WhatsApp setup.

Open [WhatsApp Reminders](https://tzhsports.vercel.app/admin/reminders), then
choose **Class reminders**. The editor and example preview are on this page.

1. Choose **Message language**: English, 中文 or Bahasa Malaysia.
2. Edit **Message template** using the supported placeholders below the box.
3. Check **Preview with fictional data**, then click **Save template**.

The Codex schedule uses the latest saved wording in its selected language. Saving
here does not send a message or start a schedule. **Use default wording** restores
a draft; click **Save template** to keep it.

![Lesson reminder template and fictional preview](../images/lesson-reminders/desktop.png)

On a phone, the editor and preview stack in one column. The Save action follows
the preview. Switching between **Class reminders** and **Lesson fees** keeps your
drafts while this page stays open.

![Mobile lesson reminder editor](../images/lesson-reminders/mobile.png)

## Edit the after-class feedback request

**Availability:** Awaiting deployment.

On the same **Class reminders** page, scroll to **After-class feedback request**. Choose the language, edit the wording, check the preview and click **Save template**. It must include `{{feedback_link}}`, otherwise **Save template** stays off. New requests from [Lesson students → Ask for feedback](lesson-students.md) use the saved wording; languages you have not saved keep the default.

![After-class feedback request editor with fictional preview](../images/lesson-students/feedback-template-desktop.jpg)

To send a reminder yourself from the website, see [Lesson students](lesson-students.md) (awaiting deployment). For scheduled sending, see [Today's lesson reminders in Codex](../mcp/lesson-reminders.md).

For fee messages, choose **Lesson fees**, or [open fee reminders directly](https://tzhsports.vercel.app/admin/reminders?view=fees).
Upload/paste the CSV, check the fee message preview, then open each WhatsApp chat
manually. This section does not record payments or send automatically.

![Separate lesson-fee preparation workspace](../images/lesson-reminders/fees.png)
