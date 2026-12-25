# ERPSav

**The cost recovery ERP. It finds money a business already overpaid and helps get it back.**

[Live site](https://erpsav.com) · [Three minute film](https://youtu.be/yYIJgHTZBlg) · Built and run by [Mark DeLeap King](https://markdeleapking.com)

![ERPSav home page](screenshots/desktop.png)

## The problem

Businesses lose money in places nobody has time to check: duplicate supplier payments, landlord charges that break the lease, utility and telecom billing errors, padded card processing fees, and warranty claims that were denied and never appealed. Finding it by hand takes weeks. Getting it back takes letters, follow-ups and patience.

## What I built

- **Recovery modules.** Supplier payments, lease charges, utilities and telecom, card fees, warranty claims, late payment interest, VAT reclaim, customs drawback and customer deductions. Each module is its own engine behind one registry.
- **Import without integration projects.** Upload a CSV or PDF, or forward invoices to a per-workspace email address. Headers from common systems are recognised automatically, and every row that cannot be read comes back with a line number and a reason.
- **Connectors** for accounting and payment systems, with credentials sealed at rest.
- **Cases, not reports.** Every finding becomes a case with a letter ready to send, and it stays open until the money lands.
- **Built for teams and advisers.** Multiple entities and currencies, agency workspaces, roles, two-step sign-in with recovery codes, and a referral partner programme.

## Watch it

A three minute film on how an import turns into money found and recovered.

<a href="https://youtu.be/yYIJgHTZBlg"><img src="screenshots/film.jpg" alt="ERPSav film on YouTube" width="640"></a>

## Architecture

```mermaid
flowchart LR
  I[CSV, PDF, email-in,<br/>connectors] --> P[Parser<br/>header aliasing]
  P --> E[Rule engines<br/>one per module]
  E --> F[Findings priced<br/>to the cent]
  F --> C[Cases and letters]
  C --> AI[LLM drafts the letter text]
  AI --> H[Person approves]
  E --> D[(Postgres)]
  C --> S[Stripe billing]
```

## Engineering highlights

- **Deterministic money.** Every dollar figure comes from rules, never from a model. AI only drafts the wording, and a person approves it before anything is sent.
- **No double counting.** When several rules fire on the same line, the expected recovery is the single highest recoverable amount, not the sum.
- **Hard stops win.** Late submissions, missing returns and duplicates are marked not recoverable whatever else matched.
- **Pure engines.** The rule engines do no I/O and are fully unit tested, which makes new modules cheap to add and safe to change.
- **Tenant isolation checks** run against production on every deploy, including a check that a request for another workspace's record returns a real 404.
- **Edge caching that respects app routing.** Public pages are cached at the edge while app data requests stay private, which fixed a class of bugs where cached redirects bounced visitors.
- **Statutory rate tables** for late payment interest are versioned by half year.

## Stack

Next.js (App Router) · TypeScript · Postgres · Stripe Billing with multi-currency prices · IMAP email ingestion · TOTP two-step sign-in · Cloudflare (WAF, Access, Turnstile, edge cache) · Node test runner

## Screens

<p>
  <img src="screenshots/mobile.png" alt="ERPSav on a phone" width="300">
</p>

---

<sub>The product source is private. This repository documents the product and the engineering decisions behind it. © 2026 [CloudVerg](https://cloudverg.com/) LLC. All rights reserved.</sub>
