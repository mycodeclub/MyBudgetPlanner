# MyBudgetPlanner — Project Plan

## Context
The founder manages a ~₹1.4L/month household budget by hand: fixed costs such as car EMI ₹29,343, CC loan ₹11,615, kids' fees and van, ₹20k to parents, ~₹30k car running costs, and father's office upkeep. On top of that come daily spends, emergencies and events. Money leaks unnoticed through quick-commerce and food apps (Blinkit, Zepto, Swiggy, Zomato). The product is a **public, India-first cash-flow app**. It captures every inflow and outflow automatically and legally, with explicit consent. It supports many banks and income sources, with manual entry as an always-available fallback. It answers questions in plain English or Hinglish ("how much on Zomato this month?", "how much on eggs, bread & milk?"). The aim is to help users cut miscellaneous spending and save.

Source docs: `Requirment/Rrquirment.txt` (all content). `Requirment/MyDecBudge.txt` is empty.

## Interview decisions
| Topic | Decision |
|---|---|
| Audience | Public product, India, INR |
| MVP platforms | **Android (MAUI) + Web (Angular)**. iOS in phase 2 from the same MAUI codebase |
| Team / time | Solo dev, ~6 months (26 weeks) to public MVP |
| Backend | .NET 10 REST API, EF Core, PostgreSQL |
| Auth | ASP.NET Core Identity + JWT access token + rotating refresh tokens. SSO: Google, Microsoft, email OTP; Apple when iOS ships |
| AI | Claude API: Haiku 4.5 for bulk parsing and categorization, Sonnet 5.5 for chat and vision OCR |
| Language | English UI; AI chat understands Hinglish |
| Hosting | Test: existing shared ASP.NET host plus a free managed Postgres (Neon or Supabase), since shared IIS hosts rarely offer Postgres or always-on workers. Prod: Docker on a cloud in an India region (Azure Central India or AWS Mumbai), decided by Phase 4 |
| Intake | Android SMS, Android notification listener, Gmail/email order parsing, bank statement upload (PDF/CSV/XLS, password-protected PDFs), receipt/screenshot OCR, manual entry. Account Aggregator after the MVP |
| Features | Multi-account/income ledger, fixed & recurring bills, loans/EMI & CC tracker, budgets, goals & emergency fund, alerts, investments, item-level grocery analytics, family/shared budgets, freemium subscription |

## Feasibility / legal constraints
- **Shopping accounts (Amazon, Flipkart, Blinkit, Zepto, Swiggy, Zomato) have no public consumer APIs.** Logging into or scraping them breaks their terms. The legal route is their **order/invoice emails** (Gmail API or a forwarding address) plus **screenshot/receipt OCR**.
- **Android SMS:** the Play Store permits READ_SMS for "SMS-based money management" through a Permissions Declaration. Filter on the device to known bank/UPI sender IDs and never upload personal SMS.
- **iOS** allows no SMS, notification or other-app access. iOS users rely on email, OCR, statement upload, manual entry and (later) Account Aggregator.
- **Gmail restricted scope** (`gmail.readonly`) needs Google OAuth verification plus a CASA security assessment (weeks of lead time and a fee). Start it in Phase 2. Until it is approved, Gmail works only for up to 100 test users. Fallback: a per-user forwarding address (`u123@in.<domain>`) via an inbound-email webhook.
- **Account Aggregator:** requires onboarding as an FIU through a technical service provider (Setu, Finvu, Onemoney). This is post-MVP.
- **DPDP Act 2023:** explicit, granular consent per source, a purpose notice, data export and delete, India data residency in prod, a breach process, and a privacy policy.

## Architecture
- **Modular monolith**, Clean Architecture:
  - `src/Api` (REST, versioned `/api/v1`, OpenAPI)
  - `src/Application` (use cases, MediatR, FluentValidation)
  - `src/Domain`
  - `src/Infrastructure` (EF Core/Npgsql, Claude client, storage, email, push)
  - `src/Worker` (Hangfire on Postgres: parsing, Gmail sync, alerts, recurring bills)
