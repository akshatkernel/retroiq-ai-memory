# Claude Handover Guide

When resuming **RetroIQ Edge AI — Smart Trolley** in Claude:

1. Start by reading `AGENTS.md`, `PROJECT_CONTEXT.md`, and `ai-handover/NEXT-SESSION.md`.
2. Review `architecture/system-architecture.md`, `architecture/database-schema.md`, `architecture/mqtt-protocol.md`, and `architecture/api-documentation.md` before proposing changes.
3. Preserve existing working REST APIs (`/products`, `/trolleys`, `/cart-items`, `/verify-*`, `/checkout`, `/payment/*`, `/alerts`, `/stock-orders`, `/transactions`, `/ai/*`) and React 19 UI flows.
4. Work phase-by-phase (currently ready for **Phase 3 — Architecture and MQTT Contract Documentation**).
5. Update `development/CHANGELOG.md`, `completed-tasks.md`, `pending-tasks.md`, `bug-tracker.md`, `decisions.md`, `testing/test-reports.md`, and `ai-handover/NEXT-SESSION.md` after every meaningful task.
