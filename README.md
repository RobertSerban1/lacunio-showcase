<p align="center">
  <img src="screenshots/01-landing.jpg" alt="Lacunio – landing page" width="100%">
</p>

<h1 align="center">Lacunio</h1>
<p align="center"><b>See every month where your invoices lose you money.</b></p>
<p align="center">
  <a href="https://lacunio.onrender.com"><b>▶ Live demo</b></a> &nbsp;·&nbsp;
  <a href="README.ro.md">Română</a> &nbsp;·&nbsp;
  <a href="#price-radar">Price radar</a> &nbsp;·&nbsp;
  <a href="#screenshots">Screenshots</a> &nbsp;·&nbsp;
  <a href="#architecture">Architecture</a>
</p>

> **The source code is private.** This repository presents the project: what it does, how it is built and what it
> looks like. Access to the code can be granted on request (for example for a technical interview) – see [Contact](#contact).

---

## What it is

Lacunio is a **business process automation** for Romanian companies: it automates the monthly audit of the invoices a
company **issues and receives
through e-Factura** (the national e-invoicing system run by ANAF, UBL 2.1 / CIUS-RO). It compares every month with the
previous ones, with the company's contracts and with public registries, and shows **where money is being lost** –
each finding with the exact invoice lines it was calculated from.

When the invoices alone cannot settle a point (was this price increase agreed?), Lacunio asks – once. The answer
becomes a rule and the question is not asked again. When it finds a problem, it **proposes** what to do (for example
a ready-to-send email asking a supplier for a credit note) – it never sends, issues or changes anything by itself.

It is built for companies with many recurring invoices: maintenance, security, cleaning, rentals, IT, subscriptions.

### Where AI is used

- **Reading documents on its own:** contracts uploaded as PDF, Word or scanned images are read automatically with
  neural-network OCR (Tesseract, LSTM models, 8 languages), including skewed, noisy or rotated scans; the rates, dates,
  indexation and notice periods are then extracted and linked to the invoices.
- **Optional language model:** the same contract reading can run through an LLM (Anthropic API, structured output),
  implemented and tested, switched off on the public demo.
- **Not for the money:** every amount comes from deterministic rules and SQL, verifiable line by line – a model never
  decides what was lost.

## Try it

> **An idea showcase, not a public service.** The site is a working presentation of the idea with fictitious data.
> Public sign-ups are disabled on purpose: real invoices contain personal and financial data, and accepting them
> would require a legal operator, a data processing agreement with every company and backed-up hosting (GDPR).

**[lacunio.onrender.com](https://lacunio.onrender.com) → “Try the demo”** – no account, no email. The demo opens two
fictitious companies with 15 months of invoices and a guided tour of every screen, in Romanian or English.

<sub>Hosted on a free plan: after 15 minutes without visitors the server sleeps, and the first visit takes about a minute.
All companies, partners and invoices in the demo are fictitious.</sub>

<p align="center"><img src="screenshots/03-report.png" alt="Monthly report" width="100%"></p>

## What it finds

About **75 deterministic checks**, grouped in five categories:

| | Category | Examples |
|---|---|---|
| **A** | **Unbilled revenue** | work delivered but missing from an invoice, a month skipped, a client billed below the contract or below what other clients pay, a cancelled invoice never re-issued, a misplaced decimal point on your own invoice |
| **B** | **Overpayment** | the same invoice received twice (also under a different number), the same period billed twice, a cancelled subscription still billed, an advance never deducted, a supplier above the contracted rate, the same item cheaper from another supplier |
| **C** | **Margin erosion** | a supplier's price rose but your price to the client did not, an item resold below cost, discounts that keep growing |
| **D** | **Risk** | a new bank account on a supplier's invoice, a supplier or client inactive in the ANAF register, VAT rates that do not match the delivery date, invoice totals that do not add up, an exchange rate far from the BNR rate, an invoice sent late to e-Factura or rejected by it |
| **E** | **Review** | prices unchanged for a long time while inflation (INS consumer price index) rose, a contract that renews automatically soon, a client buying less, a client you depend on too much |

Every finding is tracked through **three figures that are never mixed**: *Identified* (calculated by Lacunio),
*Confirmed* (verified by the user) and, kept apart, *Still lost per month* (calculated: the recurring losses not yet
fixed, with a 12-month projection that follows each item's billing period and stops at the end of the contract tariff;
nothing to enter by hand). There is no "recovered" total: invoices do not show payments. Instead, a confirmed problem
**closes by itself** when the following months' invoices show the fix (a credit note, the missing invoice, the price
back to normal), with that document attached for the accountant; one fixed without a document is closed with one click
("Settled another way"), and a problem that comes back is flagged again.

## Beyond the findings

- **This month's to-do list** – one list of actions built from the findings (risks first, then money to claim, collect
  or negotiate), each with its evidence and the next step: answer, copy the drafted email, invoice, or check.
