# MAX — My Always-on eXecutive

**MAX is a native Mac desktop assistant, not a website.** The supported deliverable is a single Tkinter desktop application with one shared AI brain, local SQLite memory and seven specialist modes.

The complete application is provided with this integration as two downloadable archives:
- **MAX_Mac_Desktop_App.zip** — personalised first-run package containing the local user-context profile. Keep this archive private.
- **MAX_Mac_Desktop_Source.zip** — generic source package with a profile template and no private user profile.

Both archives contain the same tested desktop source. They are distributed with the current ChatGPT delivery; the repository branch contains the accompanying installation and build documentation.

## Install on macOS Monterey

1. Download and extract **MAX_Mac_Desktop_App.zip** on the Intel Mac.
2. Move the extracted `MAX_Mac_Desktop` folder to a stable location, for example `~/Applications/MAX_Mac_Desktop`.
3. Open Terminal, change to that folder and run:
   ```bash
   chmod +x install_mac.command start_max.command create_app_bundle.command diagnose.command
   ./install_mac.command
   ```
4. Start the app with `./start_max.command`, or run `./create_app_bundle.command` to create `~/Applications/MAX.app`.

The installer prefers Python 3.12, checks Tkinter and SQLite, creates a project-local virtual environment and does not install global packages or modify shell startup files. Homebrew, Node.js, Docker, Rust and Apple Silicon are not required.

If macOS blocks the unsigned local app, Control-click the app or command file, choose **Open**, and verify that you trust the source. The app is not code-signed or notarised.

## One assistant, seven modes

General, Study, Business, Research, Productivity, Creator and Developer modes use one conversation store, one memory system, the same provider layer and one desktop interface.

Highlights include OpenRouter/Groq/Ollama/custom model adapters, streamed chat, local memory, page-aware document retrieval, study quizzes and SM-2 flashcards, lightweight CRM records, sourced research when Tavily is configured, notes/tasks/reminders, creator drafting, read-only project review and approved patch previews with backups.

## Data and privacy

MAX stores local data in `~/.max/`. API credentials are kept in `~/.max/.env` with restrictive permissions. User context is seeded into local memory once and can be edited or removed from the Memory page. Cloud inference, remote research and selected audio transcription send the relevant content to the configured provider; those paths are disclosed in the app documentation.

MAX has no arbitrary shell executor. File access is limited to an explicitly selected workspace. Consequential actions require confirmation.

## Validation

The current source passes **18/18 unit tests**, compile checks and shell syntax checks. A Tkinter/Xvfb smoke test constructs and closes the native window, renders all ten navigation views, and verifies that the local user profile is imported once. This was tested on Linux x86_64, not on the physical Monterey Mac.

The Mac still needs device-side checks for actual Tk rendering, `say`, microphone permissions, optional PyAudio, native `.app` launch, Gatekeeper and real provider credentials.

See [desktop/README.md](desktop/README.md), [desktop/BUILD_STATUS.md](desktop/BUILD_STATUS.md) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).