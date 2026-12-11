# Trippi MCP

[Русский](README.md) · [Open Trippi](https://trippitroppa.app) · [Participant guide](https://trippitroppa.app/help/ai-assistants.en.html)

**Keep the trip in one place and act through your AI.** Trippi lets an assistant read permitted trip context, update cards and a step-by-step itinerary, discuss decisions, and verify the saved result on the board.

```text
https://trippitroppa.app/mcp
```

[Official MCP Registry entry](https://registry.modelcontextprotocol.io/v0.1/servers/app.trippitroppa%2Ftrippi/versions/latest)

This is the public integration kit for the hosted Trippi service: setup documentation, client examples, a portable agent skill, and MCP Registry metadata. It does not contain the full Trippi server or trip data. You do not need to clone this repository or run a local server to connect.

Accept the organizer’s invitation, open the trip and choose **Connect your AI** in the top bar. Select your app. In Codex or Cursor you can copy the setup instructions into your chat and complete sign-in yourself. The connection panel has a first message for the trip you selected. [Participant guide](https://trippitroppa.app/help/ai-assistants.en.html#start).

For a custom connector, use the [Trippi icon](docs/assets/trippi-icon.png) and the short description below.

> Plan group trips in your AI chat. Organize bookings, edit cards, and share the itinerary.

## Start in three steps

1. Sign in to [Trippi](https://trippitroppa.app). Create a trip or accept an organizer's invitation. Open the trip you want to use.
2. Add a remote MCP server using **Streamable HTTP** in your AI client. Enter the URL above and use OAuth. Sign in to your own Trippi account, select trips and permissions, and approve the connection.
3. Ask: “Read my trip, show the next steps and identify missing information. Do not change anything yet.” Then give a specific task and check the resulting board or Plan in Trippi.

See [client setup](docs/clients.md) if OAuth registration is unavailable. MCP support depends on the client and account/workspace permissions; a model subscription alone does not connect tools.

## What Trippi can do

- Collect the places you chose in a conversation. Save five ideas as one sourced list, or compare stays side by side in a board table.
- Read a booking, update its existing card, add selected stops to an itinerary and keep group-wide instructions in a trip memo.
- Find the next meeting in the trip’s local time, discuss a stop, or export the day as a PDF.

## Trip roles

| Role in this trip | Access |
|---|---|
| Organizer | Maintains the board and itinerary, invites people under Settings → Access and manages itinerary sharing. |
| Editor | Works on the shared board, materials, itinerary steps and trip notes. |
| Participant | Reads the shared itinerary and published files, discusses stops and suggests changes. |

The AI uses the signed-in person’s role in the selected trip. Record visibility and publishing an original file are separate choices. Read `workspace_capabilities` for current actions and schemas. A meeting question needs only the itinerary and the relevant stop.

## Example requests

> Find trains for the dates in my trip. Check the route and stations against sources, save outward and return journeys as private Plan steps, and identify anything that is not confirmed.

> Read the arrangements and comments. Summarize unresolved decisions and suggest what to do next. Do not publish anything.

> Move this step to the following day, preserve the other details and read back the updated Plan.

A saved travel card is not a booking. Card search is not live web search. Corrections and exact dates in the conversation must be preserved.

## Portable agent instructions

Use [skills/trippi/SKILL.md](skills/trippi/SKILL.md) in a client that supports skills, or provide its text to your agent. It covers context, permissions, versions and readback. The skill does not grant access or replace the MCP connection.

To manage the trips your AI can access, open **Your AI → Trip access**. Content already shared with the AI client may remain in that client's history.

## Compatibility

The hosted HTTPS OAuth/PKCE → read → write → readback → revoke workflow has been verified. This is not a claim that every ChatGPT, Claude or other client interface has been tested. Dynamic registration is available only when the live OAuth metadata advertises `registration_endpoint`; clients should follow that metadata.

[ChatGPT, Codex, Claude Code and other clients](docs/clients.md) · [Protocol and tools](docs/protocol.md)

The MIT license covers this integration kit. The hosted service requires a Trippi account and appropriate trip permissions.

## Forwarded bookings

In Trippi, open Settings → Connections to link your personal Telegram or enable the trip’s personal forwarding email address. Telegram `/trips` selects a trip and `/plan` reads its Plan. Forwarded text/email becomes a private review proposal. PDF/PNG/JPEG files sent to the personal bot chat (up to 10 MiB) become private cards with the original file; text PDFs are readable, images have no automatic OCR.

Once MCP is connected, ask your AI to find the forwarded materials, check dates and places, and add the same source-linked card to your private Plan without duplicates. Built-in Trippi AI is not required. A pasted prompt does not install MCP; initial connection and sign-in remain necessary. [Step-by-step help](https://trippitroppa.app/help/ai-assistants.en.html#materials).

## File already attached to your AI chat

As an organizer or editor, attach the PDF or image and ask your AI to save the original to your trip and add the same card to Plan. File-input capable hosts can call `attach_chat_file`; other MCP clients can transfer actual bytes through `material.upload`. Refresh cached tools after upgrading. If the host only exposes extracted text and cannot transfer the original, the AI must say so and offer the Trippi or Telegram uploader. File names or summaries are not proof of a stored original. Maximum supported original size is 10 MiB; client limits may be lower.

## Let your assistant set up the connection

[Copy the setup instruction](docs/setup-prompt.md) into an AI client with command or MCP configuration access. It can add the server and start OAuth while preserving other connections. You still sign in and choose access in the browser. Ordinary chats without those capabilities need the manual setup steps. Once connected, ask to open your trip and read its current Plan.