- **Where you can raise prices** – clients whose prices fell behind inflation, other clients or the contract, with the
  yearly gain, the reason in figures, a simulation (“+5% on prices below inflation”) and a draft email to the client.
- **Your suppliers & Claim money back** – what you paid each supplier, every price increase compared with inflation,
  and one email per supplier for everything they invoiced on top of what was due.
- **Your clients** – revenue, share, discounts, prices that went up or down, the cost visible in supplier invoices.
- **Subscriptions** – a register of everything paid monthly or periodically, overlaps and upcoming renewals.
- **Goods & licences** – what you buy to sell on versus what reaches your invoices: licences paid for and invoiced to
  no one, a purchase for a client (by delivery address or order) never re-invoiced, stock that does not go out; the same
  product linked under another name or pack (box, cable roll sold by the metre), asked once when unsure. Many invoices
  are reconciled at once (a hand-written min-cost max-flow), the materials of one job are judged together, each client's
  usual re-invoicing delay is learned, and everything Lacunio learns can be corrected or undone.
- **Due dates** – what is due to be collected and paid in the next 30 days, week by week.
- **Contracts** – contract rates (with yearly indexation) checked against the invoices; contracts can be **read
  automatically** from PDF, Word or scanned images (OCR in 8 languages), with the doubtful parts flagged.
- **Monthly pack** – one PDF for the accountant with everything confirmed; a PDF and Excel dossier for each finding.
- **Trends** – the figures month by month and a yearly summary.

## Price radar

Lacunio also checks, automatically, whether the products on supplier invoices can be bought cheaper elsewhere. A
separate crawler, the **price radar**, looks for the same product in Romanian online stores and in **SEAP** public
procurement (what the state paid), and the Suppliers screen shows the market price, the yearly saving and a
ready-to-send argument for the supplier.

- **The same product, not a similar one.** Every product title gets a fingerprint: barcode, model code, brand, size and
  pack, original or compatible, scent or variant. A match is either *identical* (same barcode), *certain* (same strong
  model code, brand and condition) or *probable* – and only then the user is asked once: "Is this the same product?".
- **Built to run for free.** The index of store products is built from sitemaps, public store catalogs (WooCommerce,
  Gomag) and the Common Crawl archive (queried with DuckDB), stored in a compressed SQLite database and searched locally;
  a store is contacted only for today's price of a specific product. Prices are read only from schema.org structured
  data, per unit and without VAT, as on the invoice.
- **Private by design.** Only product codes (brand, model code, barcode) leave Lacunio – never the invoice text, the
  company, the supplier, the price or the quantity. A weekly GitHub Actions job refreshes the prices and publishes them
  to the database; opening the page sends no request to any store.
- **Polite and lawful.** It respects robots.txt, waits between requests, keeps a weekly budget per store, never uses
  proxies or disguises, honours the EU text and data mining opt-out, and a public `/radar` page explains how a site can
  stop it.

## Screenshots

| | |
|---|---|
| ![Findings with evidence](screenshots/04-findings.png) **Findings**, each with its evidence | ![Questions](screenshots/05-questions.png) **Questions** – asked once, then remembered |
| ![Where you can raise prices](screenshots/06-where-to-raise-prices.png) **Where you can raise prices**, with simulation | ![Suppliers](screenshots/07-suppliers-claims.png) **Suppliers** and money to claim back |
| ![Subscriptions](screenshots/08-subscriptions.png) **Subscriptions register** | ![Trends](screenshots/09-trends.png) **Trends** month by month |
| ![Contracts](screenshots/10-contracts.png) **Contracts** checked against invoices | ![Guided tour](screenshots/11-guided-tour.png) **Guided tour** for first-time users |
| ![Goods and licences](screenshots/16-goods-and-licences.png) **Goods & licences** – what you buy versus what you invoice | |
| ![Dark mode](screenshots/12-report-dark.png) **Dark mode** | ![English](screenshots/15-report-english.png) **English** interface |

<p align="center">
  <img src="screenshots/13-mobile-report.png" alt="Mobile – report" width="32%">
  &nbsp;
  <img src="screenshots/14-mobile-questions.png" alt="Mobile – questions" width="32%">
</p>
<p align="center"><sub>Responsive from 360 px phones to large desktop screens.</sub></p>

## Architecture

```mermaid
flowchart LR
    SPV["ANAF e-Factura (SPV)<br/>OAuth 2.0"] --> API
    Upload["XML / ZIP upload"] --> API
    UI["Web app<br/>React + TypeScript"] <--> API["API server<br/>Python · FastAPI"]
    API --> Engine["Audit engine<br/>deterministic rules + SQL"]
    Engine --> DB[("PostgreSQL<br/>Row-Level Security<br/>per company")]
    API --> Reg["Public registries<br/>ANAF · BNR rates · INS inflation"]
    API --> Docs["PDF & Excel<br/>dossiers, monthly pack, export"]
    API --> OCR["Contract reader<br/>PDF · Word · OCR (Tesseract)"]
    Radar["Price radar<br/>online stores · SEAP<br/>weekly job"] -->|market prices| DB
```

