# ClearKarat

**Every gram accounted for. Every agreement clear.**

A shared, mutually verified gold ledger for Indian jewellers and the karigars who make their jewellery.
An entry counts only after the *other* party confirms it. Confirmed entries cannot be edited or deleted;
mistakes are fixed by linked corrections that both sides approve.

```
backend/   FastAPI + PostgreSQL. All gold and money arithmetic (Decimal), workflows, RLS, hash chain, tests
web/       React + TypeScript + Tailwind. Jeweller workspace, karigar mobile app (installable PWA), landing page
shared/    scenario.json (demo world as a script of commands) and calc_vectors.json (arithmetic test vectors)
tools/     make_scenario.py (generates the demo), parity.py (backend vs demo-server comparison)
docs/      ARCHITECTURE.md, schema.sql (pg_dump of the live schema)
```

## Design

The interface is drawn from the jeweller's counter rather than a generic app template:

- **Colour.** Bottle-green *velvet* (the trays jewellery sits on) for the dark surfaces, 22K gold that leans yellow, jade for
  "confirmed by both", sindoor red for "difference reported", on a chalk-grey counter. Tokens live in `web/tailwind.config.js`;
  token names are unchanged, so every screen inherits the palette.
- **Type.** One family, Anek by Ek Type (Mumbai), for Latin and Devanagari. Its width axis does the expressive work:
  condensed for headlines (`font-serif`), wide and light for weights on the scale (`serif-num`). Kalam (Indian Type Foundry)
  appears only where something is handwritten, in the notebook scenes and margin notes.
- **The dual seal** stays the core mark: left half shop, right half karigar; it turns jade when both have signed.
- **Interaction.** The landing page lets a visitor play both sides of one entry (weigh, send, confirm or dispute, re-weigh),
  merge two notebooks into one ledger, move wastage terms, and switch the karigar phone's language. Example figures there use
  `src/server/calc.ts`, so they round exactly like the ledger. In the workspace: `⌘K` / `Ctrl+K` or `/` jumps to any screen,
  karigar or order; charts answer hover; the sign-in screen is split into the shop and the workbench.

## Run it

```bash
# 1. Database (PostgreSQL 14+)
createuser -s ck -P            # password: ck   (or set CK_OWNER_DATABASE_URL)
createdb -O ck clearkarat

# 2. Backend
cd backend
pip install -r requirements.txt
python -m app.seed             # creates schema + integrity rules + RLS role ck_app, replays the demo scenario
uvicorn app.api:app --port 8000

# 3. Web (talks to the backend through the Vite proxy)
cd ../web
npm install
npm run dev:http               # http://localhost:5173  -> pick a demo account
```

Without a backend, `npm run dev` (or the published single-file demo) runs the same UI against the
in-browser demo server in `web/src/server`, a port of the backend services that answers the same
routes with the same JSON. `tools/parity.py` proves the two agree on every displayed figure.

### Demo accounts
Sign in from `/#/login`. Try **Rajesh Mehta** (Mehta Jewellers, owner) and **Ramesh Soni** (karigar) and
look at the same entries from both sides. All shops, people and figures are fictional and labelled as demo data.

## Tests

```bash
cd backend && pytest -q                       # 19 workflow tests on PostgreSQL, through the API, under RLS
cd web && npm run test:server                 # arithmetic vectors + workflows on the demo server
cd web && npx tsx src/server/selftest.ts /tmp/ts.json && cd ../backend && python ../tools/parity.py /tmp/ts.json
```

The backend tests cover: issue → confirm from both roles, self-confirmation refused, idempotent offline replays,
duplicate submissions, dispute → re-record, partial returns reconciling to zero, corrections needing the
counterparty, database refusing UPDATE/DELETE of confirmed rows, hash-chain tamper detection, RLS isolation
between karigars and between jewellers, settlement approvals/disputes/revisions/payments, permissions,
voice-entry drafts never creating entries, GST return-limit alerts, profile sharing, notifications, reminders.

## What is real and what is an integration point

| Area | Status |
|---|---|
| Ledger, confirmations, disputes, corrections, settlements, payments, challans | Implemented end to end, tested |
| Decimal arithmetic, 3 dp grams, NUMERIC columns | Implemented; no floats anywhere in gold maths |
| Append-only + immutable confirmed rows | PostgreSQL triggers (`backend/sql/integrity.sql`) |
| Tamper evidence | Per-jeweller SHA-256 hash chain + `/api/ledger/verify` (see limits in ARCHITECTURE.md) |
| Row Level Security | Policies + non-superuser `ck_app` role; API sets `app.user_id` per request |
| Live updates | WebSocket `/ws`, events sent only after commit |
| Offline (karigar) | Cached reads, outbox with idempotency keys, PWA app-shell service worker |
| Hindi / Marathi / English, read-aloud | Implemented (browser speech synthesis; uses the phone's installed voices) |
| Voice entry | Browser speech-to-text where available + deterministic rule-based extractor. **No LLM is connected.** `app/ai/parser.py` documents where to plug one in; its output passes the same validator |
| Photo of slip / scale | Stored as evidence. **No OCR service is connected**; the UI says so and asks for typed values |
| Discrepancy / settlement explanations | Template text written from computed figures; LLM rephrasing is optional and not connected |
| Auth | Demo tokens (`CK_DEMO_AUTH=1`). Supabase JWT verification is implemented behind `SUPABASE_JWT_SECRET` |
| Android push | `app/workers/reminders.deliver_push` is the FCM integration point (not connected) |
| Object storage | Local folder (`CK_UPLOAD_DIR`); swap for S3/Supabase Storage |
| Native Android app | The karigar app ships as an installable PWA. A React Native shell is the next step; see ARCHITECTURE.md |
| GST rules | Stored as reviewable settings with sources and a review date, not hard-coded. Confirm with a CA |
