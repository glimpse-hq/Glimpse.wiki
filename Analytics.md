## What we track

| Event | Properties | Why |
|---|---|---|
| `app_installed` | — | Measures new installs. |
| `app_started` | — | Measures how many people actively use Glimpse. |
| `app_exited` | `uptime_seconds`, `transcription_count` | Shows session length and overall usage volume. |
| `app_crashed` | `crashed_version`, `location` | Helps diagnose stability issues. |
| `transcription_completed` | `mode`, `model`, `llm_cleaned`, `audio_duration_seconds`, `word_count` | Reveals which models and features people actually use. |
| `transcription_failed` | `stage`, `reason` | Helps diagnose and fix failures faster. |
| `model_downloaded` | `model` | Shows which models are most popular so support can be prioritized. |
| `onboarding_completed` | — | Measures how many users complete setup. |
| `analytics_opt_out` | — | Recorded once if you turn analytics off, so we know the opt-out rate. |

Every event also carries coarse, non-identifying context: the app version, your OS (macOS or Windows), and your CPU architecture (Apple Silicon or Intel/x86). Once per install we record an install date. This tells us which platforms and versions to support — for example, whether to keep optimizing for Intel Macs.

Each event is associated with a random install ID — not your name, your identity, or your IP address. All data is stored in the EU via [PostHog EU](https://posthog.com/).

## What we never track

- Transcripts or audio
- API keys or prompts
- Crash messages
- Any personally identifiable information

## Opting out

Analytics can be disabled at any time in **Settings → App**. The change takes effect as soon as the setting is saved.

## Why analytics matter

Building Glimpse means constantly making decisions: what to build next, what to improve, and — just as importantly — what to cut. Analytics help make those decisions based on what people actually use.

A good example: Glimpse once supported Moonshine models on the transcribe-rs backend. After about a month, the data showed they'd been used exactly once — by us. That's the kind of signal that saves everyone time. Without it, features can linger long past their expiration date.

Privacy is important — for many people, it's the main reason they use Glimpse. So a final reassurance: when analytics are enabled, they are fully anonymous and GDPR compliant. The data is only accessible to the Glimpse team and is used strictly to improve the app. Your data will never be sold. This applies to cloud mode as well.

**Your data is yours, not ours to share.**
