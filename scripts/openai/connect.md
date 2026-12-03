# Connect the DocuDetect MCP server

The skill needs the DocuDetect MCP server connected:

- URL: `https://docudetect.com/mcp`
- Sign-in: OAuth 2.1 in the browser (PKCE). No API key. The user signs in to their DocuDetect account (or creates one free at https://docudetect.com) and approves access.
- Scopes: `documents:read`, `documents:write` and `documents:send`. On the approval page the user can untick changes (read-only connection) or sending (the user then sends from the app).

## ChatGPT and Codex

Install the DocuDetect plugin from the plugin directory; it connects the server and asks the user to sign in. If the tools are missing, open the plugin's settings and connect again.

Codex CLI can also add the server directly:

```bash
codex mcp add docudetect --url https://docudetect.com/mcp
codex mcp login docudetect
```

Never ask the user to paste tokens or passwords into the chat.

## When sign-in fails

- Tools still missing after sign-in: start a new conversation or session.
- Calls fail with an authorization error: sign in again from the plugin's settings.
- Still stuck: see https://docudetect.com/ai/troubleshooting or email contact@docudetect.com.
