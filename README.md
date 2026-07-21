# Santosh Gupta

**18 years in financial technology. Now building AI tools for Indian professionals.**

IIM Indore MBA. I've spent my career deep inside fintech infrastructure — regulatory reporting, compliance tech, capital markets data. I spend my builder hours asking what AI can actually do for the Indian professional who's drowning in Form 16s and portfolio alerts.

---

## What I'm building → [sageapps.in](https://sageapps.in)

**SageApps** is a suite of AI-powered tools built specifically for Indian professionals. The gap I kept seeing: every AI product assumes you're in the US, filing a 1040, using Robinhood, and trusting Turbotax. None of them speak ITR-2, Zerodha, or AIS.

### Live products

| App | What it does | Status |
|-----|-------------|--------|
| **[TaxSage](https://sageapps.in/taxsage)** | AI reads your AIS PDF, flags mismatches before your CA misses them. Also: Regime Calculator, Capital Gains Summary (Zerodha + Kuvera + CAMS). | 🟢 Live |
| **[FinSage](https://sageapps.in/finsage)** | Daily 7 AM portfolio brief on Telegram. Nifty signals, deployment plan, portfolio audit. India-first. | 🟢 Live · 12 users |
| **MailSage** | Gmail triage on Telegram. Daily brief, noise filters, Signal Profile per user. | 🟢 Beta |
| **CleanSage** | Gmail + Drive storage cleanup with preview before delete. | 🟡 Parked |

---

## What I've actually learned building with AI

Not the buzzword version. The friction version.

**Multi-source data is where bugs hide.** When you combine Zerodha Tax P&L + Kuvera Capital Gains + CAMS into one summary, the bug isn't in the individual parsers — it's in how you handle sign conventions across sources. STCG losses parsed correctly from one file turn positive when summed against another. Silent wrong answer, not a crash. Validate each source independently before combining. Always.

**LLM latency is a UX and infra problem simultaneously.** Claude API calls for PDF extraction run 30–90 seconds. Gunicorn's default 30s timeout kills the worker. nginx's 60s proxy_read_timeout gives a 504 before gunicorn does. You have to coordinate three timeout boundaries: gunicorn worker (`-t 120`), nginx (`proxy_read_timeout 120s`), and the Claude API itself. One mismatch and users get a cryptic error instead of an answer.

**"Privacy-first" is load-bearing, not a marketing line.** TaxSage processes real AIS PDFs with PAN + DOB. Promising "not stored" means no `open(path, 'w')` anywhere in the codebase for that data — not "we delete it later." Users trust you with their most sensitive financial data. The architecture has to be the promise.

**Cost control from day one, not later.** Claude Sonnet for structured extraction, not Opus. Signal Profile filtering client-side before any API call. 60-minute brief cache in MailSage. At 100 paid users the cost structure is clear before you're underwater.

---

## Stack I actually use

```
AI/LLM     Claude API (Anthropic) — Sonnet for production, reasoning for scoping
Backend    Python · Flask · gunicorn · pikepdf
Infra      DigitalOcean Bangalore · nginx · supervisorctl · GitHub Pages
Bots       Telegram Bot API — one bot per app, isolated Signal Profiles
Data       SQLite · Redis (cache) · in-memory for sensitive docs (no disk write)
Deploy     git push MacBook → git pull droplet → supervisorctl restart
Secrets    .env on droplet only — never in repo
```

---

## Experience context

- **Domain:** Capital markets infrastructure, regulatory reporting, compliance tech
- **Region:** India/APAC · EU (MiFID) · US (SEC/CFTC) · SG (MAS)
- **Role type:** Product + technical hybrid — I write the specs and read the code
- **Education:** IIM Indore MBA — finance + strategy, Computer Science & Engg. - MNNIT Allahabad (MNREC) . The AI I build has to survive product-market fit tests, not just compile.

---

## Currently learning

- Prompt engineering that actually holds under adversarial inputs (not just happy-path demos)
- Multi-agent orchestration — when a single Claude call becomes a bottleneck, not a feature
- PDF extraction reliability across varied document formats (Indian CA-generated PDFs are a special challenge)
- Building trust with financial users who are appropriately paranoid about data

---

## Where to find the work

- 🌐 [sageapps.in](https://sageapps.in)
- 📊 [TaxSage — free ITR tools](https://sageapps.in/taxsage)
- 📱 [FinSage on Telegram](https://t.me/FinSageAI_bot)
- 📦 [This repo](https://github.com/GuptaSantosh/sageapps) — public monorepo, real code

---

*Building in public at sageapps.in. If you're an Indian professional who's tired of generic AI that doesn't know what Form 16 is — that's who I'm building for.*
