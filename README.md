# Private Invoice Agent

**Encrypted invoice links for freelancers — with a metadata leak score before you send.**

Built for the BNB Chain Privacy Hackathon, AnomaPay track ("Onchain Privacy Made Easy").
This is an **LLM-assisted prototype**: designed and written with AI assistance, reviewed by a human.

## The problem

Freelancers share invoices as PDFs, screenshots, and payment links that expose the client's
name, the project, and their income to anyone who gets the file — and memos like
"Invoice #1042 for Acme landing page" permanently link a wallet to a client and a salary.
Onchain privacy tools exist, but the *invoice-sharing layer* is where the leak happens first.

## What it does

1. **Create an encrypted invoice in one tap.** Client, amount, memo, and receiving address are
   encrypted in the browser with AES-GCM (WebCrypto). The decryption key lives only in the
   link fragment (`#…`), which browsers never send to a server. No account, no backend,
   no database — the whole app is one static HTML file.
2. **Payer opens the link, invoice decrypts locally.** They see the invoice and a payment QR.
   The hosting server only ever saw ciphertext.
3. **Metadata Leak Score (0–100) before sending.** The agent checks the three leaks that
   actually deanonymise freelancers:
   - memo containing client name / email / phone / invoice numbers (−35),
   - reused or name-like receiving address (−30),
   - distinctive amount + fixed due time fingerprint (−20).
   Bands: red <60, yellow 60–84, green ≥85. A one-tap **Fix** cleans the memo and drops the
   exact due time, then re-scores instantly.

## Honest scope

- This fixes the invoice-sharing layer. It does **not** hide amounts or addresses on a public
  blockchain, and it is **not** yet an AnomaPay integration — the natural next step is routing
  the actual payment through a shielded rail such as AnomaPay so the on-chain leg matches the
  private invoice leg.
- Whoever holds the full link can read the invoice. Treat the link like the invoice itself.
- Not audited. Do not use for high-value invoices yet.

## Run it

Open `index.html` in any modern browser, or serve the folder with any static host.
No build step, no dependencies except a QR library loaded from CDN (the app degrades to
showing the link text if the CDN is unreachable).

## Roadmap

- Shielded payment leg via AnomaPay (pay from the invoice page, not just a QR).
- Fresh-address helper: derive a new receiving address per invoice.
- Selective disclosure: prove income range to a lender without revealing clients.
