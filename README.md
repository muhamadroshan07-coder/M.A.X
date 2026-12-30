# M.A.X. — My Always-on eXecutive

**Primary deliverable: a native macOS desktop application.** The `desktop/` directory contains the lightweight Tkinter app, local AI runtime, SQLite memory, voice controls, productivity workspace, bounded agents, research tools, diagnostics and Mac installer. M.A.X. is not dependent on a hosted website.

## Install on macOS Monterey

1. Download and extract the repository.
2. Open `desktop/` in Finder.
3. Double-click `install_max_app.command`.
4. Launch **M.A.X.** from `~/Applications`, Launchpad or Spotlight.
5. Open Settings and configure a provider. Ollama can be selected for local inference; OpenRouter, Groq and custom OpenAI-compatible endpoints use their configured credentials.

No Homebrew or global Python package installation is assumed. The installer creates a local virtual environment and a standard `.app` bundle. See [`desktop/README.md`](desktop/README.md) for details, privacy boundaries, voice setup, testing and limitations.

## Repository contents

- `desktop/` — native Mac app, modules, docs, tests and installer.
- `github-pages-site/`, `supabase/`, `agent-runtime/`, and `browser-companion/` — retained earlier browser/hosted and local-agent source. These are not required to launch the native desktop app.
- `engine/` and `interface/` — retained upstream/reference source trees; not bundled into the Mac desktop runtime.

## Design principle

One product identity and one desktop application. Compatible features were implemented in M.A.X.'s own modules. Large duplicate frameworks, the old desktop interface, biometric face gate, heavyweight ML/DL packages and unrelated modules were not imported.

## Validation status

The desktop source has automated unit tests, syntax/compile checks, a Tkinter multi-panel smoke test and a simulated installer smoke test. It has **not yet been validated on a physical Intel Mac running macOS Monterey**, and real provider credentials, microphone hardware and system speech need on-device testing. No API secrets are included. The personalised `desktop/data/MAX_PROFILE.md` is private and excluded from Git.
