# Known Issues

1. **No Automated Tests**: No `pytest` or frontend test suite exists yet (planned for Phase 9).
2. **Empty Local SQLite DB**: `smart_retail.db` currently has `0` rows across all tables; local testing will require safe local seeding (e.g., `backend/seed_demo_data_safe.py` or dedicated test fixtures) without touching production.
3. **Empty `backend/venv`**: Virtual environment at `backend/venv` contains only `pip 26.1.2`; running `python` uses global Python 3.14 packages.
4. **Missing `RAZORPAY_WEBHOOK_SECRET` in Local `.env`**: `POST /webhook/razorpay` will return HTTP 500 if called locally without configuring a local test webhook secret.
5. **Ad-hoc Root Test JSON Files**: 11 JSON files (`rfid-test.json`, `weight-test.json`, `mqtt-message.json`, etc.) currently sit in the root of `retroiq-edge-ai-`.
6. **Active Bugs**: See `development/bug-tracker.md` (`BUG-001` through `BUG-010`).
