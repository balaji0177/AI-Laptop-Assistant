# AURA — Voice Control Panel (Browser Edition)

AURA is a browser-based AI voice assistant: a single-page HUD-style control panel with live speech recognition, text-to-speech, an AI chat fallback (via the Anthropic API), quick web commands (open sites, search Google/YouTube/Wikipedia), notes, and a persisted conversation log.

**[Live demo →](#)** *(update this link once GitHub Pages is enabled — see below)*

## Features

- 🎙️ Voice input via the Web Speech API, with a reactive waveform orb
- 🔊 Text-to-speech replies (voice, rate, and mute all configurable)
- 🤖 Free-text questions fall through to a live AI response
- 🌐 Browser-native commands: open YouTube/Gmail/Maps/GitHub/etc., search Google/YouTube/Wikipedia, time & date
- 📝 Notes and conversation history, persisted across sessions
- 🛡️ Honest about what a browser *can't* do (OS shutdown, CPU/RAM stats, real screenshots) instead of faking it

## Tech

Plain HTML, CSS, and vanilla JavaScript — no build step, no dependencies. Works in any static file host or directly opened from disk (voice features need Chrome or Edge; other browsers fall back to typed commands).

## Running locally

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
# just open it — no server or install needed
open index.html        # macOS
start index.html        # Windows
xdg-open index.html     # Linux
```

For voice recognition permissions to work reliably, serving it over a local server (rather than a `file://` URL) is recommended:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploying with GitHub Pages

1. Push this repo to GitHub (see commands below).
2. In the repo, go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to `Deploy from a branch`, branch `main`, folder `/ (root)`.
4. Save — your site will be live at `https://<your-username>.github.io/<your-repo>/` within a minute or two.

## Pushing this project to GitHub

```bash
git init
git add .
git commit -m "Initial commit: AURA voice control panel"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

## Project structure

```
.
├── index.html      # the entire app — markup, styles, and script
├── README.md
├── .gitignore
└── LICENSE
```

## Notes on scope

This project began as a spec for a Python desktop assistant (voice automation, OS control, `psutil` system stats, SQLite storage). This build reimagines it for the browser: anything a website genuinely can do (voice, search, AI chat, notes) is real and working; anything a browser is sandboxed away from (shutting down your machine, reading CPU/RAM, taking OS-level screenshots) is called out honestly in the UI rather than simulated.

## License

MIT — see [LICENSE](./LICENSE).
