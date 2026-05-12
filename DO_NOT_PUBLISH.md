# DepositIQ — Do Not Publish Checklist

> Items that must NEVER appear in any public repository, screenshot, or demo recording.
> Review this list before every commit or publish action.
> © 2025–2026 Ahmad Al Baba. All rights reserved.

---

## Credentials & Keys (Never Publish)

| Item | Location in Project | Risk |
|---|---|---|
| `BUILT_IN_FORGE_API_KEY` | `.env` / server env | Full LLM API access |
| `JWT_SECRET` | `.env` / server env | Session forgery |
| `STRIPE_SECRET_KEY` | `.env` / server env | Financial fraud |
| `STRIPE_WEBHOOK_SECRET` | `.env` / server env | Webhook spoofing |
| `DATABASE_URL` | `.env` / server env | Full database access |
| `VITE_FRONTEND_FORGE_API_KEY` | `.env` / client env | Frontend API abuse |
| `OAUTH_SERVER_URL` | `.env` | Auth infrastructure exposure |
| `OWNER_OPEN_ID` | `.env` | Owner account linkage |

---

## Internal URLs (Do Not Expose)

| Item | Why |
|---|---|
| Internal S3 bucket names and paths | Enables enumeration of stored files |
| Internal API base URLs | Enables direct API abuse bypassing rate limits |
| Manus platform internal endpoints | Platform infrastructure exposure |
| Database host and credentials | Direct database access |

---

## Business Logic (Do Not Disclose)

| Item | Why |
|---|---|
| AI prompt templates and system prompts | Core IP — the prompts define the product's analytical quality |
| Credibility scoring algorithm | Proprietary scoring methodology |
| Contradiction detection logic | Core differentiator |
| Pricing tier limits and override logic | Competitive sensitivity |
| AppSumo redemption validation logic | Fraud prevention |
| Referral commission calculation | Business model sensitivity |

---

## Client & User Data (Never Publish)

| Item | Why |
|---|---|
| Real client names in screenshots | Attorney-client privilege concerns |
| Real case numbers | Case confidentiality |
| Real deposition content | Confidential legal material |
| User email addresses | Privacy / GDPR |
| Billing history or payment amounts | Financial privacy |

---

## Safe to Publish (This Package)

All files in this showcase package (`depositiq-showcase/`) have been reviewed and contain no sensitive data:

- `README.md` — product overview only
- `ARCHITECTURE.md` — high-level diagram, no internal logic
- `PRODUCT_BRIEF.md` — market positioning, no implementation details
- `TECH_STACK.md` — technology choices and rationale only
- `METRICS.md` — placeholder template, no real numbers
- `DEMO_GUIDE.md` — walkthrough script, no credentials
- `SCREENSHOTS/CAPTURE_GUIDE.md` — capture instructions only
- `LICENSE` — proprietary license text
- `index.html` — GitHub Pages landing page
- `DO_NOT_PUBLISH.md` — this file (safe to include as a reminder)

---

## Suggested GitHub Repo Name

```
ahmad-al-baba/depositiq-portfolio
```

Visibility: **Public** (this showcase package only — not the source code)

---

## Watermark Evidence

The following watermark is embedded in every file in this package as prior art evidence:

> *Built with DepositIQ — Ahmad Al Baba — 2026-05-12*

This timestamp establishes the build date for IP protection purposes.

---

> *Built with DepositIQ — Ahmad Al Baba — 2026-05-12*
