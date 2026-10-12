# App Overview

ChatLLM brings on-device and hosted language models into one native iOS chat interface.
It is a personal learning project with local conversation history and no user-account flow.

## Features

| Feature | How it works |
| --- | --- |
| Chats | Browse saved conversations, newest activity first, with a title from the first user message |
| Model selection | Choose a model grouped by author, with a description and availability information |
| Conversation | Stream on-device and hosted replies with animated Markdown, highlighted code, and a Stop control |
| History | Save messages locally and restore conversations across app launches |
| Older models | Continue saved chats with their original model even when it leaves the new-chat picker |
| Deletion | Swipe to delete a conversation and its locally stored messages |

Each chat keeps the model selected when it was created. To use another model, start a new chat.
Chats abandoned before sending a message are removed when returning to the chat list.

The composer prevents blank submissions and overlapping replies. While a response is being
generated, the transcript shows a progress indicator. Backend failures show a safe message
and request ID when available. A failed generation keeps the user's submitted message in history.

## Streaming replies

Text appears while the model is generating. SwiftStreamingMarkdown handles live rendering,
with the Xcode theme for code blocks. The same bubble remains through completion; saved
history loads without animation. Reduce Motion displays received text without the effect.

Stop cancels generation and saves received text with a **Stopped** label. Leaving the chat
or backgrounding the app also cancels generation; partial output is marked **Interrupted**.
A connection failure keeps the received text and shows an error. The next turn includes
the saved partial answer, while status labels stay out of model prompts.

Scrolling away from the bottom lets you read earlier messages without being pulled back
by incoming text. Returning to the bottom resumes following the response.

## Models

New conversations offer Apple's on-device model and eight hosted models:

| Author | Model | Intended role |
| --- | --- | --- |
| Apple | Apple Foundation Model | Private, on-device responses for everyday tasks |
| OpenAI | GPT-6 Luna | Fast, economical conversations |
| OpenAI | GPT-6.1 Sol | Coding and everyday work with a balance of capability and cost |
| OpenAI | GPT-6 Astra | Demanding reasoning and coding; configured with low reasoning effort |
| Anthropic | Claude Opus 5.5 | Complex coding and knowledge work |
| Anthropic | Claude Sonnet 5.5 | Everyday conversations and well-scoped tasks |
| Anthropic | Claude Haiku 5.5 | Simple, frequent requests |
| Google | Gemini 3.8 Flash | Capable general-purpose conversations |
| Google | Gemini 3.5 Flash-Lite | Fast, economical requests |

Saved conversations using GPT-5.6 Luna, Terra, or Sol; Claude Opus 5, Sonnet 5, or Haiku 4.5;
and Gemini 3.6 Flash or 3.5 Flash retain those models. These eight older models are hidden
from the updated picker. Their IDs are not redirected to newer models.

The Apple model needs an eligible device, Apple Intelligence enabled, and its model download
ready. Hosted models need the app's Supabase configuration, a deployed backend, and a funded
OpenRouter account. The picker checks app configuration; it does not verify OpenRouter
credits or live endpoint availability.

## Data and privacy

Chat history is stored on the device with SwiftData. Apple-model generation runs on-device.
Hosted conversations send the full transcript through Supabase and OpenRouter to the selected
model's hosting endpoint. OpenRouter chooses the endpoint automatically; the backend does
not add privacy restrictions beyond the OpenRouter account's settings.

Deleting a chat removes local history. It does not request deletion from OpenRouter or
upstream providers. There is no cross-device history synchronization.

## Current limits

- Requires **iOS 26.5 or later**.
- Conversations accept text; there are no attachment or voice controls.
- Active partial text is held in memory until generation ends; force-quitting can lose it.
- Hosted transcripts have a combined **32 KiB UTF-8 content limit** and a **60-second upstream timeout**.
- Chats use a fixed model; there is no in-conversation model switch.
- The backend uses a publishable project key, with no per-user authentication or app-level quotas.
- Persistence has one schema version. Future schema changes need migration work and may require resetting development data.

See [Development](Development) to run the app, [Architecture](Architecture) for the
code structure, and [Backend](Backend) for configuration and the API.
