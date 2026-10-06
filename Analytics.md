# Analytics

Glimpse collects anonymous, opt-out usage analytics. This page is the source of truth for exactly what is sent. It is kept in sync with the analytics source (`src-tauri/src/analytics/`), so if something here disagrees with the code, the code is right and this page is a bug.

## What we track

| Event | Properties | Why |
| --- | --- | --- |
| `app_installed` | (none) | Measures new installs. |
| `app_started` | `mic_permission`, `accessibility_permission` (macOS) | Measures how many people actively use Glimpse. Also refreshes the install profile described below. The microphone value is only what the app already knew (`granted`, `denied`, or `unknown`); it never triggers a fresh permission check. |
| `app_exited` | `uptime_seconds`, `transcription_count` | Shows session length and overall usage volume. |
| `unclean_exit` | `crashed_version`, `cause`, `uptime_bucket`, `dictation_interrupted`, `recording_session_interrupted`, `update_pending`, `had_crash_marker`, `session_started_at` | Sent on launch when the previous run ended without quitting normally. `cause` is `reboot` (the computer restarted since), `update` (an update was being installed), or `unknown`. `uptime_bucket` is a range such as `10_60m`. The flags say whether a dictation or recording was in progress. This is how we measure crashes the app could not report itself, like a force quit or a crash inside a system library. |
| `$exception` | `$exception_list`, `$exception_fingerprint`, plus the context below | Diagnoses crashes and UI errors. Never the crash or error message. |
| `transcription_completed` | `mode`, `model`, `llm_cleaned`, `llm_outcome`, `audio_duration_seconds`, `transcription_duration_seconds`, `asr_seconds`, `llm_seconds`, `insert_latency_seconds`, `word_count`, `audio_source`, `retry`, `trigger`, `action`, `personality`, `language`, `detected_language`, `tracks` | Reveals which models and features people actually use, and how fast each step runs: the speech model, the language model, and the time from releasing the shortcut to the text appearing. `audio_source` is `microphone`, `uploaded_file`, `recording`, or `cli`. `trigger` is `hold` or `toggle`. `action` is `dictate`, `edit`, or `cleanup_shortcut`. `personality` is `none`, a built-in personality such as `builtin:email`, or `custom`, never its name or prompt. `language` is your language setting (`auto`, a language code, or `other`); `detected_language` is what the model heard when the setting is `auto`. `llm_outcome` is `off`, `ok`, `failed`, or `skipped`. `tracks` is 1 or 2 for recordings. |
| `transcription_failed` | `stage`, `mode`, `model`, `reason`, `error_type`, `os_error`, `audio_duration_seconds`, `audio_source` | Helps diagnose and fix failures faster. `reason` is a bounded code, never the raw error. When inserting the text failed (`stage` `auto_paste`), it also records whether accessibility access was granted when last checked. |
| `transcription_fallback` | `remote_model`, `local_model`, `reason`, `outcome` | Tracks when cloud speech falls back to a local model, and why. |
| `dictation_discarded` | `reason`, `audio_length`, `level`, `model`, `engine` | Counts dictations the app threw away before they reached you, so silent failures are visible. `reason` is one of `too_short`, `too_quiet`, `no_speech`, `empty_buffer`, `empty_transcript`. `audio_length` is a bucket (`under_1s`, `1_to_3s`, `3_to_10s`, `over_10s`) that separates accidental taps from real speech the model returned nothing for. `level` is how loud the recording was as a bucket (`silent`, `low`, `normal`, `loud`), which separates a quiet microphone from a model that heard nothing. `engine` is the speech engine family. |
| `dictation_cancelled` | `stage`, `how`, `audio_length` | Counts dictations you cancelled, the step it was on (`recording`, `transcribing`, `cleanup`), and how (`escape` or `shortcut`). A high rate would mean the shortcut fires when people don't mean it to. |
| `dictation_stalled` | `stage`, `model`, `mode`, `audio_length` | Sent once if a dictation is still running well past its expected time, with the step it was stuck on. It never interrupts the dictation. |
| `llm_failed` | `kind`, `provider_kind`, `reason`, `status`, `transient` | Records that the language model step failed and the raw text was used instead. `kind` is `cleanup` or `edit`. `provider_kind` is a built-in provider id such as `openai` or `ollama`, or `custom`; never the endpoint or a model name you typed. `status` is the HTTP status code. |
| `llm_skipped` | `kind`, `reason` | Sent at most once per session when the language model step was skipped because the provider was unreachable at the last check. |
| `paste_edited` | `edit`, `model` | Only with Auto Dictionary on: whether you changed the dictated words shortly after they were inserted, as `none`, `small` (a tenth of the words or less), or `large`. It compares models by how often their output needs fixing. The text itself never leaves the device. |
| `first_dictation_attempted` | `outcome` | Sent once per install, the first time you press a dictation shortcut. `outcome` is `started`, `mic_blocked`, or `start_failed`. This is how we find people who finished setup but could never dictate. |
| `recording_failed` | `stage`, `reason`, `error_type`, `os_error`, `input` | Diagnoses audio capture and input-device problems. `input` records whether the default or a selected microphone was requested, never its name. |
| `recording_session_started` | `mic`, `system` | Counts recordings in Recording Mode: whether the microphone is on, and whether system audio is off, the whole computer, or selected apps (`none`, `all`, `app`). Never which apps. |
| `recording_session_failed` | `stage`, `reason`, `error_type`, `os_error`, `system` | Diagnoses recordings that could not start, and at which step (`no_model`, `permission`, `setup`, `start_system`, `start_mic`). |
| `recording_session_ended` | `outcome`, `duration`, `paused`, `bookmarks`, `mic`, `system`, plus `stage` and `reason` on failure | Records how a recording ended (`saved`, `discarded`, `failed`), its length as a range (`under_5m`, `5_30m`, `30_90m`, `over_90m`), whether you paused, and a bookmark count range. Never the recording's name, audio, or transcript. |
| `recording_recovered` | `recovered`, `failed` | Counts recordings interrupted by a crash or quit that were saved to the Library on the next launch. |
| `permission_prompt_opened` | `permission` | Records that Glimpse opened a system permission page, currently only `system_audio`. |
| `screen_viewed` | `screen` | Which main screen you opened: `home`, `dictionary`, `brain`, `library`, or `record`. |
| `integration_used` | `surface`, `command` | Sent once per session per command when an outside tool drives Glimpse. `surface` is `cli`, `raycast`, `shortcuts`, or `api`; `command` is a fixed command name such as `dictionary.add` or `transcriptions`. Never its arguments, files, or text. |
| `shortcut_failed` | `stage`, `reason`, `error_type`, `os_error` | Sent at most once per session when global shortcuts stop working or can't start (`worker_exit`, `keyboard_hook`, `mouse_hook`, `event_tap`, `event_tap_disabled`, `register`). From the outside this just looks like the app ignoring the shortcut, so nobody reports it. |
| `model_downloaded` | `model` | Shows which models are most popular so support can be prioritized. |
| `model_download_failed` | `model`, `stage`, `reason`, `error_type`, `os_error` | Diagnoses failed model downloads and installs. |
| `model_changed` | `from`, `to` | Shows which models people switch between and which they leave. |
| `model_deleted` | `model` | Shows which downloaded models people remove. |
| `update_installed` | `from_version`, `source` | Records that an update finished installing, from which version, and whether it was `auto` or `manual`. |
| `update_failed` | `source`, `stage`, `version`, `reason`, `error_type`, `os_error` | Diagnoses failed manual or automatic updates. |
| `onboarding_step_viewed` | `step` | Shows where people drop off during first-run setup. Only a bounded step name, never form contents. |
| `onboarding_source_selected` | `source` | Records how you said you found Glimpse during setup, from a fixed list: `search`, `ai`, `friend`, `reddit`, `youtube`, `x`, `product_hunt`, `microsoft_store`, or `other`. Tells us which channels actually bring people in. |
| `onboarding_completed` | `smart_shortcut`, `first_dictation`, `mic_granted`, `accessibility_granted` | Measures how many people complete setup, which dictation shortcut they end up on, whether they did the practice dictation, and whether the microphone and accessibility permissions were granted at that point. The shortcut is normalized through the parser, so only values like `Ctrl+Shift+Space` are ever sent. It tells us when a default shortcut is unusable on a platform. |
| `settings_changed` | `setting`, `from_value`, `to_value` | Records toggles for a small set of features (cleanup shortcuts, remote speech, auto-dictionary) so we know which are used. |
| `feature_used` | `feature` | Counts use of built-in features so we know what to keep improving. `feature` is one of `dictionary`, `replacements`, `import`, `library`. Never the contents: not your words, replacements, what was imported, or what is in your Library. |
| `personalities_changed` | `custom_count` | Sent when the number of personalities you created changes, as a range (`0`, `1`, `2_5`, `6_plus`). Never their names or prompts. |
| `trial_expired` | (none) | Sent once per install when the trial runs out without a license. |
| `paywall_shown`, `paywall_clicked` | `source` | Shows where people meet the license prompt and whether they act on it. `source` is a bounded screen name such as `sidebar_lock`, `home_pill`, `trial_toast`, `settings_account`, or `onboarding`. |
| `gate_blocked` | `feature` | Records which locked feature someone ran into after the trial: `personalization`, `library`, `record`, `cleanup`, `providers`, `api`, or `other`. |
| `checkout_returned` | (none) | Records that the checkout link brought you back into the app, so we can see if the purchase flow completes. |
| `license_activated` | `edition`, `trial_day`, `via` | Records a successful activation, the edition, on which day of the trial it happened, and how: after coming back from checkout (`deep_link`), or by pasting a key (`pasted_key`) or an order id (`pasted_order_id`). Never the key. |
| `license_activation_failed` | `reason`, `input_shape` | Diagnoses failed activations. `reason` is a bounded code (`not_found`, `device_limit`, `network`, and so on). `input_shape` says only whether what was pasted looked like a key, an order id, a masked key, or a discount code, never the text itself. |
| `survey_prompt_shown`, `review_prompt_shown`, `star_prompt_shown` | `dictations`, `days_installed` | Records that a one-time ask appeared, with usage as coarse buckets (for example `under_25` dictations, `7_13` days). |
| `*_prompt_opened`, `*_prompt_dismissed` | (none) | Records whether the ask was opened or dismissed. Never any answer you give. |
| `analytics_opt_out` | (none) | Recorded once if you turn analytics off, so we know the opt-out rate. |

