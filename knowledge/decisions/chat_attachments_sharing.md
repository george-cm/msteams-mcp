---
type: Decision
title: Chat attachments share like the Teams client
description: Upload to OneDrive "Microsoft Teams Chat Files", createLink view/users, grant read to the chat's other members
tags: [attachments, graph, sharing, chatsvc]
status: stable
stale_after: 2027-05-25
---

# Chat attachments share like the Teams client

**Decided 2026-11-25** (branch `feat/send-message-attachments`). Verified in 1:1 chats on 2026-11-26.

## Decision

`teams_send_message` `files` uploads each file with Graph to the sender's OneDrive folder "Microsoft Teams Chat Files", then:

1. `POST /me/drive/items/{id}/createLink` `{type: view, scope: users}`
2. `POST /shares/u!{base64url(link.webUrl)}/permission/grant` `{recipients: [{objectId}], roles: [read]}` for the chat's other members (skipped in self-notes)
3. sends the message with a chatsvc `properties.files` entry (JSON string) whose `fileInfo.shareId` = permission id and `fileInfo.shareUrl` = `link.webUrl`.

Members: 1:1 chats derive both ids from `19:<a>_<b>@unq.gbl.spaces` (the caller must be exactly one of them); other chats read chatsvc `GET /v1/threads/{id}?view=msnp24Equivalent` (`members[].id` = `8:orgid:{oid}`). Channels are refused.

## Evidence

- A real message sent by the Teams web client (meeting chat, 2026-11-24): Graph `GET /permissions` on its files showed one `view` link, scope `users`, role `read`, granted to exactly the 2 other members; its id and `webUrl` equal the message's `shareId` / `shareUrl`.
- Graph `invite` (the original hypothesis) was not chosen: its result shape is unverified, `createLink` + `grant` reproduces the client's permission exactly.
- Live self-notes send 2026-11-25: both entries read back, both files downloaded byte-identical.

## Local Devin CLI deployment - verified 2026-12-08

- Attachment support is already on fork main; security-hardening PR #1 is not required.
- `devin mcp get teams` confirmed the user-level configuration launches Node with `C:\Users\George.Murga\projects\msteams-mcp\dist\index.js`. Configuration source: `C:\Users\George.Murga\AppData\Roaming\devin\mcp_config.json`.
- Ran `npm run build` successfully in the main checkout, then connected a fresh MCP SDK client to that compiled server. `listTools` advertised `teams_send_message.files` (absolute paths, max 10 files, 4 MB each). No message sent during this check.
- Rebuild the main checkout after source changes: building only a feature worktree does not update this launch target. New local Devin CLI sessions can load the rebuilt server; existing sessions may retain an older process/tool schema.
- This confirms attachment tool availability, not Graph authorization or delivery. Actual sends still require valid Graph auth and paths accepted by the upload guard.

## Open

- CONFIRMED 2026-11-26: `grant` accepts `objectId` recipients. Verified live 2026-11-26 in two real 1:1 chats (server messages `1795690515745`, `1795691066392`): Graph shows each file's `view`/`users` link with role `read` granted to exactly the other member's object ID, and a colleague opened both attachments in Teams.
- Untested live: group chats, meeting chats, guests, very large meeting chats. Fallback if a grant is refused: grant by email via `profile-api`.
- Windows CLI trap: multi-line content via `npm run cli` loses everything after the first newline (BACKLOG.md). See BACKLOG.md pre-mortem.
