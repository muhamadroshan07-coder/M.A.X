# Third-party repository and licence review for MAX

The native application was independently implemented in Python/Tkinter and SQLite. The ten requested repositories were inspected for features, architecture, current status and licences. Large frameworks were not bulk-imported.

| Repository | Licence / status observed | Treatment in MAX |
|---|---|---|
| sachincse/ai-study-companion | MIT licence file present. Python study/RAG implementation. | Adapted page-aware retrieval, cited tutoring, quiz validation and SM-2 workflow ideas; no source files copied. |
| YashRai0/ai-study-assistant | No repository licence file was located during review. Node/Express, MongoDB and Redis/BullMQ stack. | Feature and architecture review only; no code copied. |
| d-senyaka/Mentor-Maximus | MIT. LangChain/Transformers/FAISS-oriented local PDF tutor. | Adapted slide/page mapping and flashcard workflow ideas; no source copied. |
| melgarafael/DeskcommCRM | MIT. Large Next.js/Supabase/WhatsApp CRM. | Adapted lightweight contact/opportunity pipeline concepts; no code or server stack copied. |
| twentyhq/twenty | AGPLv3 for most platform code, with specific MIT packages and an application-interface exception. | No platform code copied; local contacts/deals use an independent schema. |
| frappe/erpnext | GPL-3.0. Full ERP suite. | No code copied; lightweight expense/planning features only. |
| shinpr/ai-business-planner | MIT. Agent/workflow instruction repository. | Adapted evidence → assumptions → MVP → validation planning logic; no task files copied verbatim. |
| langgenius/dify | Apache-2.0. Large RAG/workflow platform. | Used modular orchestration and provider architecture concepts; no deployment or source code copied. |
| khoj-ai/khoj | AGPL-3.0. Its contribution guide states the project is in maintenance mode. | No code copied; implemented local SQLite memory and search independently. |
| n8n-io/n8n | Sustainable Use License with enterprise-only file exclusions. | No n8n code embedded; local reminders/workflows are independent. |

This is an engineering-level review, not legal advice. Re-check each repository's current licence and per-file notices before any future code reuse or redistribution.