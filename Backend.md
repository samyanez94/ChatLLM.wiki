# Backend

ChatLLM uses a Supabase Edge Function to call hosted models through OpenRouter. It keeps
the OpenRouter key server-side and presents one stable API to the iOS app.
Run commands from the repository root.

## Design and storage

The `chat` entry point uses shared code under
[`supabase/functions/_shared`](https://github.com/samyanez94/ChatLLM/tree/main/supabase/functions/_shared).

| Piece | Responsibility |
| --- | --- |
| `chat/index.ts` | Apply Supabase publishable-key authentication |
| `chat_handler.ts` | Handle the public request/response contract and assign request IDs |
| `chat_request.ts` | Validate fields, roles, transcript shape, and input size |
| `models.ts` | Allowlist model authors and map stable ChatLLM IDs to OpenRouter IDs |
| `providers/openrouter.ts` | Call OpenRouter, parse assistant text, and translate failures |
| `errors.ts` | Build safe, consistent error responses |

There are no application database tables or Storage buckets to provision for chat history.
The iOS app persists conversations locally and sends the full transcript on each request.
Supabase, OpenRouter, and hosting providers may retain operational data according to their settings and policies.

## Credentials

| Credential | Where it belongs | Purpose |
| --- | --- | --- |
| Supabase publishable key | App plist, `PublishableKey` | Authenticate access to the project endpoint |
| `OPENROUTER_API_KEY` | Supabase Edge Function secrets | Authorize paid hosted-model requests |
| Supabase secret/service-role credentials | Trusted server tooling only | Never use as app credentials |

The publishable key does not identify an end user. This personal-project API has no
per-user authorization or app-level quotas. The model allowlist and request-size limit
constrain input, while OpenRouter account credits, limits, and routing settings apply upstream.

The old `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, and `GEMINI_API_KEY` secrets are no longer used.
They can be removed after verifying the OpenRouter deployment if rollback to direct-provider
code is no longer needed.

## Configure and deploy

You need a Supabase project, the Supabase CLI, and an OpenRouter account with available credits.
Add `OPENROUTER_API_KEY` through the project's Edge Function secrets page. Alternatively,
create a private env file outside the repository containing that variable and load it with
the CLI:

```sh
supabase login
supabase link --project-ref YOUR_PROJECT_REF
supabase secrets set --env-file /absolute/path/to/private/openrouter.env
supabase functions deploy chat
```

Skip the `secrets set` command if the key is already configured in the dashboard.
The repository's `supabase/config.toml` disables JWT verification for `chat` because the
entry point uses `withSupabase({ auth: "publishable" })`. Requests still need a valid
project publishable key.

No database migration is needed. After deployment, configure the iOS app with:

- `Endpoint`: `https://YOUR_PROJECT_REF.supabase.co/functions/v1/chat`
- `PublishableKey`: the same project's publishable key

See [Development](Development#run-the-app) for the plist path and build steps.

## API reference

| Method | Path | Result |
| --- | --- | --- |
| `POST` | `/functions/v1/chat` | JSON reply or SSE stream for the selected model |

Send the publishable key in the `apikey` header and use `Content-Type: application/json`.
The `provider` field identifies the model author (`openai`, `anthropic`, or `google`),
not OpenRouter's selected hosting endpoint.

```json
{
  "provider": "openai",
  "model": "gpt-6-luna",
  "messages": [
    { "role": "user", "content": "Hello" }
  ]
}
```

Success returns the original ChatLLM identifiers and a complete reply, plus an
`X-Request-Id` header:

```json
{
  "provider": "openai",
  "model": "gpt-6-luna",
  "output_text": "Hello!"
}
```

Messages must contain nonempty text, use `user` or `assistant` roles, and end with a user
message. Combined content is limited to **32,768 UTF-8 bytes**. Requests have a
**60-second total upstream timeout**, including reading the streamed body. Automatic
backend retries are not implemented.

For follow-up turns, send the full transcript, including prior assistant replies.
A syntactically valid legacy `continuation_id` is accepted and ignored. Responses omit it,
which lets existing apps clear old stored IDs after the next successful reply.

The backend accepts eight current and eight legacy models. The current lineup is listed
in [App Overview](App-Overview#models). The complete ID mapping, validation rules, and
versioned contract live in
[`docs/chat-api.md`](https://github.com/samyanez94/ChatLLM/blob/main/docs/chat-api.md).
For example, ChatLLM's `claude-haiku-5-5` maps to OpenRouter's `anthropic/claude-haiku-5.5`.

OpenRouter automatically selects and can fall back between hosting endpoints for the
requested model. The adapter does not request another model as a fallback or override
account privacy settings. GPT-6 Astra uses low reasoning effort; other models use their
OpenRouter model/provider defaults.

### Streaming mode

The same endpoint accepts `"stream": true`. Omitting it or setting it to `false`
retains the JSON response above; authentication, model IDs, and transcript limits are unchanged.
The iOS app opts into streaming. Successful streams return `text/event-stream`:

```text
event: delta
data: {"text":"Hello"}

event: delta
data: {"text":" there!"}

event: completed
data: {"provider":"openai","model":"gpt-6-luna"}
```

Append each delta exactly as received. The terminal `completed` event identifies the
selected ChatLLM model. EOF without completion is an interruption, not a successful reply.
Failures before streaming starts use HTTP status codes and JSON errors. Once the stream
has started, failures use a terminal `error` event with the same safe error envelope.
Do not automatically retry after showing partial text: that would start another generation.

Cancellation aborts the upstream fetch when the backend observes the disconnect.
Propagation through the deployed gateway and provider-side billing cancellation are not
guaranteed by the client’s Stop action. See the
[SSE contract](https://github.com/samyanez94/ChatLLM/blob/main/supabase/functions/_shared/STREAMING.md)
for terminal events, error payloads, limits, and verification details.

### Errors

Handler errors return `{ "error": { "code", "message", "request_id" } }`.
Raw upstream bodies and credentials are not forwarded.

| Status | Code | Meaning |
| --- | --- | --- |
| 400 | `invalid_request` | Malformed JSON or invalid fields/transcript |
| 401 | `invalid_api_key` | Missing or invalid Supabase publishable key; authentication may use Supabase's own envelope |
| 405 | `method_not_allowed` | A method other than POST |
| 413 | `input_too_large` | Transcript content exceeds 32 KiB |
| 422 | `unsupported_provider` / `unsupported_model` | Selection is outside the allowlist |
| 429 | `rate_limited` | Upstream rate limit |
| 500 | `internal_error` | Missing server configuration or unexpected failure |
| 502 | `provider_error` | Upstream failure or malformed/empty response |
| 503 | `service_unavailable` | Transport failure, upstream unavailability/authentication failure, or credit/spending limit |
| 504 | `provider_timeout` | Upstream request timed out |

`invalid_continuation` is reserved for older backends and is not emitted by the OpenRouter
adapter. An OpenRouter authentication failure is not reported as the app's `invalid_api_key`.

## Try the API

Set `CHATLLM_ENDPOINT` and `CHATLLM_PUBLISHABLE_KEY` in your shell to the app's configured
values, then send a small request. Live requests use OpenRouter credits.

```sh
curl --fail-with-body "$CHATLLM_ENDPOINT" \
  -H "apikey: $CHATLLM_PUBLISHABLE_KEY" \
  -H 'Content-Type: application/json' \
  --data '{"provider":"openai","model":"gpt-6-luna","messages":[{"role":"user","content":"Reply with hello."}]}'
```

To try streaming, add `"stream":true` to the request body and pass `--no-buffer`
to `curl` so events are printed as they arrive.

## Run the backend tests

You need Deno 2. Unit tests use fake OpenRouter responses and require no keys or network permissions.

```sh
deno test supabase/functions/_shared
deno fmt --check supabase/functions
deno lint supabase/functions
deno check --no-lock --config supabase/functions/chat/deno.json supabase/functions/chat/index.ts
```

The final type-check command may download Supabase dependencies on its first run.
Tests cover request validation, model mappings, legacy continuations, full transcripts,
response parsing, timeouts, safe error translation, SSE fragmentation, terminal events,
and cancellation.

## Update the model catalog

1. Verify the model in OpenRouter's current catalog, including its exact ID and supported parameters.
2. Add the backend mapping in `models.ts`. Keep older mappings for saved chats and older app builds.
3. Update the iOS provider catalog's current choices and retain older entries for restoration.
4. Update model descriptions, regression tests, and documentation.
5. Run backend and iOS tests, then deploy `chat` before running or distributing the updated app.
6. Check a new conversation and a follow-up turn for each added model. Reopen older conversations too.

Changing a picker choice does not require a SwiftData migration. Do not map an existing
model ID to a different model version: saved conversations should keep their original identity.

## Troubleshooting

- **Hosted models unavailable in the picker:** check the plist's HTTPS endpoint and `sb_publishable_...` key.
- **“The chat service is not configured”:** verify `OPENROUTER_API_KEY` exists in the same Supabase project as the endpoint.
- **Credit or spending-limit error:** check the OpenRouter account balance and key/account limits.
- **Unsupported model:** deploy the backend allowlist corresponding to the app build.
- **Input too large:** start a new conversation; transcripts are not automatically truncated or summarized.
- **Provider failure or timeout:** use the displayed request ID when checking Supabase function logs.