### Properties on every event

Every event carries the app version (`app_version`), your OS (`platform`), how Glimpse was installed (`install_type`, for example the Microsoft Store, Homebrew, or a direct download), and your license state (`license_status`: trial, active, or expired, plus `license_edition` if you have one).

### The install profile

Once per install we record a profile with the app version, OS, install type, your CPU architecture (`arch`, Apple Silicon or Intel/x86), and an install date. Each launch also records a coarse hardware class: memory as a range (`ram_bucket`, for example `16`), the chip family (`chip`, for example `m2_pro`, `intel`, or `amd`), and on Windows the graphics vendor (`gpu_vendor`: `nvidia`, `amd`, `intel`, or `other`). This tells us which platforms and machines to support, for example whether to keep optimizing for Intel Macs, and which models are fast enough on which hardware.

On every launch the profile is refreshed with your license status and edition, the selected speech model, your lifetime word and dictation counts, your dictation language setting (`speech_language`), the language the app is shown in (`ui_locale`), and your OS display language as a two-letter code (`system_language`), which tells us which translations are worth doing. This lets us compare, say, how trial users and paid users use the app without attaching any of it to an identity.

### Crash and error context

`$exception` covers both crashes and UI errors. Alongside a bounded crash type and a sanitized code location, it carries a diagnostics block describing the app's configuration at the time: OS, CPU architecture and features, which speech model was selected and whether it was local or cloud, the local model's engine and family, the cloud speech provider if one was enabled (a built-in provider id or `custom`), whether language model features were on, and what the app was doing (`activity`: idle, recording, transcribing, cleaning up, inserting, recording a session, loading a model, or updating). A crash in the app's own code also records the name of the thread it happened on, with any numbers removed. This is what makes a crash report actionable. It is configuration, not content: no transcripts, no audio, no keys, no error text.

