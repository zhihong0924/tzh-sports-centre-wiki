# Connect the TZH plugin

[← MCP guides](README.md)

**Role:** Active TZH administrator. Follow these steps once TZH confirms your access.

## Install from GitHub

1. Open **Plugins → Add → Add a marketplace** in Codex desktop.
2. Enter `https://github.com/zhihong0924/tzh-sports-centre-mcp` once.
3. Under **TZH Sports Centre**, install **tzh-sports-centre**.
4. Open **MCP servers → From plugins → tzh_sports_centre_plugin** and click
   **Authenticate**. The gear beside a standalone server edits that other connection.

![Local preview showing the plugin’s separate Authenticate button](../images/2026-11-29/codex-plugin-authenticate.png)

Anyone can download the public package, but **only an active TZH administrator**
can authorize access. Ordinary member/coach sign-in cannot grant permissions.

## Use in ChatGPT

**Availability:** The ChatGPT plugin has been submitted for OpenAI review.
Public availability and the final mobile installation are not yet confirmed.
Once TZH confirms access, open **Plugins** in the ChatGPT workspace where TZH is
available. Install **TZH Sports Centre**, then connect with your active TZH
administrator account and choose the permissions you need. In a regular
ChatGPT chat, ask “What TZH admin tasks are due today?” to check the connection.

## Review a connection

1. Start **Authenticate** for the installed TZH Codex plugin.
2. Sign in to TZH. Continue only if you started the request.
3. Enter a recognizable **Connection name** and select the permissions needed.
   Nothing is selected automatically. **Stay connected** optionally allows
   automatic refresh for up to 30 days.
4. Choose **Allow selected permissions**, or **Deny access** to cancel. Return to
   your AI app and verify a read-only task first.

![Local desktop consent preview with all available permissions unchecked](../images/2026-11-29/oauth-all-permissions-desktop.jpg)

<details>
<summary>Mobile permission selection</summary>

![Local mobile consent preview](../images/2026-11-29/oauth-all-permissions-mobile.jpg)

</details>

Connecting does not approve payments, business changes, WhatsApp messages or
schedules. Never paste a bearer token or client secret into chat.

## Review or revoke access

Open [MCP Access Tokens](https://tzhsports.vercel.app/admin/mcp-tokens). **Connected AI apps** lists your connections and
permissions. Choose **Revoke access**, review the connection, then **Confirm
revoke**. To restore access, connect again from the AI app.

![Active fictional connection in the local desktop preview](../images/2026-11-26/oauth-connections-active-desktop.jpg)

![Confirming revocation of a fictional connection on mobile](../images/2026-11-26/oauth-revoke-mobile.jpg)

If a request expires or was already denied, restart Connect from the AI app.
Keep your working connection and schedules until TZH verifies the replacement.
Do not leave duplicate TZH servers or overlapping reminder senders enabled.

## Future updates

Keep the same GitHub marketplace. Refresh it and install the available plugin
version when it appears, then start a new chat.
Compatible skill updates do not require adding the marketplace or consenting
again. Additional permissions need a new consent flow; expired or revoked
connections require authentication again. Installing an update starts no schedule.
