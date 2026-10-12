# Development

Run commands from the repository root. Hosted models use your deployed Supabase chat
function. The Apple model can be used without backend configuration on an eligible device.

## Run the app

1. Use an Xcode version that supports the project's **iOS 26.5** deployment target.
2. Copy the example configuration:

   ```sh
   cp Configuration/ChatLLMConfiguration.plist.example \
     ChatLLM/Configuration/ChatLLMConfiguration.plist
   ```

3. Set the copied plist's values:

   | Key | Value |
   | --- | --- |
   | `Endpoint` | `https://YOUR_PROJECT_REF.supabase.co/functions/v1/chat` |
   | `PublishableKey` | Your Supabase project's `sb_publishable_...` key |

4. Open `ChatLLM.xcodeproj`, select the `ChatLLM` scheme, and choose an iPhone Simulator.
5. Build and run. For a physical device, configure signing with your development team.

The copied plist is Git-ignored and bundled into the app. Its publishable key identifies
the Supabase project; it is not a provider secret or user identity. Never put an OpenRouter
API key or Supabase secret/service-role key in the app. See [Backend](Backend) for setup.

Missing or invalid configuration makes hosted models unavailable. The Apple model also
checks device eligibility, Apple Intelligence settings, and model readiness. Do not rely
on a Simulator for on-device generation; use a supported physical device for that check.

The app's configuration validator accepts HTTPS endpoints and publishable keys. Pointing
it at a plain HTTP local Supabase URL requires development changes; it is not a plist-only switch.

## Markdown dependency

SwiftStreamingMarkdown v0.7.0 is pinned to its release commit because its dependencies
include revision pins that SwiftPM rejects beneath a version-based dependency. Xcode may
ask you to enable its Equatable compiler macro when first building. For trusted
command-line builds, `-skipMacroValidation` can be added to the `xcodebuild` invocation;
this applies to that invocation rather than changing global Xcode settings.

## Tests and previews

In Xcode, choose an iPhone Simulator and use **Product > Test** (`⌘U`). To run from a terminal:

```sh
xcrun simctl list devices available
xcodebuild test \
  -project ChatLLM.xcodeproj \
  -scheme ChatLLM \
  -destination 'platform=iOS Simulator,name=iPhone 17 Pro Max,OS=26.5'
```

Choose a destination installed on your machine. Swift Testing covers model catalogs,
provider creation, HTTP response validation, transcript handling, view-model state,
local persistence, restoration of older conversations, SSE decoding, cancellation,
partial-reply persistence, and the renderer’s latest-snapshot adapter. Tests use injected doubles
and in-memory SwiftData containers; provider credentials are not needed.

SwiftUI previews use `PreviewContainer` for in-memory chat data. They are useful for
checking empty and populated chat lists and conversation layouts. Generating a reply
from an interactive preview still depends on its configured provider.

To check Swift formatting:

```sh
swift format lint --recursive ChatLLM ChatLLMTests
```

The [CI workflow](https://github.com/samyanez94/ChatLLM/blob/main/.github/workflows/ci.yml)
runs iOS and backend test jobs. Formatting and lint checks currently report issues
without failing the workflow; test failures do fail it.

## Quick manual check

- Start a chat and confirm the picker shows Apple plus eight hosted choices.
- Send two turns to a hosted model and confirm the second reply retains context.
- Check text arrives before completion, with paragraphs, lists, and fenced code blocks.
- Stop midway and confirm the latest received text is retained with a Stopped label.
- Leave a chat or background the app while generating; reopen and check the interrupted reply.
- Scroll away during generation, then return to the bottom; incoming text should respect your position.
- Enable Reduce Motion and confirm animation is bypassed.
- Confirm saved history does not replay the streaming animation, including after scrolling away and back.
- Check code blocks in light and dark mode, keyboard focus, and text selection.
- Close and relaunch the app; reopen a chat and continue it.
- Open a saved chat from the older lineup and confirm its original model and history remain.
- Start a chat, send nothing, and return to the list; confirm it is cleaned up.
- Delete a chat and confirm it stays deleted after relaunching.
- Check failure messages with the backend unavailable, plus large text, dark mode, and VoiceOver.
- On an eligible device, test Apple-model generation and restoration separately.

Deploy an expanded backend allowlist before using an app build that offers new models.
See [Backend: Update the model catalog](Backend#update-the-model-catalog).

For code responsibilities, see [Architecture](Architecture). Backend tests and deployment
commands live on [Backend](Backend).