The code location keeps the library's name and version plus the file inside it (for example `tao-0.35.3/src/.../runner.rs:371`), never the path on your computer.

If the app died in a way it could not record itself, the next launch looks for the crash report your OS saved for that run (macOS `DiagnosticReports`, Windows Error Reporting) and sends only the exception type or code, the signal, and frames as `module+offset` (up to 20 on macOS, the faulting module on Windows). Paths, thread names, and any message text in the report stay on your device.

### Bounded values

All `reason`, `stage`, and crash type values are mapped to a fixed set of codes (see `classify.rs` and `crash.rs` in the analytics source). Free-form error text is never sent. Where an error has a cause chain, only the bounded classification derived from it is sent, never the chain itself. `error_type` names the kind of error that matched (for example `io`, `cpal` for audio, or `reqwest` for network), and `os_error` is the numeric error code from the operating system, when there is one.

Model names from a cloud speech provider are reduced to well-known public model ids; anything you typed that isn't one of them is sent as `custom`.

Each event is associated with a random install ID, not your name, your identity, or your IP address. All data is stored in the EU via [PostHog EU](https://posthog.com/).

## What we never track

- Transcripts or audio
- API keys or prompts
- Crash or error messages (only bounded category codes and a code location)
- The names of apps or websites you dictate into, or of the apps you record
- Recording names or anything in your Library
- Model, provider, or personality names you type in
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
