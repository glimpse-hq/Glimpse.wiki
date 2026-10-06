# CLI

Glimpse ships a `glimpse` command that does more than transcribe a file. It covers two things:

- a **speech engine** for running, serving, and managing models from the terminal, and
- a **scripting surface for the app**: your history, dictionary, replacements, library, recordings, model selection, and the local API, so Finder Quick Actions, Shortcuts, Raycast, and shell scripts can drive Glimpse without clicking around.

## Quick links

- [Install the CLI](#install-the-cli)
- [How it works](#how-it-works)
- [Output and exit codes](#output-and-exit-codes)
- [transcribe](#transcribe), [models](#models), [serve](#serve)
- [history](#history), [dictionary](#dictionary), [replacements](#replacements)
- [model](#model), [library](#library), [record](#record), [open](#open), [status](#status), [api](#api)
- [Recipes](#recipes)
- [Cache and data locations](#cache-and-data-locations)
- [Audio formats](#audio-formats)
- [Troubleshooting](#troubleshooting)

---

## Install the CLI

The `glimpse` command isn't on your PATH by default. You install it from inside the app.

1. Open Glimpse.
2. Go to **Settings, About**.
3. Under **Command line**, click **Install CLI**.

That creates `~/.local/bin/glimpse` pointing at the Glimpse binary (a symlink on macOS, a small `.cmd` shim on Windows). The CLI needs an active [license](https://tryglimpse.cc/#pricing) for the install button to be enabled. The 14-day trial doesn't include it. Use **Uninstall** in the same row to remove it.

If `glimpse` isn't found afterward, make sure `~/.local/bin` is on your PATH and restart your shell. The About screen flags this for you when the directory isn't on PATH.

---

## How it works

Commands fall into three buckets depending on whether they need the running app.

| Bucket | Commands | App needed? |
|--------|----------|-------------|
| **Headless reads**, query the local databases directly | `history …`, `dictionary list`, `replacements list`, `model list`, `library status / list / export` | No. Glimpse just has to have run once so the databases exist. |
| **App actions**, change state or transcribe with your settings | `dictionary add / remove`, `replacements add / remove`, `model set`, `library import`, `record start`, `open`, `api start / stop` | Yes. The CLI talks to the app over a local control socket and launches it in the background if it isn't running. |
| **Engine**, standalone speech with no app | `models …`, `serve` | No. These run the bundled speech engine directly. |

Some commands connect to the app only if it's already running, and never launch it: **`status`**, **`api status`**, **`record`** (everything except `record start`), and **`transcribe`**. They report a clear "app not running" (or, for `record`, "No recording is in progress.") instead.

**Licensing.** Installing the CLI and running app actions or engine commands require an active license, and the trial doesn't count. App actions are checked when the command reaches the app. Headless reads need neither a license nor a running app.

**The control socket** is a per-user local socket (a Unix domain socket on macOS, a named pipe on Windows). The name includes your username so accounts on a shared machine can't collide.

---

## Output and exit codes

Add `--json` to any command for machine-readable output: `{"ok":true, …}` on success, and `{"ok":false,"error":"…"}` on stderr when it fails.

| Exit | Meaning |
|------|---------|
| `0` | Success |
| `1` | User error (bad args, file or item not found, not licensed) |
| `2` | App required but not running, or it couldn't be launched |
| `3` | Job failed (transcription or import error) |
| `4` | Cancelled, or `--wait` timed out |

---

## transcribe

`transcribe` runs in the app with the model you selected in Glimpse, the same as dictating or importing into the Library. If that's a cloud model, the audio goes to your provider, and falls back to a local model if the provider fails. It applies your language, dictionary, replacements, and (optionally) LLM cleanup.

Needs Glimpse running. It won't auto-launch; you'll get exit code `2` if it's closed.

```
glimpse transcribe ~/Desktop/meeting.m4a                       # writes meeting.txt beside it
glimpse transcribe meeting.m4a --output ~/Desktop/notes.txt
glimpse transcribe *.m4a --output-dir ~/Desktop/transcripts --json
glimpse transcribe clip.wav --stdout
glimpse transcribe interview.m4a --local                       # keep the audio on this device
```

| Flag | Description |
|------|-------------|
| `--output <path>` | Write the transcript to this file (single input only) |
| `--output-dir <dir>` | With multiple inputs, write `<dir>/<basename><suffix>` for each |
| `--suffix <ext>` | Output extension when inferring paths (default `.txt`) |
| `--stdout` | Print the transcript instead of writing a file |
| `--language <code>` | Override the language for this run |
| `--model <id>` | Use this model instead of your selected one (an id from `model list`, local or cloud) |
| `--local` | Use a downloaded local model so the audio stays on this device: your local model if it's downloaded, otherwise another downloaded one |
| `--cleanup` / `--no-cleanup` | Force or skip LLM cleanup regardless of your setting |
| `--json` | Emit a structured result per file |

With no `--output`, `--output-dir`, or `--stdout`, it writes a sibling `<name>.txt` next to each input and prints the path. `--output` is single-file only; use `--output-dir` for batches. `transcribe` does not create library items. Use [`library import`](#library) for that.

If the model isn't downloaded, it says so, for example "Parakeet TDT V3 isn't downloaded. Download it in Glimpse or pass --model." With no local model at all, `--local` fails with "Download a local model in Glimpse first."

---

## models

Low-level model cache commands for the speech engine (engine command, no app needed). To download the models Glimpse offers, use **Settings → Models** in the app, then pick one with [`model set`](#model).

```
glimpse models list
glimpse models install my-whisper --url https://example.com/ggml-model.bin
glimpse models delete my-whisper
```

- **`list`** prints the ids of the models in the cache.
- **`install <id> --url <URL>`** downloads a Whisper model file into the cache under that id. `--artifact <name>` sets the file name (it defaults to the last part of the URL), and `--size <bytes>` and `--sha256 <hash>` check the download.
- **`delete <id>`** removes it.

`--json` and `--cache-dir <DIR>` are global and can sit anywhere on the line. See [Cache and data locations](#cache-and-data-locations) for where the cache is.

---

## serve

Run the engine as a standalone OpenAI-compatible HTTP server.

```
glimpse serve --model whisper_large_v3_turbo_q8
```

Defaults to `http://127.0.0.1:11435`. Endpoints: `GET /health`, `GET /v1/models`, `POST /v1/audio/transcriptions`, `POST /v1/models/{id}/install`, and `DELETE /v1/models/{id}`. `/v1/models` lists the models in the cache.

- `--model <id>`, a model from the cache to load and warm up before the first request
- `--engine <whisper|transcribe>`, the engine for that model (default `whisper`; `parakeet` and `nemotron` are accepted as names for `transcribe`)
- `--host` / `--port`, bind address
- `--api-key <KEY>`, require an API key on requests (or set `GLIMPSE_SPEECH_API_KEY`)
- `--cors`, allow browser clients
- `--remote-endpoint <URL>`, proxy to an upstream speech server (OpenAI-compatible, ElevenLabs, or Deepgram) instead of running locally
- `--remote-api-key` / `--remote-model`, credentials and model for that upstream (the key can also come from `GLIMPSE_SPEECH_REMOTE_API_KEY`)

> `serve` is the standalone engine, configured entirely by flags. To start the app's built-in local API using your in-app settings and saved keys, use [`api start`](#api) instead.

---

## history

Read-only dictation history, straight from the local database. No app, no license.

```
glimpse history last                       # text of the most recent dictation
glimpse history list --limit 20 --offset 0
glimpse history search "quarterly" --limit 20
glimpse history get <id>
glimpse history stats                       # lifetime words, duration, count
```

Plain output for `list` and `search` is tab-separated `id`, timestamp, and a one-line preview. With `--json` each record includes `text`, `raw_text`, `llm_cleaned`, `speech_model`, `llm_model`, `mode_name`, `word_count`, `audio_duration_seconds`, `audio_path`, `audio_available`, and `status`.

---

## dictionary

Your custom recognition words. `list` is headless; `add` and `remove` change live app state and launch Glimpse if needed.

```
glimpse dictionary list
glimpse dictionary add Tauri Raycast ACME
glimpse dictionary remove ACME
```

`remove` matches case-insensitively. Both writes return the resulting word list.

---

## replacements

Text replacements applied after transcription (`from` to `to`). Same split: `list` is headless, writes go through the app.

```
glimpse replacements list
glimpse replacements add --from "btw" --to "by the way"
glimpse replacements remove --from "btw"
```

`add` updates an existing entry with the same `from` (case-insensitive) rather than duplicating it.

---

## model

Pick the active speech model. `list` is headless; `set` changes live app state.

```
glimpse model list
glimpse model list --installed-only
glimpse model set parakeet_tdt_v3_gguf
glimpse model set remote
```

`list` prints one row per model. `*` marks the active one, then the model key, its state (`installed`, `available`, or `remote`), and a label. `set` takes a model key from that list, or `remote` to switch to remote speech.

---

## library

Import files into the Library (async, full pipeline) and read item state back.

```
glimpse library import ~/Downloads/podcast.mp4 --json
glimpse library import *.mp3 --wait --open
glimpse library status <id>
glimpse library list --limit 20 --status complete
glimpse library export <id> --to srt --output ~/Desktop/podcast.srt
```

**`import`** queues each file through the same pipeline as in-app import and returns immediately with job rows (`id`, `status`, `name`).

| Flag | Description |
|------|-------------|
| `--store-original` | Keep a copy of the source file in library storage |
| `--model <id>` | Transcribe with a specific model instead of your selected one (local or cloud) |
| `--open` | Bring up the app on the Library after queuing |
| `--wait` | Block until each job finishes (polls; times out after 1 hour, exit `4`) |

**`status`** and **`list`** are headless reads. `list --status` filters by state (`complete`, `transcribing`, `error`, …). With `--json` each item includes `kind` (`import` for imported files, `recording` for Recording Mode sessions) and `tracks` (`1` or `2` for recordings, `2` when system audio was captured next to the microphone; `null` for imports). **`export`** writes a completed item's transcript as `txt`, `md`, `srt`, or `vtt` (`--output` is required).

---

## record

Control Recording Mode in the app.

```
glimpse record status --json
glimpse record start
glimpse record pause
glimpse record resume
glimpse record bookmark
glimpse record finish --name "Weekly sync"
```

**`start`** launches Glimpse if needed and records with the sources of your last recording, the same as **Start Recording** in the menu bar. If you haven't recorded before, it opens the Record screen and fails with "Choose what to record in Glimpse first. The Record screen is open." **`finish`** stops and saves to the Library, where it's transcribed like any other recording. Without `--name` it gets the default name. The other subcommands never launch the app; when nothing is recording they fail with "No recording is in progress."

`status`, `start`, `pause`, and `resume` return the session:

```
{"ok":true,"app_running":true,"status":"recording","elapsed_ms":754000,"mic":true,"system":"all","bookmarks":2}
```

| Field | Meaning |
|-------|---------|
| `status` | `idle`, `recording`, `paused`, or `saving` |
| `elapsed_ms` | Recorded time, not counting pauses |
| `mic` | Whether the microphone is being recorded |
| `system` | System audio: `none`, `all`, or `app` (selected apps) |
| `bookmarks` | Number of bookmarks so far |

When Glimpse isn't running, `status` returns `{"ok":true,"app_running":false,"status":"idle"}`. `bookmark` returns `{"ok":true,"bookmark":{"id":"…","at_ms":…}}` and `finish` returns `{"ok":true,"item":{"id":"…","name":"…"}}`, the new Library item. Everything except `status` requires an active license.

---

## open

Bring up the app on a specific view. Always launches Glimpse if it's closed.

```
glimpse open                     # the main window, wherever you left it
glimpse open home                # history is an alias
glimpse open dictionary
glimpse open personalization
glimpse open library
glimpse open record
glimpse open models
glimpse open settings --tab account
```

| Target | Opens |
|--------|-------|
| `settings` (default) | The main window. Add `--tab models`, `--tab about`, or `--tab account` to land on a settings page. |
| `home` / `history` | Your dictation history |
| `dictionary` | Custom dictionary |
| `personalization` | Per-app and per-site personalities |
| `library` | Imported audio and video |
| `record` | The Record screen |
| `models` | Speech model manager |

`--json` returns `{"ok":true,"opened":"<target>"}`.

---

## status

Report runtime state. Connects only if Glimpse is already running, and never launches it.

```
glimpse status
glimpse status --json
```

Reports `app_running`, the recording `pill` state, the `active_model`, and whether the local API is up (`host` and `port` in `--json`). Use it in a Shortcut to avoid kicking off a job while you're mid-dictation.

---

## api

Control the app's built-in local API, the same server you can toggle in Settings, using your saved model, port, key, and CORS settings.

```
glimpse api status
glimpse api start
glimpse api stop
```

`status` reports without launching the app. `start` and `stop` route to the app (launching it if needed) and require an active license.

`start` takes `--host`, `--port`, `--api-key`, `--cors` / `--no-cors`, and `--model <id>` to override the saved settings for this run. The Local API only runs local models, never a cloud provider, so a cloud `--model` is rejected. `--model` picks the model kept loaded between requests (`auto` keeps none). If the saved one isn't downloaded anymore, `start` uses your local model, or else another downloaded one. With no local model downloaded, it fails with "Download a local model in Glimpse first."

---

## Recipes

| You want | Command |
|----------|---------|
| Finder, Transcribe to a text file | `glimpse transcribe "$@"` |
| Finder, Transcribe into the Library | `glimpse library import "$@" --open` |
| Shortcut, Copy last dictation | `glimpse history last` to clipboard |
| Shortcut, Add a dictionary word | `glimpse dictionary add "$1"` |
| Raycast, Search history | `glimpse history search "$1" --limit 20 --json` |
| Raycast, Switch model | `glimpse model set "$1"` |
| Open Glimpse on a view | `glimpse open library` (or `home`, `dictionary`, `personalization`, `models`) |
| Guard a Shortcut while recording | `glimpse status --json`, check `pill` |
| Raycast, Start or finish a recording | `glimpse record start`, `glimpse record finish --json` |

---

## Cache and data locations

Models Glimpse downloads in **Settings → Models**:

- **Mac:** `~/Library/Application Support/com.glimpse.data/models`
- **Windows:** `%APPDATA%\com.glimpse.data\models`

The engine commands (`models`, `serve`) use the same folder on Mac. On Windows they default to their own cache, `%LOCALAPPDATA%\Glimpse\glimpse-speech\data\models`, so pass `--cache-dir "%APPDATA%\com.glimpse.data\models"` to use the models the app downloaded. Override per-command with `--cache-dir`, or globally with `GLIMPSE_SPEECH_CACHE_DIR`.

Databases the headless reads use (under `com.glimpse.data`):

| Resource | Path |
|----------|------|
| History and library | `com.glimpse.data/transcriptions.db` |
| Settings (dictionary, replacements, active model) | `com.glimpse.data/Glimpse/settings.db` |
| Library media | `com.glimpse.data/library/` |

---

## Audio formats

`transcribe` and `library import` take `wav`, `mp3`, `m4a`, `aac`, `ogg`, and `flac` audio, and `mp4`, `mov`, `webm`, and `mkv` video. Glimpse decodes these itself, so you don't need anything else installed for most files.

If a file uses a codec Glimpse can't decode, it tries `ffmpeg` from your PATH instead. Without it, that file fails with "FFmpeg fallback is unavailable for this codec."

```
ffmpeg -version          # quick check
```

If that fails, see [FFmpeg Mac](FFmpeg-Mac) or [ffmpeg windows](ffmpeg-windows). You can also pre-convert:

```
ffmpeg -i input.mov -ar 16000 -ac 1 -c:a pcm_s16le output.wav
```

---

## Troubleshooting

- **`glimpse: command not found`.** Run **Install CLI** from Settings, About, make sure `~/.local/bin` is on your PATH, and restart your shell.
- **Exit code 2 or "Glimpse is not running".** The command needs the app. Most launch it for you; `status` and `transcribe` don't, so open Glimpse first.
- **"An active Glimpse license is required".** App actions and engine commands need a license, and the trial doesn't count. Check Settings, Account. Headless reads don't.
- **"FFmpeg fallback is unavailable for this codec".** Glimpse couldn't decode the file on its own. Install FFmpeg, or pre-convert to WAV.
- **A model "isn't downloaded".** Download it in **Settings → Models**, or pass `--model` with one from `glimpse model list --installed-only`.

Still stuck? Open an issue with the exact command and its error.
