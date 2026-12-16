# ClearKarat web dashboard

React + TypeScript (Vite). The jeweller's view of the shared gold ledger.

```bash
npm install
npm run dev        # http://localhost:5173, expects the API at http://localhost:8000/api
npm run build      # production build in dist/
```

Set `VITE_API_URL` in `.env` to point at a different API. Voice entry uses the browser's speech
recognition (Chrome / Edge) in Marathi, Hindi or English. See ../README.md for the full guide.
