[README.md](https://github.com/user-attachments/files/35870740/README.md)
# HurricaneSync MCP connector

Plan and draft social posts with AI. The AI only writes drafts; every post waits for a person to approve it inside HurricaneSync. The AI cannot publish, approve or delete anything.

This repository is a public listing for the hosted HurricaneSync MCP server. It contains no application code.

- Server URL: `https://api.hurricanesync.com/mcp` (remote, streamable HTTP)
- Sign-in: OAuth 2.1 with dynamic client registration and PKCE. You need a HurricaneSync account.
- Website: https://hurricanesync.com
- Docs: https://hurricanesync.com/docs
- Privacy: https://hurricanesync.com/privacy
- Support and security contact: hurricanesync@earthconnectai.co.uk
- Official MCP Registry name: `com.hurricanesync/hurricanesync`

## What it can do

- See your brands and connected social accounts
- Check the calendar and find empty days
- Draft posts, emails and WhatsApp messages (drafts only)
- Schedule Library videos on the next free slots
- Read post analytics

## Add it

**Cursor:** [Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=hurricanesync&config=eyJ1cmwiOiJodHRwczovL2FwaS5odXJyaWNhbmVzeW5jLmNvbS9tY3AifQ==)

**Claude Code:** `claude mcp add --transport http hurricanesync https://api.hurricanesync.com/mcp`

**Gemini CLI:** `gemini extensions install https://github.com/webdevelopbygeo/hurricanesync-mcp`

**Any other MCP client:** add a remote server with the URL above and sign in when asked.

## Owner

Earth Connect Ltd, company no. 17589331, 128 City Road, London EC1V 2NX.

## Licence

The text in this repository is MIT licensed (see LICENSE). The HurricaneSync service itself is covered by its terms at https://hurricanesync.com.
