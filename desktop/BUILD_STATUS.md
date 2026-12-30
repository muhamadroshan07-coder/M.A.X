# M.A.X. Desktop Build Status

**Build type:** Native local macOS desktop app  
**Product:** M.A.X. — My Always-on eXecutive  
**Target:** Intel x86_64, macOS Monterey 12.7.6+, Python 3.10+ (Python 3.12 preferred)

## Implemented in source

- Native Tkinter reactor UI and workspace panels.
- OpenRouter, Groq, Ollama and custom OpenAI-compatible provider support.
- Server-sent-event streamed responses and bounded pre-stream fallback.
- Temperature and token settings.
- SQLite conversation history, user-editable/searchable memories, and one-time private-profile import.
- Notes, tasks, reminders, routines and daily summaries.
- Three-stage bounded agent workflow and a fixed set of confirmation-gated tools.
- Skills, read/write access to one authorised workspace, and backup-before-write.
- Optional remote HTTPS Streamable HTTP MCP client with public-IP validation and per-call approvals.
- Optional push-to-talk speech recognition; local macOS speech output.
- Research with source links when Tavily is configured, browser search hand-off otherwise.
- CSV profiling, read-only defensive source/config review, NASA APOD/NEO viewer.
- Private settings file, diagnostics, native app installer and launch script.

## Validation completed in the build environment

- 18 Python unit tests passed.
- Python compile checks passed.
- Bash syntax checks passed for installer, setup and launch scripts.
- macOS Info.plist template parsed.
- Tkinter GUI smoke test opened 16 feature panels and shut down cleanly under Xvfb.
- Simulated macOS installer smoke test created the .app layout, support directory, virtual environment and copied first-run profile.
- ZIP integrity/content checks passed. The public source archive excludes the private profile and secrets.

## Not yet validated on the target Mac

- Actual macOS Monterey 12.7.6 Intel launch and performance.
- Real OpenRouter/Groq credentials and provider streaming.
- Installed/running Ollama endpoint and model.
- Microphone permissions, PyAudio compatibility and actual speech recognition.
- Native macOS `say` playback and opening allowlisted applications.
- Gatekeeper behaviour and native app bundle launch on the user's machine.
- External Tavily, NASA and MCP service calls.

## Not included / unavailable

- Full-duplex live voice and always-on system wake word.
- Arbitrary shell command execution or unattended desktop automation.
- Local stdio MCP and OAuth-based Google/Apple integrations.
- Cloud memory sync, closed-app notifications, native auto-update.
- Signed/notarised public distribution.

A feature marked implemented in source is not a claim that the remote provider, optional dependency or physical Mac interaction was end-to-end tested.
