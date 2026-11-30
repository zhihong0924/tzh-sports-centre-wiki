# Connect the TZH Sports Centre plugin

[← MCP guides](README.md)

**Role:** Active TZH administrator.
**Availability:** Submitted for OpenAI review. Public directory availability and
final mobile installation are not yet confirmed; wait for TZH to confirm access.
The same plugin is intended for ChatGPT mobile, ChatGPT desktop/web and Codex.

## Install and sign in

1. Open **Plugins** in your supported ChatGPT or Codex surface. Once available,
   find and install **TZH Sports Centre** from the OpenAI directory.
2. Start the plugin's **Connect** or **Authenticate** flow.
3. Sign in on the TZH website with your own active administrator account.
4. Enter a recognizable connection name. Select only the permissions you need,
   then choose **Allow selected permissions**. Nothing is preselected.
5. Return to the AI app, start a new chat and select **TZH Sports Centre**.
   Ask “What TZH admin tasks are due today?” if you granted Read admin attention.

You do not need a repository checkout, terminal, manually created token or
configuration-file edit. Each administrator connects independently. Ordinary
member/coach accounts cannot authorize these permissions.

![TZH browser consent with permissions initially unchecked](../images/2026-11-29/oauth-all-permissions-desktop.jpg)

<details>
<summary>Mobile permission selection</summary>

![TZH consent at a mobile viewport](../images/2026-11-29/oauth-all-permissions-mobile.jpg)

</details>

**Stay connected** optionally permits credential refresh for up to 30 days.
Connecting does not approve business changes, WhatsApp messages or schedules.
Review the complete preview before approving a write. Mobile access does not
imply background scheduling or automated WhatsApp sending support.

## Review permissions or reconnect

Open [MCP Access Tokens → Connected AI apps](https://tzhsports.vercel.app/admin/mcp-tokens)
to review your connection. To revoke it, select **Revoke access**, inspect the
connection and confirm. Only revoke the intended connection.

![Active fictional OAuth connection](../images/2026-11-26/oauth-connections-active-desktop.jpg)

Reconnect from the AI app after expiry or revocation, or when changing scopes.
If a consent request expires, restart Connect rather than reusing the old link.
A skill visible without tools may mean the MCP connection is not authenticated;
check the plugin connection and start a new chat. Never paste credentials into chat.

## Updates

Keep using the same OpenAI directory plugin. Use the update/refresh option
available in your host and start a new chat after skill updates. An ordinary
compatible update does not require reinstalling, adding a marketplace, cloning
source or reauthorizing. New permissions require consent; expired/revoked
connections require sign-in again. Updates activate no reminder schedule.

If you already use an older connection, keep it working until TZH verifies the
replacement and checks other devices and schedules. Do not run duplicate senders.
