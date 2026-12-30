# Open-source repository audit — 30 December 2026

## Method and scope

The supplied GitHub URLs were checked against GitHub repository metadata, default-branch READMEs, licence files where present, and the latest commit date returned for each default branch. Commit dates are point-in-time maintenance signals, not guarantees. Compatibility was assessed against the MAX target: Intel x86_64, macOS Monterey 12.7.6, Python 3.12 preferred, 16 GB RAM, and no mandatory Docker, Rust, Node.js or GPU.

No complete upstream application was copied into the native MAX desktop app. The app uses a lightweight Python/Tkinter shell, standard-library services, SQLite and configurable OpenAI-compatible providers.

## Repository verification

| Project | Verified source / default branch | Licence observed | Latest commit observed | MAX decision |
|---|---|---|---|---|
| Leon AI | [leon-ai/leon](https://github.com/leon-ai/leon), develop | MIT (LICENSE.md) | 2026-12-29 | Study modular skills and voice patterns; do not embed the complete multi-service app. |
| OpenJarvis | Supplied stanford-oval/starter-openjarvis returned 404. Official project found at [open-jarvis/OpenJarvis](https://github.com/open-jarvis/OpenJarvis), main | Apache-2.0 | 2026-12-30 | Existing parent repo already retains an OpenJarvis source tree. Keep it optional/separate; upstream requires Python >=3.11 and has a broad dependency matrix. |
| Open WebUI | [open-webui/open-webui](https://github.com/open-webui/open-webui), main | Custom Open WebUI License | 2026-12-19 | Existing parent-repository source and notices retained. Do not transplant its Svelte/FastAPI stack; observe branding restrictions. |
| Dify | [langgenius/dify](https://github.com/langgenius/dify), main | Apache-2.0 | 2026-12-30 | Workflow/RAG concepts only; full self-hosted platform is too heavy for the native app. |
| Khoj | [khoj-ai/khoj](https://github.com/khoj-ai/khoj), master | AGPL-3.0 | 2026-12-20 | Study second-brain/retrieval workflows; no AGPL code copied. |
| AI Study Companion | [sachincse/ai-study-companion](https://github.com/sachincse/ai-study-companion), main | MIT | 2026-10-23 | Study grounded retrieval, citations, quiz validation and spaced repetition; no source files copied. |
| AI Study Assistant | [YashRai0/ai-study-assistant](https://github.com/YashRai0/ai-study-assistant), main | No repository licence file found | 2026-10-22 | Feature reference only; no code reuse. |
| Mentor Maximus | Supplied Mentor-Maximus/Mentor-Maximus returned 404. Matching project found at [d-senyaka/mentor-maximus](https://github.com/d-senyaka/mentor-maximus), master | MIT | 2026-04-27 | Study slide/page mapping and flashcards; GPU-oriented LangChain/Transformers/FAISS stack not adopted. |
| DeskcommCRM | [melgarafael/DeskcommCRM](https://github.com/melgarafael/DeskcommCRM), main | MIT | 2026-12-30 | CRM concepts only; full Next.js/Supabase/WhatsApp product is outside MAX's local scope. |
| Twenty CRM | [twentyhq/twenty](https://github.com/twentyhq/twenty), main | Mostly AGPL-3.0, with marked commercial files and separately MIT-licensed packages | 2026-12-30 | Data-model and UX ideas only; no platform source copied. |
| ERPNext | [frappe/erpnext](https://github.com/frappe/erpnext), develop | GPL-3.0 (license.txt) | 2026-12-30 | No ERP code copied; MAX's small expense/CRM features are not an accounting ERP. |
| AI Business Planner | [shinpr/ai-business-planner](https://github.com/shinpr/ai-business-planner), main | MIT | 2026-08-29 | Use assumptions/evidence/MVP/validation workflow ideas; no prompt files copied verbatim. |
| n8n | [n8n-io/n8n](https://github.com/n8n-io/n8n), master | Sustainable Use License; enterprise files have separate restrictions | 2026-12-30 | No n8n code embedded; keep automation bounded and local. |
| OpenCode | [anomalyco/opencode](https://github.com/anomalyco/opencode), dev | MIT | 2026-12-30 | Study permission prompts and coding-agent workflows; no unrestricted terminal executor. |

Dify and Twenty appeared twice in the supplied list and were audited once each.

## Compatibility findings

- The native baseline is Python 3.10+ (3.12 preferred), Tkinter, SQLite and the standard library. It starts without an AI key, GPU, Docker, Node.js, Rust or Homebrew.
- OpenRouter, Groq, Ollama and custom OpenAI-compatible endpoints use one provider adapter. Credentials remain in `~/.max/.env`.
- TXT, Markdown, CSV, JSON, DOCX, PPTX and XLSX extraction use standard-library parsing. XLSX is read from OOXML with `zipfile` and `ElementTree`, capped by XML size and cell count. PDF text extraction is optional via `pypdf`; scanned-PDF OCR is not included.
- macOS `say` is optional local speech output. Push-to-talk requires optional SpeechRecognition/PyAudio and sends audio to Google's recognition service after in-app consent.
- Sourced web research requires a Tavily key. Without it, MAX opens manual search and does not claim to have retrieved sources.
- Dify, Open WebUI, Twenty, ERPNext, n8n, DeskcommCRM and Mentor Maximus are not embedded in the native runtime. Their service stacks and/or licence terms are inappropriate for bulk integration into this lightweight app.
- OpenJarvis remains a separate optional upstream tree in the parent repository. MAX can connect to a configured local OpenAI-compatible gateway without requiring the complete OpenJarvis stack.

## Security, licensing and remaining work

The selected workspace is read-only during review. Proposed patches are previewed, require explicit approval and are backed up before application. MAX has no arbitrary shell executor, unrestricted file crawler, automatic browser action, camera access or background wake-word listener. Imported documents, web pages and model output are untrusted data.

The desktop app source is independently written; no source files from the audited repositories above were copied into it. The parent repository's OpenJarvis, Open WebUI and Mark LVIII source trees retain their own licences and notices. This is an engineering review, not legal advice.

Remaining validation: test Python/Tk, macOS speech, microphone permission, Gatekeeper, native .app launch and real provider credentials on the physical Monterey Mac. Consider YouTube transcripts, MCP, calendar/email connectors and richer automation only after their dependency, privacy and permission boundaries are reviewed.
