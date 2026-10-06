# Glimpse Wiki

Voice dictation and meeting transcription that run on your computer. Open source, on Mac and Windows.

Dictation is free with no word limits on every model, and it works offline. A license adds the extras, like recording meetings, AI cleanup and transcribing audio and video.

[Download](https://tryglimpse.cc/download) · [Website](https://tryglimpse.cc/) · [Pricing](https://tryglimpse.cc/#pricing) · [Privacy](https://tryglimpse.cc/privacy) · [Source](https://github.com/glimpse-hq/Glimpse)

---

## Getting started

1. [Download Glimpse](https://tryglimpse.cc/download) for macOS 14+ or Windows 10+. On Windows it's also on the [Microsoft Store](https://apps.microsoft.com/detail/9PJWF4W8V4WG).
2. Open Glimpse and go through setup. Your speech model downloads in the background while you finish.
3. Press your shortcut, talk, and your words show up wherever you're typing.

Speech models live in **Settings → Models**. AI writing is in **Settings → Providers**.

## Free, always

- **Local transcription**, offline, with Neural Engine support on Apple Silicon.
- **Custom dictionary** for names, brands, and terms.
- **Auto Dictionary** that picks up your words on its own.
- **Replacements**: say "my address," get the full thing.
- **History and search**.
- **Import** your dictionary, replacements, and history from another dictation app.

## With a license

Included in the 14-day trial:

- **Recording Mode**: record meetings, calls and lectures from your microphone and your computer's audio, or only the apps you pick. Follow a live transcript while you record, and drop bookmarks.
- **Speaker detection**: NVIDIA Nemotron 3 Diarization labels up to 8 speakers on your computer, live and after the recording.
- **Library**: drop in audio or video, scrub the synced transcript, assign speakers, export to `.txt`, `.md`, `.srt`, `.vtt`.
- **AI Cleanup** with your own LLM.
- **Edit Mode**: highlight text, say what you want, watch it rewrite in place.
- **Personalization**: different tones per app or site, with [snippets](snippets).

License only, not included in the trial:

- **Local API**: an OpenAI-compatible speech endpoint on your machine.
- **[CLI](CLI)**: an optional `glimpse` terminal command.

Editions are Solo ($25 one-time, 1 device), Plus ($39 one-time, up to 3 devices) and Business ($48 per seat per year). Buy or paste a license key in **Settings → Account**.

## Guides

- [Personalization Snippets](snippets)
- [CLI](CLI) and [CLI integrations](integrations)
- [Analytics](Analytics)
- Installing FFmpeg: [macOS](FFmpeg-Mac) · [Windows](ffmpeg-windows)

## Privacy

Transcription stays on-device by default. Glimpse never collects your transcripts, audio, prompts, or API keys. Anonymous usage telemetry is tied to a random install ID, not your identity, and stored in the EU. See [Analytics](Analytics) for the full breakdown. Opt out anytime in **Settings → App**.

If you turn on a cloud speech provider or an external LLM provider, audio or text goes straight to that provider when those features run. Your API keys stay local.

## Help and contributing

- Found a bug or have a request? [Open an issue](https://github.com/glimpse-hq/Glimpse/issues) or email [hello@tryglimpse.cc](mailto:hello@tryglimpse.cc).
- Want to help? See the [Contributing Guide](https://github.com/glimpse-hq/Glimpse/blob/main/CONTRIBUTING.md).
