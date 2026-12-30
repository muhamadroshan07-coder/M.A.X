# MAX — Native Mac Desktop Application

MAX is a single native macOS desktop assistant. It is **not a hosted website** and does not need a browser, account, cloud database or separate local web server.

The tested package is distributed as `MAX_Mac_Desktop_App.zip` (personal profile seed) and `MAX_Mac_Desktop_Source.zip` (generic profile template) with the current project delivery. Extract the archive; its root folder is `MAX_Mac_Desktop/`.

## Platform

- Intel x86_64 Mac.
- macOS Monterey 12.7.6 target.
- Python 3.10+ with Tkinter; Python 3.12 preferred.
- 16 GB RAM target.
- No Homebrew, Node.js, Docker, Rust, GPU or Apple Silicon requirement.

## Install

```bash
cd ~/Applications/MAX_Mac_Desktop
chmod +x install_mac.command start_max.command create_app_bundle.command diagnose.command
./install_mac.command
```

Then run `./start_max.command`, or create a clickable `~/Applications/MAX.app` using `./create_app_bundle.command`. Keep the source folder at the same location after creating the app bundle because its launcher points to that folder.

The installer checks Python, Tkinter and SQLite, creates a local `.venv`, and writes MAX's private data folders under `~/.max`. It does not install system packages or change shell configuration.

## Modes and features

- **General:** everyday assistance and planning.
- **Study:** local PDF/DOCX/PPTX/XLSX/TXT/Markdown/CSV/JSON ingestion, page/slide-aware retrieval, source excerpts, quiz creation and SM-2 flashcard review. PDF parsing is optional.
- **Business:** startup planning, contacts, sales opportunities, expense records and transparent arithmetic.
- **Research:** sourced web search using Tavily when configured; otherwise MAX only opens a manual browser search.
- **Productivity:** tasks, notes and reminders.
- **Creator:** original video, social and presentation drafting.
- **Developer:** read-only project review and patch previews. Applying a patch requires confirmation and backs up existing files.

All modes share the same conversation store, memory and provider configuration.

## AI providers

OpenRouter, Groq, local Ollama and custom OpenAI-compatible endpoints are supported. Configure a provider from **Settings**; do not put keys in source code or ordinary memory. Streaming and configured pre-response fallback are supported. Fallback is never attempted after partial output and does not silently switch to a paid provider.

## Optional features

- PDF extraction: `./install_optional_docs.command` installs pinned `pypdf`.
- Push-to-talk: `./install_optional_voice.command` installs optional SpeechRecognition/PyAudio. Captured speech is sent to Google's recognition service only after the in-app consent prompt.
- Audio-file transcription: a selected file is sent to Groq after an explicit confirmation.
- Local speech output: macOS `say`, offline.

Scanned-document OCR, YouTube transcript ingestion, always-on wake-word, full-duplex voice, MCP connectors, OAuth calendar/email sync, background reminders when MAX is closed, full ERP/inventory/accounting and arbitrary shell execution are not included.

## Local data

- `~/.max/data/max.sqlite3`: chat history, memories, notes, document chunks, flashcards, tasks, reminders, CRM and research records.
- `~/.max/documents/`: imported document copies.
- `~/.max/backups/`: manual database/document backups.
- `~/.max/.env`: provider credentials, mode 0600.

The personalised archive includes `USER_PROFILE.md`; MAX imports it into local memory once. The generic source archive excludes that file and provides `USER_PROFILE.template.md`. Personal context is never required for the app to launch.

## Test and diagnose

```bash
./diagnose.command
.venv/bin/python -m unittest discover -s tests -v
.venv/bin/python -m compileall -q app.py max_core tests scripts
```

18 tests pass in the current build environment. The UI has also passed a Linux Xvfb startup/navigation/shutdown smoke test. The real Monterey/Intel Mac, its microphone, macOS speech, Gatekeeper and provider credentials have not yet been verified on-device.

Repository research: see [REPOSITORY_AUDIT_2026-12-30.md](REPOSITORY_AUDIT_2026-12-30.md) for verified upstream URLs, licences, maintenance checks and integration decisions.
