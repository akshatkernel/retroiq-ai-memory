# AGENTS.md — Universal AI Agent Instructions

This document defines mandatory rules for every AI agent (Antigravity, ChatGPT, Claude, Gemini, etc.) working on **RetroIQ Edge AI — Smart Trolley**.

## 1. Repository Separation

- **Application source repository**: `C:\Users\Lenovo\retroiq-edge-ai-` (`https://github.com/akshatkernel/retroiq-edge-ai-`)
- **AI memory repository**: `C:\Users\Lenovo\retroiq-ai-memory` (this repository)
- Never duplicate full application source code inside `retroiq-ai-memory`.
- Never store secrets, passwords, API keys, tokens, or `.env` values in either repository.

## 2. Critical Safety Rules

1. Work **ONLY** on the local development copy (`C:\Users\Lenovo\retroiq-edge-ai-`).
2. **NEVER** modify the live Vercel frontend (`https://retroiq-flame.vercel.app`) or Hostinger VPS production backend.
3. **NEVER** connect to or modify the production database (Supabase / production DB).
4. **NEVER** deploy anything or push to GitHub without explicit user approval.
5. **NEVER** delete existing project files or rewrite the project from scratch without approval.
6. Preserve existing working frontend, backend, business logic, and Razorpay/AI features wherever possible.
7. Inspect existing code and dependencies before editing any file.
8. Keep clean Git commits before significant modifications; ask before destructive commands, database resets, or major architecture changes.
9. Never claim a test passed unless you actually ran it after your final edit and observed all cases pass.
10. Never invent project facts. Write `Not yet verified — requires inspection.` when something has not been inspected.

## 3. Mandatory Session Startup Checklist

Before making any code change:
1. Read `ai-handover/NEXT-SESSION.md`.
2. Read `PROJECT_CONTEXT.md` and `development/bug-tracker.md`.
3. Check `development/pending-tasks.md` to confirm the current development phase.
4. Inspect the exact target files in `C:\Users\Lenovo\retroiq-edge-ai-`.

## 4. Mandatory Session Shutdown / Task Completion Checklist

After completing any meaningful development task:
1. Update `development/CHANGELOG.md`.
2. Update `development/completed-tasks.md`.
3. Update `development/pending-tasks.md`.
4. Update `development/bug-tracker.md` (if bugs were discovered or fixed).
5. Update `architecture/*` if architecture, schema, MQTT, or API contracts changed.
6. Update `testing/test-reports.md` with actual observed test results.
7. Update `development/decisions.md` for important technical decisions.
8. Update `ai-handover/NEXT-SESSION.md` with status, files modified, features, tests, bugs, pending tasks, next exact action, and Git commit hashes.

## 5. Development Phases (Execute In Order)

- Phase 1: Local project audit (Completed)
- Phase 2: AI memory repository setup (Completed)
- Phase 3: Architecture and MQTT contract documentation (Completed)
- Phase 4: Backend improvements (Next)
- Phase 5: MQTT integration
- Phase 6: Hardware simulator
- Phase 7: WebSocket integration
- Phase 8: Frontend live cart integration
- Phase 9: Automated testing and bug fixing
- Phase 10: Final documentation and handover
