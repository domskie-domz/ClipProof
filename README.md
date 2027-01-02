# ClipProof

**Proof & payout tracking for clippers and short-form creators.**
Track every clip, its views, approval status and estimated payout across TikTok, YouTube, Instagram and Facebook — in one ledger you can export as client-ready proof.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Local-first](https://img.shields.io/badge/local--first-no%20account%20needed-blue.svg)](#run-it)
[![Status: MVP](https://img.shields.io/badge/status-MVP-orange.svg)](#roadmap)

## Why ClipProof?

Clippers get paid per 1,000 views, but proof lives everywhere: campaign dashboards, screenshots, spreadsheets and chat threads. Expensive analytics subscriptions track vanity metrics — they don't answer the only questions that matter:

- Which clips are **pending, approved or rejected**?
- How much have I **actually earned** at this campaign's rate?
- Can I send a client a **clean proof pack** in one click?

ClipProof is the focused, cheaper answer: a clip ledger with payout math and export, not another bloated dashboard.

## Features (MVP)

- **Clip ledger** — title, platform, views, rate ($/1K) and status per clip
- **Payout estimate** — automatic `views ÷ 1,000 × rate` per clip
- **Approval tracking** — Pending / Approved / Rejected, with approved-earnings total
- **Summary bar** — total clips, total views, approved $ at a glance
- **CSV proof export** — download your ledger for clients, campaigns or records
- **Local-first** — data stays in your browser (`localStorage`); no account, no tracking

## Run it

No build step, no dependencies:

```bash
git clone https://github.com/domskie-domz/ClipProof.git
cd ClipProof
# open index.html in any browser
```

Or just open `index.html` directly — it's a single self-contained file.

## How it works

1. Add a clip: title, platform, current views, campaign rate ($ per 1K views), status.
2. ClipProof estimates its payout and rolls it into your totals.
3. Update views/status as campaigns review your clips.
4. Export CSV whenever a client or campaign asks for proof.

## Roadmap

- [ ] Campaign ledger (rate, max payout, US-audience % gate, deadline, brief link)
- [ ] Per-platform view refresh + history snapshots
- [ ] Proof-pack export (CSV + printable PDF summary)
- [ ] Duplicate-submission guard (same clip, same campaign)
- [ ] Supabase sync (multi-device) + optional Stripe plans
- [ ] Earnings reports by campaign / platform / month

## Related project

- [InvoiceFlow](https://github.com/domskie-domz/InvoiceFlow) — invoicing & payment reminders for freelancers, by the same author.
- [ShadePath](https://github.com/domskie-domz/ShadePath) — shaded walking routes with Gemini heat-safety explanations.

## License

MIT © Dominic Hermosilla — see [LICENSE](LICENSE).

## Status update (2027-01-02)
MVP local-first ledger live in repo. Next: campaign ledger (rate/max/US% gate/deadline), duplicate-submission guard, proof-pack PDF export, then Supabase sync.
