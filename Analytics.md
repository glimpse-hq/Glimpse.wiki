# Analytics

Glimpse collects anonymous, opt-out usage analytics. This page is the source of truth for exactly what is sent. It is kept in sync with the analytics source (`src-tauri/src/analytics.rs`), so if something here disagrees with the code, the code is right and this page is a bug.

## What we track

| Event | Properties | Why |
| --- | --- | --- |
| `app_installed` | (none) | Measures new installs. |
| `app_started` | (none) | Measures how many people actively use Glimpse. Also refreshes the install profile described below. |
| `app_exited` | `uptime_seconds`, `transcription_count` | Shows session length and overall usage volume. |
| `$exception` | `$exception_list`, `$exception_fingerprint`, plus the context below | Diagnoses native crashes and UI errors. Never the crash or error message. |
| `transcription_completed` | `mode`, `model`, `llm_cleaned`, `audio_duration_seconds`, `transcription_duration_seconds`, `word_count`, `audio_source` | Reveals which models and features people actually use, and how fast transcription runs. |
| `transcription_failed` | `stage`, `mode`, `model`, `reason`, `audio_duration_seconds`, `audio_source` | Helps diagnose and fix failures faster. `reason` is a bounded code, never the raw error. |
| `transcription_fallback` | `remote_model`, `local_model`, `reason`, `outcome` | Tracks when cloud speech falls back to a local model, and why. |
| `dictation_discarded` | `reason`, `audio_length`, `model` | Counts dictations the app threw away before they reached you, so silent failures are visible. `reason` is one of `too_short`, `too_quiet`, `no_speech`, `empty_buffer`, `empty_transcript`. `audio_length` is a bucket (`under_1s`, `1_to_3s`, `3_to_10s`, `over_10s`) that separates accidental taps from real speech the model returned nothing for. |
| `first_dictation_attempted` | `outcome` | Sent once per install, the first time you press a dictation shortcut. `outcome` is `started`, `mic_blocked`, or `start_failed`. This is how we find people who finished setup but could never dictate. |
| `recording_failed` | `stage`, `reason`, `input` | Diagnoses audio capture and input-device problems. `input` records whether the default or a selected microphone was requested, never its name. |
| `model_downloaded` | `model` | Shows which models are most popular so support can be prioritized. |
| `model_download_failed` | `model`, `stage`, `reason` | Diagnoses failed model downloads and installs. |
| `update_failed` | `source`, `stage`, `version`, `reason` | Diagnoses failed manual or automatic updates. |
| `onboarding_step_viewed` | `step` | Shows where people drop off during first-run setup. Only a bounded step name, never form contents. |
| `onboarding_completed` | `smart_shortcut`, `first_dictation`, `mic_granted`, `accessibility_granted` | Measures how many people complete setup, which dictation shortcut they end up on, whether they did the practice dictation, and whether the microphone and accessibility permissions were granted at that point. The shortcut is normalized through the parser, so only values like `Ctrl+Shift+Space` are ever sent. It tells us when a default shortcut is unusable on a platform. |
| `settings_changed` | `setting`, `from_value`, `to_value` | Records toggles for a small set of features (cleanup, edit mode, remote speech, auto-dictionary) so we know which are used. |
| `feature_used` | `feature` | Counts use of built-in features so we know what to keep improving. `feature` is one of `dictionary`, `replacements`, `personalities`, `import`, `library`, `local_api`. Never the contents: not your words, replacements, personality text, or what was imported. |
| `trial_expired` | (none) | Sent once per install when the trial runs out without a license. |
| `paywall_shown`, `paywall_clicked` | `source` | Shows where people meet the license prompt and whether they act on it. `source` is a bounded screen name such as `sidebar_lock`, `home_pill`, `trial_toast`, `settings_account`, or `onboarding`. |
| `gate_blocked` | `feature` | Records which locked feature someone ran into after the trial: `personalization`, `library`, `cleanup`, `providers`, `api`, or `other`. |
| `checkout_returned` | (none) | Records that the checkout link brought you back into the app, so we can see if the purchase flow completes. |
| `license_activated` | `edition`, `trial_day` | Records a successful activation, the edition, and on which day of the trial it happened. Never the key. |
| `license_activation_failed` | `reason`, `input_shape` | Diagnoses failed activations. `reason` is a bounded code (`not_found`, `device_limit`, `network`, and so on). `input_shape` says only whether what was pasted looked like a key, an order id, a masked key, or a discount code, never the text itself. |
| `survey_prompt_shown`, `review_prompt_shown`, `star_prompt_shown` | `dictations`, `days_installed` | Records that a one-time ask appeared, with usage as coarse buckets (for example `under_25` dictations, `7_13` days). |
| `*_prompt_opened`, `*_prompt_dismissed` | (none) | Records whether the ask was opened or dismissed. Never any answer you give. |
| `analytics_opt_out` | (none) | Recorded once if you turn analytics off, so we know the opt-out rate. |

### Properties on every event

Every event carries the app version (`app_version`), your OS (`platform`), how Glimpse was installed (`install_type`, for example the Microsoft Store, Homebrew, or a direct download), and your license state (`license_status`: trial, active, or expired, plus `license_edition` if you have one).

### The install profile

Once per install we record a profile with the app version, OS, install type, your CPU architecture (`arch`, Apple Silicon or Intel/x86), and an install date. This tells us which platforms and versions to support, for example whether to keep optimizing for Intel Macs.

On every launch the profile is refreshed with your license status and edition, the selected speech model, and your lifetime word and dictation counts. This lets us compare, say, how trial users and paid users use the app without attaching any of it to an identity.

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
