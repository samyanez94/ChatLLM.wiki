# Architecture

ChatLLM uses SwiftUI and Observation for the interface, SwiftData for local history,
and a provider abstraction for on-device and hosted generation.

## Request flow

A conversation's `ChatViewModel` calls `ChatProviding.streamReply(to:onUpdate:)`.
Solid arrows show the request path; dotted arrows show response updates.

```mermaid
flowchart TD
    VM["ChatViewModel"] --> Provider["ChatProviding"]

    Provider -->|On-device| Apple["FoundationModelsChatService"]
    Apple --> Session["LanguageModelSession.streamResponse"]
    Session -.->|Text snapshots| Apple
    Apple -.->|Cumulative snapshots and final reply| VM

    Provider -->|Hosted| Remote["ChatLLMChatService"]
    Remote --> Client["ChatLLMClient / URLSession"]
    Client -->|"POST chat, stream: true"| API["Supabase chat function"]
    API --> Router["OpenRouter"]
    Router --> Model["Selected model's hosting endpoint"]
    Model -.->|Streamed output| Router
    Router -.->|Upstream SSE| API
    API -.->|"SSE: delta, completed, error"| Client
    Client -.->|Accumulated text updates| Remote
    Remote -.->|Cumulative snapshots and final reply| VM
```

Both paths report cumulative text snapshots and return the final reply. The view model
holds active text in memory and saves the assistant message when generation ends, including
partial replies on cancellation or failure. Each conversation gets its own provider service
and fixed model. Hosted requests opt into SSE with `stream: true`; the client consumes
`URLSession.bytes(for:)`, appends `delta` events, validates `completed`, and treats an
unexpected end of stream as an interruption.

## Streaming presentation

`StreamingMessageBubble` bridges the latest snapshot to `StreamedMarkdownView` through
`StreamingMarkdownSource`. Its `AsyncStream` buffers only the newest snapshot, avoiding
a backlog when rendering is slower than generation. Completion yields the final text
and finishes the source without replacing the live renderer.

`MessageList` gives live and persisted replies the same ID. Saved history uses
`MarkdownView`; Stop and Reduce Motion also switch to that nonanimated renderer. Leaving
the bubble finishes its source. A new adapter gets a new renderer identity because the
library retains its source internally. Both renderers share the Xcode code-block theme.

The adapter is presentation-only: network cancellation and saving remain the view model’s
responsibility. There is no custom character timer or fade renderer.

## App state and navigation

`ChatLLMApp` creates the SwiftData container and passes its main context to `ChatListView`.
The app target uses main-actor isolation by default; the HTTP client is explicitly
nonisolated and Sendable.

| Piece | Responsibility |
| --- | --- |
| `ChatListViewModel` | Load and restore chats, sort visible history, create chats, and delete chats |
| `ChatViewModel` | Draft text, send state, transcript ordering, persistence, and user-facing errors |
| `ChatProviderFactory` | Create per-chat services and resolve current or legacy model metadata |
| Model catalogs | Provider identity, model IDs, descriptions, and configuration-based availability |
| `ModelSelectionView` | Group new-chat choices by provider and disable unavailable models |
| `MessageList` | Show messages and response progress, following new content while pinned to the bottom |
| `MessageBubble` | Render user text and assistant Markdown |

The chat list uses a `NavigationStack` with chat IDs as destinations. Selecting a model
creates a chat and opens it after the selection sheet dismisses. Returning to the list
cleans up conversations abandoned before a user message was sent.

## Persistence and restoration

`Chat` stores provider/model IDs, timestamps, messages, and an optional legacy continuation
ID. `ChatMessage` stores its role, text, sequence, timestamp, and completion status
(`completed`, `stopped`, or `interrupted`). Deleting a chat cascades
to its messages. `ChatSchemaV1` and `ChatMigrationPlan` currently define one schema version.

Before generation, the view model saves the user message. When generation ends, it saves the
complete or partial assistant reply and provider continuation state. Active snapshots
are not written to SwiftData on every update; force-quitting can lose an unfinished reply. Save failures are surfaced to the user.

Apple sessions are rebuilt from saved transcripts. Hosted services restore ordered messages
and send the full transcript with each request. Legacy continuation IDs are accepted and
ignored by the backend; a successful response without one clears the stored ID.

The factory exposes two catalogs: `models` for new conversations and `supportedModels` for
restoration. The latter includes older versions hidden from the picker. This preserves
saved model identities without a database migration or silent model replacement.

## Networking and backend

`ChatProviding` isolates model-specific generation. `ChatProviderCreating` makes provider
creation replaceable in tests. `ChatLLMResponseCreating` and `URLSessionDataLoading` allow
hosted responses and HTTP transport to be tested without live requests.

`ChatLLMConfiguration` reads an HTTPS function endpoint and Supabase publishable key from
a Git-ignored plist. `ChatLLMClient` encodes the public request, validates response identity,
and decodes safe API errors. `ChatLLMChatService` owns the transcript for one hosted session.

The function entry point wraps `handleChatRequest` with Supabase publishable-key
authentication. Shared code validates transcripts, resolves the explicit model allowlist,
and calls a single OpenRouter adapter. It translates upstream failures into the stable
ChatLLM error envelope. The OpenRouter key remains server-side.

The public `provider` field identifies the model author, not its hosting endpoint.
OpenRouter selects hosting endpoints automatically for the requested model. The backend
has no application chat-history database; persistent history is owned by the iOS app.

## Code and tests

- [App](https://github.com/samyanez94/ChatLLM/tree/main/ChatLLM/App) — application setup and preview container.
- [Chat feature](https://github.com/samyanez94/ChatLLM/tree/main/ChatLLM/Features/Chat) — views, models, view models, services, and persistence.
- [ChatLLMTests](https://github.com/samyanez94/ChatLLM/tree/main/ChatLLMTests) — Swift Testing with fake providers, clients, and in-memory storage.
- [Backend functions](https://github.com/samyanez94/ChatLLM/tree/main/supabase/functions) — handler, request validation, model mapping, adapter, and Deno tests.
- [API contract](https://github.com/samyanez94/ChatLLM/blob/main/docs/chat-api.md) — versioned request and response definitions.

See [Development](Development) and [Backend](Backend) for test commands and setup.