- `apps/web`: Angular (standalone components, signals, Angular Material, ngx-charts or ECharts)
- `apps/mobile`: .NET MAUI with MVVM (CommunityToolkit.Mvvm) and SQLite offline cache + sync. Android-specific services: SMS receiver/inbox scan, NotificationListenerService, share-target intent for screenshots
- `tests/`: xUnit + Testcontainers (Postgres); Angular tests with Jest or Vitest
- Shared: Docker Compose for local dev, GitHub Actions CI, Serilog + OpenTelemetry, Firebase Cloud Messaging for push
- Security: field-level encryption for raw ingestion payloads and account numbers (last 4 digits only stored in clear), secrets in a vault, rate limiting, audit log, row-level user/household scoping enforced in EF global query filters

### Core data model
- Identity: `User`, `Household`, `HouseholdMember` (role)
- Money sources: `Account` (bank / card / wallet / cash / loan / investment), `IncomeSource`
- Ledger:
  - `Transaction`: amount, direction, date, account, merchant, category, source, sourceRef, dedupeHash, status (auto / confirmed)
  - `TransactionItem`: name, normalizedProduct, qty, unit, price
  - `Merchant`, `Category` (hierarchical, system plus user), `Tag`
- Planning: `RecurringRule` (EMIs, fees, rent, parents' support), `Loan` (principal, rate, EMI, due day, outstanding), `Budget` (period, category, limit), `Goal` (target, deadline, linked account), `InvestmentHolding`
- Pipeline & governance: `IngestionRecord` (raw, encrypted), `ImportJob`, `Consent` (source, scope, grantedAt, revokedAt), `Notification`, `Subscription`, `AuditLog`

### Ingestion pipeline (one path for all sources)
`Capture → Parse → Normalize → Dedupe → Categorize → Review`
1. **Capture:** an SMS or notification is sent from the device as an already-filtered payload, an email arrives through the Gmail sync, or a file or image is uploaded.
2. **Parse:** deterministic regex templates per bank/UPI/merchant come first (cheap, private). Claude Haiku is the fallback for unknown formats. Claude vision handles receipts, screenshots and scanned statements.
3. **Normalize:** amount, date, account last-4, merchant, UPI reference, and line items.
4. **Dedupe:** the same spend often appears in SMS + notification + email + statement. Match on UPI/ref number, or on amount ±time window + account.
5. **Categorize:** user rules → merchant map → LLM suggestion. User corrections feed back into the rules.
6. **Review:** an "Inbox" of uncertain transactions to confirm with one tap. Manual entry is always available.

### AI chat
Claude Sonnet with **tool use over safe, user-scoped query functions**: `get_spend(filters)`, `list_transactions`, `compare_periods`, `top_items`, `budget_status`, `cashflow_forecast`. The model never writes raw SQL. The server injects the user and household scope. Answers can render a chart. Includes a monthly AI "leak report" that flags misc and quick-commerce overspend with suggestions.

## Phased delivery (26 weeks, solo)
**Phase 0 — Foundations (wk 1–2)**
- Solution skeleton, Docker Compose, CI, EF migrations, logging
- Identity: email OTP, Google, Microsoft, JWT + refresh
- Deploy the API to the test shared host with Neon Postgres; Angular app shell

**Phase 1 — Core ledger (wk 3–8)**
- Accounts, multiple income sources, categories, transaction CRUD, manual entry (web + Android)
- Recurring/fixed expenses, loan/EMI & CC bill tracker with due dates
- Dashboard: cash flow in vs out, category donut, monthly trend, filters (date, account, category, merchant)
- MAUI Android app: login, offline manual entry, sync

**Phase 2 — Auto-capture (wk 9–14)**
- Android SMS parser (templates for top ~20 Indian banks + UPI apps), notification listener (PhonePe, GPay, Paytm, Swiggy, Zomato), explicit consent screens per source
- Bank/CC statement upload (CSV/XLS/PDF incl. password-protected), import preview
- Screenshot/receipt OCR via Android share-target and web upload → line items
- Dedupe + categorization engine + review inbox
- **Start** Google OAuth verification/CASA and draft the Play SMS Permissions Declaration

**Phase 3 — Intelligence (wk 15–19)**
- Gmail order-email parsing (Blinkit, Zepto, Instamart, Amazon, Flipkart, Swiggy, Zomato, Myntra, CC statements), with forwarding-address fallback
- Item-level analytics (product normalization, e.g. "Amul Taaza 500ml" → milk)
- AI chat (Hinglish) + monthly leak report
- Budgets, goals and emergency fund, push alerts (overspend, EMI/bill due, unusual spend)

**Phase 4 — Product & launch (wk 20–26)**
- Household/family sharing (invite, roles, shared vs personal accounts)
- Freemium plans:
  - Free: manual entry, SMS, statements
  - Pro: AI chat, Gmail sync, OCR volume, family
  - Billing: Google Play Billing on Android, Razorpay on web
- DPDP compliance (consent ledger, export/delete), security review, load test
- Prod Docker deploy to an India-region cloud; Play Store closed → open beta; launch

**Post-MVP:**
- iOS app (Apple Sign-In, share extension, App Store review)
- Account Aggregator integration
- Investment sync (MF/CAS statements)
- Hindi UI
- Cash-flow forecasting

## Key risks
- Scope is large for one developer. Phases 0–2 are the must-ship core; Phase 3/4 items can slip to post-launch.
- Play SMS approval or Google CASA delays: statement upload and manual entry keep the app useful without them.
- Many SMS/email formats: build a template test corpus and LLM fallback, and monitor parse-failure rates.
- LLM cost: regex first, Haiku for bulk, cache merchant mappings, per-plan quotas.

## Deliverables after approval
1. Write this plan, expanded with an epic/story backlog per phase, to `/Users/ankit/MyData/Projects/MyBudgetPlanner/PROJECT_PLAN.md`.
2. Load the `artifact-design` skill and publish the same plan as a shareable HTML page: timeline, architecture diagram, data-intake diagram, phase backlog.
3. Save a project memory with the key decisions.

## Verification
- Check that the plan covers every requirement in `Rrquirment.txt`:
  - fixed expenses, multiple incomes
  - daily/irregular expenses, emergencies
  - app/SMS/email capture, charts, filters
  - merchant and item queries, savings
- Open the published page on a phone-width view to check layout. Confirm the file renders in the repo.

---

## Backlog — epics & stories per phase

### Phase 0 — Foundations (wk 1–2)
- **E0.1 Repo & tooling:** mono-repo layout (`src/`, `apps/web`, `apps/mobile`, `tests/`), `.editorconfig`, Directory.Packages.props, Docker Compose (api + postgres + pgadmin), GitHub Actions (build, test, lint), Conventional Commits.
- **E0.2 API skeleton:** .NET 10 Web API, versioning, OpenAPI/Scalar, ProblemDetails, Serilog, health checks, CORS, rate limiting.
- **E0.3 Persistence:** EF Core + Npgsql, `AppDbContext`, base entity (Id as GUID v7, CreatedAt/UpdatedAt, soft delete), global query filter for user/household scope, migrations pipeline, seed of system categories (Indian-context: Groceries, Quick-commerce, Food delivery, Fuel, EMI, School fees, Parents support, Medical, Utilities, Rent, Events/Gifts, Emergency, Home repair, Investments…).
- **E0.4 Identity:** ASP.NET Core Identity, email OTP sign-in, Google + Microsoft external login, JWT (15 min) + rotating refresh token (30 days, reuse detection), device sessions list / revoke.
- **E0.5 Web shell:** Angular app with auth guard, HTTP interceptor (token refresh), layout, theming.
- **E0.6 Test env:** deploy API to shared ASP.NET host, Neon Postgres, environment config.

### Phase 1 — Core ledger (wk 3–8)
- **E1.1 Accounts & income:** CRUD for bank/card/wallet/cash/loan/investment accounts; multiple income sources (salary, rent, freelance, business) with expected monthly amount.
- **E1.2 Transactions:** CRUD, split transactions, transfers between own accounts (not counted as spend), tags, notes, attachments.
- **E1.3 Manual entry UX:** quick-add (amount → category → done) under 5 seconds; recent/favorite merchants.
- **E1.4 Recurring & fixed expenses:** rules (monthly EMI, school fees, van, parents' support), auto-generate expected entries, mark paid, upcoming bills view.
- **E1.5 Loans & credit cards:** loan schedule (principal, rate, tenure, EMI, outstanding), CC statement date / due date / limit tracking.
- **E1.6 Dashboard:** month cash flow (income − fixed − variable = free cash), category donut, 6-month trend, top merchants, filters (date range, account, category, merchant, source).
- **E1.7 MAUI Android app:** login (incl. Google), dashboard, quick-add, transaction list, SQLite offline queue + sync endpoint (`/sync` with change tokens).

### Phase 2 — Auto-capture (wk 9–14)
- **E2.1 Consent framework:** per-source consent screens + `Consent` ledger; revoke purges source data.
- **E2.2 Android SMS:** sender-ID allowlist (bank/UPI/card), historical inbox scan (user-chosen range) + live BroadcastReceiver, on-device regex templates, upload only matched financial SMS.
- **E2.3 Notification listener:** PhonePe, GPay, Paytm, BHIM, Swiggy, Zomato, Blinkit, Zepto payment/order notifications.
- **E2.4 Statement import:** CSV/XLS/PDF (incl. password-protected bank PDFs), column-mapping templates per bank, Claude fallback for unknown layouts, preview + confirm.
- **E2.5 OCR:** Android share-target + web upload for screenshots/receipts; Claude vision → merchant, total, line items.
- **E2.6 Pipeline engine:** normalize, dedupe (ref no. / amount+time window+account), categorization (rules → merchant map → Haiku), review inbox, "learn from correction".
- **E2.7 Compliance prep:** Play SMS Permissions Declaration + demo video; start Google OAuth verification/CASA.

### Phase 3 — Intelligence (wk 15–19)
- **E3.1 Email intake:** Gmail OAuth (incremental sync via history API) + per-user forwarding address fallback; parsers for Blinkit, Zepto, Instamart, BigBasket, Amazon, Flipkart, Myntra, Swiggy, Zomato, CC statements.
- **E3.2 Item analytics:** product normalization dictionary (milk, eggs, bread…), price-per-unit trends, "items spend" queries.
- **E3.3 AI chat:** Claude Sonnet tool-use over scoped query functions, Hinglish, chart responses, conversation history, per-plan quota.
- **E3.4 Leak report:** monthly insights — quick-commerce frequency, small-ticket misc spend, subscriptions found, savings suggestions.
- **E3.5 Budgets & goals:** category budgets, savings goals, emergency fund target (e.g. 6× fixed costs), progress.
- **E3.6 Alerts:** FCM push + in-app: budget 80%/100%, bill/EMI due, unusual spend, low free-cash forecast.

### Phase 4 — Product & launch (wk 20–26)
- **E4.1 Household:** invite by link/email, roles (owner/member/viewer), shared vs private accounts, household dashboard.
- **E4.2 Investments (manual):** SIP/MF/FD/PPF/stocks holdings & contributions counted in cash flow.
- **E4.3 Monetization:** plans & entitlements, Google Play Billing, Razorpay subscriptions on web, webhooks.
- **E4.4 DPDP & security:** privacy policy, data export (JSON/CSV), account delete, field encryption audit, OWASP ASVS L2 checklist, pen-test pass, backups & restore drill.
- **E4.5 Prod infra:** Docker images, India-region cloud (managed Postgres, object storage, secrets), Hangfire worker container, monitoring/alerts.
- **E4.6 Launch:** Play closed beta → open beta, crash reporting, feedback loop, landing page.

## Requirement traceability
| Requirement (Rrquirment.txt) | Covered by |
|---|---|
| Fixed expenses (EMIs, fees, van, parents, car, office) | E1.4, E1.5 |
| Income ~1.4L, multiple income sources | E1.1 |
| Daily expenses, rent, cab, restaurant, medical, events, emergency, repairs | E0.3 categories, E1.2, E1.3 |
| Emergency fund, savings | E3.5 |
| Read Blinkit/Swiggy/Zomato/PhonePe/SMS/emails | E2.2, E2.3, E3.1, E2.5 |
| Charts & filters | E1.6 |
| "How much on Zomato this month" | E3.3 |
| "How much on eggs, bread & milk" | E2.5, E3.1, E3.2, E3.3 |
| Reduce losses on grocery apps | E3.4 |
