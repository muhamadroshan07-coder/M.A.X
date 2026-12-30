# MAX Native Desktop Build Status

**Product:** MAX — My Always-on eXecutive  
**Application type:** one native Tkinter Mac desktop app  
**Target:** Intel x86_64 · macOS Monterey 12.7.6 · 16 GB RAM · Python 3.12 preferred

## Implemented

- Native Tkinter interface with an animated reactor and seven modes.
- One shared AI orchestration layer and conversation history.
- OpenRouter, Groq, Ollama and custom OpenAI-compatible providers.
- Streaming responses, model settings and configured pre-response fallback.
- SQLite memory, editable memories, notes, conversations and backups.
- Page/slide-aware document ingestion, local retrieval and source excerpts.
- Quiz creation, quiz-attempt history, flashcards and SM-2 spaced repetition.
- Lightweight CRM contacts/deals, startup-plan prompts and expense records.
- Sourced research integration when Tavily is configured.
- Tasks, reminders and local productivity workflows.
- Creator drafting and Developer read-only code review.
- Patch preview, approval and backup-before-write.
- Optional push-to-talk, Groq audio transcription and local macOS speech output.
- Installer, launcher, optional dependency scripts and diagnostics.

## Validation completed in the build environment

- **19/19 Python unit tests passed.**
- Python `compileall` passed.
- Bash syntax checks passed for installer, launcher, app-bundle, optional setup and diagnostic scripts.
- Tkinter/Xvfb smoke test constructed the window, entered/exited the event loop and rendered all ten navigation views.
- The smoke test confirmed one-time import of the local profile into SQLite.
- Diagnostic script completed; core Python/Tk/SQLite checks passed.

A startup defect discovered in the GUI smoke test was fixed: Tk variables are now created after the root window.

## Optional / partial

- PDF extraction requires the optional `pypdf` package.
- Microphone input requires optional SpeechRecognition and PyAudio packages plus macOS microphone permission; speech audio is sent to Google's transcription service after consent.
- Audio transcription requires a Groq API key and sends the selected file to Groq.
- Web research requires a Tavily key for sourced in-app results.
- Ollama requires an already installed/running local service and model.
- Provider connections require real credentials/network access.
- Reminders are checked while MAX is running; no closed-app notification service is included.
- Business tooling is a lightweight personal CRM/planning ledger, not a tax/accounting-certified ERP.

## Not tested on the physical Mac

The build environment is Linux x86_64. It does not verify Monterey-specific rendering, the Mac's exact Tk build, macOS `say`, microphone access, PyAudio compilation, native `.app` launch, Gatekeeper, Intel performance or live provider credentials. The generated app bundle is unsigned and not notarised.

- Added dependency-free XLSX cell extraction (OOXML) with XML-size and 50,000-cell limits; verified by a new unit test.
