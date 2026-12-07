# ChatGPT Handover Guide

When resuming **RetroIQ Edge AI — Smart Trolley** in ChatGPT:

1. Read `AGENTS.md`, `PROJECT_CONTEXT.md`, and `ai-handover/NEXT-SESSION.md` first.
2. Check `development/pending-tasks.md` and `development/bug-tracker.md` for active phase work and open bugs.
3. Follow the strict safety boundaries: local-only (`C:\Users\Lenovo\retroiq-edge-ai-`), never modify Vercel/Hostinger/Supabase production, never read or expose `.env` secrets, and never push to GitHub without user confirmation.
4. Keep application code in `retroiq-edge-ai-` and update documentation in `retroiq-ai-memory` after every meaningful task.
5. Verify every file path, endpoint, and test result directly from code/command output; write `Not yet verified — requires inspection.` for anything unverified.
