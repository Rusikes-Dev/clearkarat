# ClearKarat architecture

## Principles
1. **One record, two signatures.** Every ledger entry is recorded by one party and confirmed by the other.
   Balances count confirmed entries only. Nobody can confirm or approve for the other side (enforced in
   `services/ledger.py` and `services/settlements.py`, tested).
2. **Calculations live in one place.** `backend/app/domain/calc.py` (Decimal, ROUND_HALF_UP, 0.001 g / ₹0.01).
   The web UI renders strings from the server and asks `/api/calc/measure` for live form previews.
   The in-browser demo server (`web/src/server/calc.ts`) is a port verified by `shared/calc_vectors.json`
   and by `tools/parity.py`, which compares every figure both engines display for the same scenario.
3. **Wastage is an agreed term.** Stored per order (`wastage_agreements`), applied at each return
   (finished-net basis) or at the final return (issued-net basis). Reconciliation shows measured values
   (scale) separately from calculated values (pure, allowance, labour) and calls the remainder
   "still with karigar" until the final return, then "unexplained difference". No blame language.
4. **AI never decides.** The entry extractor returns a draft that fills a form; it never writes to the ledger.
   Explanations are produced from already-computed figures.

## Data model (PostgreSQL)
See `docs/schema.sql` for the full DDL. Key tables:

- `organisations`, `users`, `user_roles`, `karigars`, `jeweller_karigars`
- `job_orders`, `wastage_agreements`, `labour_terms`
- `gold_transactions` — the ledger (ISSUE / RETURN / ADJUSTMENT; `pure_delta` signed from the karigar's view;
  `status` pending → confirmed | disputed → void; `corrects_txn_id`, `supersedes_txn_id`; `seq`, `prev_hash`, `hash`)
- `gold_issuances`, `gold_returns` — measured and calculated weights per entry (immutable)
- `approvals` — every submit / approve / dispute with user and timestamp (append-only)
- `corrections`, `disputes` (threaded), `settlements` (revisioned), `settlement_lines` (immutable),
  `settlement_adjustments`, `payments`
- `gst_challans`, `compliance_rules`, `notifications`, `idempotency_keys`, `audit_logs`, `ledger_chains`, `org_counters`

## Integrity rules (`backend/sql/integrity.sql`)
- DELETE is refused on ledger, approvals, issuances, returns, corrections, statement lines, payments, challans, audit log.
- UPDATE is refused on all of those except `gold_transactions`, where only the lifecycle columns of a
  *non-confirmed* entry may change; recorded values never change, and confirmation must carry `seq` + `hash`.
- RLS on transactions, orders, settlements, payments, challans and notifications. The API connects as `ck_app`
  (NOSUPERUSER, NOBYPASSRLS) and sets `app.user_id` per transaction.
- Human-readable codes come from a SECURITY DEFINER counter so RLS-limited callers still get gap-free numbers.

## Hash chain — what it does and does not do
On confirmation an entry gets the next sequence number for its jeweller and
`hash = SHA-256(prev_hash || canonical_json(entry + approvals))`. `/api/ledger/verify` recomputes the chain and
reports the first broken entry. This makes silent edits, deletions and re-ordering **detectable**. It does not stop
someone with database-owner rights from rewriting the whole chain consistently. Recommended next step: periodically
anchor the chain head outside the database (signed monthly statement sent to both parties, WORM storage, or a
checkpoint stored in the karigar's app).

## Offline (karigar app)
- Reads: every successful GET is cached per user; offline screens show cached data with a "saved at" time.
  The home screen prefetches each entry awaiting confirmation and each active order.
- Writes: confirm, report difference, start work, give back and profile sharing go through an outbox with a
  client-generated idempotency key. The UI shows "waiting to send" and never "confirmed" until the server accepts.
  On reconnect the outbox replays in order; server refusals (e.g. the jeweller already re-recorded) stay visible.
- Server side: `idempotency_keys` makes replays harmless; duplicate issues are caught by `gold_transactions.idempotency_key`.

## Mobile
The karigar experience is a separate, phone-first app (`web/src/karigar`) with its own navigation, large type,
Devanagari typesetting (Mukta), Hindi/Marathi/English strings, read-aloud via the phone's text-to-speech voices,
speech-to-text for describing differences where the browser supports it, and an installable PWA shell
(`web/public/manifest.webmanifest`, `sw.js`). It talks to the same API.

A React Native (Expo) wrapper is the natural next step for Play Store distribution and FCM push: reuse
`src/api.ts` (fetch + outbox) and `src/karigar/i18n.ts` unchanged, swap `localStorage` for MMKV/SQLite, and
replace Web Speech with `expo-speech`. That native shell is **not** built yet.

## Compliance settings
`compliance_rules` holds the job-work return limit (inputs 365 days, capital goods 1095 days, alert 60 days before),
challan rule references and HSN, ITC-04 periodicity, and a valuation rate (a demo value until set). Each row stores its
legal source text and review date. Sources consulted on 7 Dec 2026: Section 143 CGST Act 2017 (one year for inputs,
three for capital goods, deemed supply otherwise) and Rule 45/55 CGST Rules (challan, ITC-04). Confirm with a CA.

## Integration points
| Concern | File | Notes |
|---|---|---|
| Auth (Supabase) | `app/api.py::resolve_user_id` | Verifies HS256 JWT with `SUPABASE_JWT_SECRET`, maps `sub` → `users.auth_subject` |
| LLM entry extraction | `app/ai/parser.py` | Implement `llm_extract`; output must pass `validate_draft` |
| OCR | `app/api.py::upload` | Returns `ocr.status = not_configured` today |
| Push (FCM) | `app/workers/reminders.py::deliver_push` | Notification rows already created |
| Multi-process realtime | `app/realtime.py` | Swap the in-process hub for Postgres LISTEN/NOTIFY or Supabase Realtime |
| Object storage | `CK_UPLOAD_DIR` | Swap for S3 / Supabase Storage |
