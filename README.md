# fedi-board

Source code for **SatsBoard**, a person-to-person community board for Fedi federations. Members can post odd jobs, items for sale, services and wanted notices, paying in sats.

**Live app:** [satsboard-fedi.vercel.app](https://satsboard-fedi.vercel.app/)

SatsBoard is an independent project and is not an official Fedi product. It was scaffolded with `create-fedi-app@0.1.5 --database turso`. The product name is set in `lib/config.ts` (`APP_NAME`).

## Run locally

```bash
cp .env.example .env.local   # set PAYMENT_BACKEND=mock for offline development
npm ci
npm run dev                 # development toolbar mocks window.webln / window.nostr
```

Run the checks and production build:

```bash
npm run typecheck
npm test
npm run build
```

## How it works

- **Post (5 sats) / bump (100 sats)**: the server asks the operator's wallet for an invoice
  (`lib/payments/*`), checks the BOLT11 amount equals the price, stores a `pending` payment, and
  returns the invoice. The client pays with `window.webln.sendPayment`, then calls
  `POST /api/payments/:id`. The server decides (`lib/payments/verify.ts`):
  1. backend says settled (LUD-21 `verify` URL, or LNbits API) → accepted (a returned preimage must match the hash);
  2. else, if `ACCEPT_PREIMAGE_PROOF=true`, the client's preimage is accepted only if
     `sha256(preimage) == payment_hash` of the invoice the server itself fetched;
  3. otherwise it stays pending (client polls). Effects apply once (conditional UPDATE).
- **Adapters** (`IPaymentBackend`): `lnurl`, `lnbits`, `mock`. Blink can be added by implementing
  `createInvoice` + `checkSettlement`.
- **Identity/auth**: writes need a NIP-98 (kind 27235) event signed by `window.nostr`; the server
  checks signature, URL, method, payload hash, 60s freshness, and replay. Only the author can edit,
  remove or bump.
- Listings expire after 30 days. Reports hide a listing at `REPORT_HIDE_THRESHOLD` distinct reporters (or 1 admin).
- Outside Fedi the board is read-only with an "open in Fedi" notice.

## Security

Please report vulnerabilities privately through the repository's [security page](https://github.com/gpvansat/fedi-board/security/advisories/new).
