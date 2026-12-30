# M.A.X. — Mac Desktop App

M.A.X. is a native macOS desktop application with a local-first design. Its interface uses Tkinter and a lightweight animated reactor; local conversations, memories and productivity data use SQLite. The app can use local Ollama inference or compatible remote model APIs.

## Target platform

Designed for Intel x86_64 Macs running macOS Monterey 12.7.6 or later, with Python 3.10+ and Tkinter. Python 3.12 is preferred on the target machine. No Homebrew installation, Apple Silicon or global Python packages are required.

## Install

1. Download and extract [the desktop source package](M.A.X_Mac_Desktop_Source.zip), or use the `desktop/` directory in this repository.
2. In Finder, open the extracted folder.
3. Double-click `install_max_app.command`.
4. Launch **M.A.X.** from Applications, Launchpad or Spotlight.

The installer creates `~/Applications/MAX.app`, places the app runtime under `~/Library/Application Support/MAX/Desktop`, creates a project-local virtual environment and keeps personal data under `~/.max`. It does not install global packages or alter shell startup files. On first use macOS may show a Gatekeeper warning because this locally generated app is not signed/notarised.

## First run and profile

The personalised download contains `data/MAX_PROFILE.md`, a local-only context profile based on information the user previously supplied. On first launch it is copied to `~/.max/MAX_PROFILE.md` and indexed in local SQLite. The app installer will not overwrite the private profile on future upgrades. Edit or remove memories using the Memory panel. The public source archive contains only `MAX_PROFILE.template.md`, never the actual profile.

Keep the personalised archive private. It contains personal context even though it contains no API credentials.

## AI provider setup

Open **Settings** and select OpenRouter, Groq, Ollama or Custom. Add API keys only in the Settings screen; they are stored in `~/.max/.env` with restrictive permissions. OpenRouter defaults to `openrouter/free`; provider availability and free capacity can change. Ollama must already be installed and running, and its model must already be pulled. For a custom remote endpoint use HTTPS; plain HTTP is restricted to loopback.

Streaming, temperature, output-token limits and pre-stream transient fallback are supported. Fallback does not replay a partial answer. Remote model inference sends the active conversation plus only profile/memory snippets relevant to the current request after a first-use privacy notice.

## Main capabilities

- Local SQLite chat history, searchable memory, profile context, notes, tasks, reminders and routines.
- OpenAI-compatible streaming providers, explicit provider selection and fallback.
- Bounded planner → specialist → reviewer workflow.
- Allowlisted built-in tools with per-action confirmation.
- Markdown skills and optional remote HTTPS Streamable HTTP MCP connectors (each connector/tool call asks for confirmation).
- Push-to-talk speech recognition is optional; the current adapter sends captured audio to Google's speech service after a disclosure. macOS `say` speech output is local/offline.
- Sourced research through Tavily when configured; without it, M.A.X. hands off to a browser search and does not claim to have retrieved results.
- Workspace file access is confined to `~/MAX_WORKSPACE`; writes are previewed/approved and existing files are backed up.
- Local CSV profiling, a read-only defensive source review, and on-demand NASA APOD/near-Earth object feeds.
- Diagnostics, installer and unit tests.

## Privacy and safety

Personal data, profile, memory and notes remain local unless the user explicitly sends relevant context to a cloud provider or external connector. API keys are not saved in conversation memory or logs. There is no general shell-execution tool. Destructive or external actions require confirmation. Imported documents and web content are treated as untrusted reference data.

## Validation and known limits

The source includes automated tests and has passed local compile, UI-panel and simulated installer smoke checks in a Linux test environment. It has not yet been run on the physical Monterey/Intel Mac. Real credentials, Ollama, microphone hardware, macOS `say`, application launching and Monterey-specific rendering need on-device testing.

Full-duplex voice, a system-wide wake word, OAuth-based Google/Apple account connectors, cloud sync, closed-app notifications, local stdio MCP, arbitrary shell execution, auto-updates and a signed/notarised distribution are not included.
