# Fastly Chat Demo

## Goal

Fastly Chat Demo is a small real-time chat application that runs at the edge on Fastly Compute@Edge. It shows how to hold WebSocket connections with Fastly Fanout and keep room history in Fastly KV so messages reach users from the nearest edge point of presence. It is a working demo and reference for teams that want serverless chat at global scale.

## Existing Features

- Go WebAssembly service for Fastly Compute@Edge with an embedded static site.
- Responsive dark-theme chat UI with room selector, message list, and message form.
- Multi-room chat with automatic room creation and a room list endpoint.
- Fanout-held WebSockets: the app returns `Grip-Hold: stream` and `Grip-Channel: chat-<room>` headers so Fanout keeps the connection open.
- REST API for health (`GET /api/health`), room list (`GET /api/rooms`), room history (`GET /api/rooms/{id}`), and sending messages (`POST /api/rooms/{id}`).
- Message history stored in the Fastly KV store `chat_state`, capped at the last 100 messages per room.
- GRIP publish entries written to the `fanout` real-time log endpoint for WebSocket and HTTP-stream formats.
- Join notices broadcast to the room when a user connects.
- CORS headers for API calls and a 2,000-character limit on message content.
- Makefile targets for build, test, and deploy, plus unit tests for the message models.

## Next Steps

- **Show real online users**: Track presence per room and return live user counts instead of omitting them. Show who is online in the chat header so rooms feel active.
- **Add user identity and moderation**: Support display names with simple sign-in, message report/delete actions, and blocked words. This makes a public demo safe to share.
- **Make history writes safe under concurrency**: Store each message under its own KV key or guard the history list with a version check. Today two simultaneous sends can overwrite each other's history.
- **Add private rooms and invite links**: Let users create rooms with an invite token or password. Teams and communities can then use it for closed conversations.
- **Add history pagination and retention**: Load older messages with a cursor and define a retention window. Long-lived rooms stay useful without unbounded storage.
- **Add typing, reactions, and replies**: Send lightweight real-time signals for typing and add emoji reactions or message replies. These small features make chat feel complete.
- **Rate limit and validate input**: Limit sends per user and IP, add origin checks, and sanitize message output. This lets you expose a public demo URL with less abuse risk.
- **Add handler tests and a one-command setup**: Test API routes, GRIP headers, and KV limits with an emulator, and script the Fastly service, KV store, and Fanout setup. New users can deploy in minutes.