- **Deterministic by design.** Every check is a fixed rule over invoice data, verifiable line by line: the same invoices
  always give the same findings. Amounts are never produced by a language model.
- **Isolation is enforced by the database, not by the code.** Each request runs as a restricted role with the current
  company set on the connection; PostgreSQL Row-Level Security policies filter every table.
- **One engine, two databases.** The same checks run on SQLite (command line, tests) and PostgreSQL (server); a test
  verifies both give identical findings.

## Tech stack

| Area | Technologies |
|---|---|
| Backend | Python, FastAPI, Uvicorn, psycopg 3, lxml, Jinja2 |
| Database | PostgreSQL 17 (Row-Level Security, triggers, SECURITY DEFINER functions), SQLite |
| Frontend | React, TypeScript, Vite – no component library, custom design system (light/dark) |
| Documents | ReportLab (PDF), openpyxl (Excel) |
| AI & documents | Tesseract OCR (neural-network LSTM models, 8 languages), optional LLM extraction (Anthropic API, structured output), PDFium, rule-based extraction |
| Integrations | ANAF e-Factura via OAuth 2.0 (implemented and tested against a simulated ANAF server), ANAF public register, BNR exchange rates, INS consumer price index |
| Security | scrypt, Fernet encryption, CSP/HSTS, Have I Been Pwned (k-anonymity) |
| Infrastructure | Docker, Render (Frankfurt), Neon PostgreSQL (Frankfurt), GitHub Actions |
| Price radar | SQLite, DuckDB (Common Crawl index), Playwright, sitemaps, schema.org structured data, GitHub Actions |
| Testing & quality | pytest, fuzzing, Bandit, pip-audit, npm audit, Gitleaks, OWASP ZAP |

## Engineering highlights

- **Security**
  - passwords hashed with scrypt; weak and breached passwords refused (local list + k-anonymity breach check);
  - session cookies `HttpOnly`, `Secure`, `SameSite=Strict`, `__Host-` prefix; strict Content-Security-Policy and HSTS;
  - brute-force throttles stored in the database; bank accounts on invoices encrypted at rest;
  - database roles hardened (no public access, no temporary tables, per-role time and connection limits) and
    every table with company data checked by a test to have Row-Level Security;
  - Gitleaks scans the whole Git history every night for leaked secrets;
  - an append-only activity log per account that the application cannot modify;
  - hardened XML/ZIP parsing (no DTD or external entities, size and zip-bomb limits), fuzzed with thousands of
    malformed and malicious files;
  - automated tests that check **every** API endpoint has an access guard and refuses strangers, including
    object-level authorization (OWASP API1 / BOLA);
  - knowing a company's tax ID is never enough: each company is tied to the account that added it, and the automatic
    e-Factura connection asks ANAF, before keeping any key, whether the certificate used has SPV rights for that tax ID –
    without them nothing is stored, no invoice is fetched and the attempt is logged.
- **Privacy (GDPR)** – data export in JSON and Excel, account and company deletion, privacy policy, terms and data
  processing agreement; administrators see accounts, never other people's companies or invoices.
- **Testing** – 737 automated tests, a generator of fictitious invoices with planted problems and their later
  corrections, and a volume test with 7,560 invoices to keep false alarms low.
- **Continuous integration** – nightly when the Python code changed (tests on PostgreSQL 17, Bandit, pip-audit, Gitleaks), weekly
  OWASP ZAP scan, npm audit and the frontend build when the interface changes; scheduled jobs keep the BNR exchange rates and the INS inflation index up to date.
- **Performance** – results cached per company and invalidated by database triggers on any change; on a 7,560-invoice
  company the first report went from 139 s to about 1 s; a month's checks now make a third fewer database round trips
  (281 → 183).
- **Product details** – Romanian and English everywhere (including emails and PDFs), light and dark themes, a guided
  tour, and undo for accidental answers and uploads.

## In numbers

| | |
|---|---|
| Checks | ~75 |
| API endpoints | 75 |
| Automated tests | 737 |
| Python | ~37,000 lines |
| TypeScript | ~16,400 lines |
| Interface languages | 2 (Romanian, English) |
| Contract languages | 8 |

## Contact

**Robert Serban** – serbanrobert43@yahoo.com

The source code is kept private. For a technical interview I can give read access to the repository.

---

<sub>© 2026 Robert Serban. All rights reserved. See [LICENSE](LICENSE).</sub>
