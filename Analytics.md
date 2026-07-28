# Analytics

Glimpse collects anonymous, opt-out usage analytics. This page is the source of truth for exactly what is sent. It is kept in sync with the analytics source (`src-tauri/src/analytics.rs`), so if something here disagrees with the code, the code is right and this page is a bug.

## What we track

| Event | Properties | Why |
| --- | --- | --- |
| `app_installed` | (none) | Measures new installs. |
| `app_started` | (none) | Measures how many people actively use Glimpse. |
| `app_exited` | `uptime_seconds`, `transcription_count` | Shows session length and overall usage volume. |
| `$exception` | `$exception_list`, `$exception_fingerprint`, plus the context below | Diagnoses native crashes and UI errors. Never the crash or error message. |
| `transcription_completed` | `mode`, `model`, `llm_cleaned`, `audio_duration_seconds`, `transcription_duration_seconds`, `word_count`, `audio_source` | Reveals which models and features people actually use, and how fast transcription runs. |
| `transcription_failed` | `stage`, `mode`, `model`, `reason`, `audio_duration_seconds`, `audio_source` | Helps diagnose and fix failures faster. `reason` is a bounded code, never the raw error. |
| `transcription_fallback` | `remote_model`, `local_model`, `reason`, `outcome` | Tracks when cloud speech falls back to a local model, and why. |
| `dictation_discarded` | `reason` | Counts dictations the app threw away before they reached you, so silent failures are visible. `reason` is one of `too_short`, `too_quiet`, `no_speech`, `empty_buffer`, `empty_transcript`. |
| `recording_failed` | `stage`, `reason`, `input` | Diagnoses audio capture and input-device problems. `input` records whether the default or a selected microphone was requested, never its name. |
| `model_downloaded` | `model` | Shows which models are most popular so support can be prioritized. |
| `model_download_failed` | `model`, `stage`, `reason` | Diagnoses failed model downloads and installs. |
| `update_failed` | `source`, `stage`, `version`, `reason` | Diagnoses failed manual or automatic updates. |
| `onboarding_step_viewed` | `step` | Shows where people drop off during first-run setup. Only a bounded step name, never form contents. |
| `onboarding_completed` | `smart_shortcut` | Measures how many people complete setup, and which dictation shortcut they end up on. The shortcut is normalized through the parser, so only values like `Ctrl+Shift+Space` are ever sent. It tells us when a default shortcut is unusable on a platform. |
| `settings_changed` | `setting`, `from_value`, `to_value` | Records toggles for a small set of features (cleanup, edit mode, remote speech, auto-dictionary) so we know which are used. |
| `analytics_opt_out` | (none) | Recorded once if you turn analytics off, so we know the opt-out rate. |

### Properties on every event

Every event carries the app version (`app_version`), your OS (`platform`), and how Glimpse was installed (`install_type`, for example the Microsoft Store, Homebrew, or a direct download).

### The install profile

Once per install we record a profile with the app version, OS, install type, your CPU architecture (`arch`, Apple Silicon or Intel/x86), and an install date. This tells us which platforms and versions to support, for example whether to keep optimizing for Intel Macs.

### Crash and error context

`$exception` covers both native crashes and UI errors. Alongside a bounded crash type and a sanitized code location, it carries a diagnostics block describing the app's configuration at the time: OS, CPU architecture and features, which speech model was selected and whether it was local or cloud, the local model's engine and family, the cloud speech provider name if one was enabled, and whether language model features were on. This is what makes a crash report actionable. It is configuration, not content: no transcripts, no audio, no keys, no error text.

### Bounded values

All `reason`, `stage`, and crash type values are mapped to a fixed set of codes (see `classify_failure_reason` and `classify_panic` in the analytics source). Free-form error text is never sent. Where an error has a cause chain, only the bounded classification derived from it is sent, never the chain itself.

Each event is associated with a random install ID, not your name, your identity, or your IP address. All data is stored in the EU via [PostHog EU](https://posthog.com/).

## What we never track

- Transcripts or audio
- API keys or prompts
- Crash or error messages (only bounded category codes and a code location)
- The names of apps or websites you dictate into
- Your dictionary entries or word replacements
- File paths or library item titles
- Any personally identifiable information

## Opting out

Analytics can be disabled at any time in **Settings → App**. The change takes effect as soon as the setting is saved.

## Why analytics matter

Building Glimpse means constantly making decisions: what to build next, what to improve, and just as importantly, what to cut. Analytics help make those decisions based on what people actually use.

A good example: Glimpse once supported Moonshine models on the transcribe-rs backend. After about a month, the data showed they'd been used exactly once, by us. That's the kind of signal that saves everyone time. Without it, features can linger long past their expiration date.

They also catch things no bug report would. In 1.0.6 the data showed a group of Windows users who finished setup, downloaded a model, and then never dictated once, some with the app left open for over an hour. The cause turned out to be the default shortcut: Windows swallows Alt+Space into its own window menu, so Glimpse never received the keypress. Nobody reported it, because from the outside it just looked like the app didn't work.

Privacy is important. For many people, it's the main reason they use Glimpse. So a final reassurance: when analytics are enabled, they are fully anonymous and GDPR compliant. The data is only accessible to the Glimpse team and is used strictly to improve the app. Your data will never be sold. This applies to cloud mode as well.

**Your data is yours, not ours to share.**
