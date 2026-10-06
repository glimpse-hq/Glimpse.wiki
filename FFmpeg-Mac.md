## Quick Issues

- [“FFmpeg is required to import this file.”](#ffmpeg-is-required-to-import-this-file)
- [“Not a valid audio file.”](#not-a-valid-audio-file)
- [Install FFmpeg](#install-ffmpeg)
- [Quick check](#quick-check)
- [Still not working?](#still-not-working)

---

## “FFmpeg is required to import this file.”

Glimpse reads `wav`, `mp3`, `m4a`, `aac`, `ogg`, `flac`, `mp4`, `mov`, `webm`, and `mkv` files on its own. It only needs **FFmpeg** for a file in a codec it can't decode, and shows this message when it can't find FFmpeg for one of those.

Fix: [Install FFmpeg](#install-ffmpeg), then restart Glimpse.

---

## “Not a valid audio file.”

The file isn’t actually audio (example: a `.txt` renamed to `.mp3`),  
or it’s corrupt/unreadable.

Fix: re‑export the file as real audio

---

## Install FFmpeg

### Option 1 – The automatic way (uses Homebrew)

Open **Terminal** and paste:
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

When it finishes, paste:
```bash
brew install ffmpeg
```

Quit Terminal, restart Glimpse, and try again.

---

### Option 2 – The “manual” way (no Homebrew needed)

1. Go to [https://ffmpeg.org/download.html](https://ffmpeg.org/download.html) and grab a macOS build.
2. Unzip it.
3. Copy `ffmpeg` into a PATH folder (e.g. `/usr/local/bin`).

Create the folder if needed:
```bash
sudo mkdir -p /usr/local/bin
```

Copy the file:
```bash
sudo cp ~/Downloads/ffmpeg /usr/local/bin/
```

Restart Glimpse and try again.

---

## Quick check

```bash
ffmpeg -version
```

If you see `ffmpeg version …`, you’re set.  
If you see “command not found,” it isn’t on PATH yet.

---

## Still not working?

- Restart Glimpse after installing.
- If you launch Glimpse from Terminal, run `ffmpeg -version` in that same Terminal.
- After Homebrew installs, close and reopen Terminal once.

Still stuck? Open an issue and paste the exact error message.