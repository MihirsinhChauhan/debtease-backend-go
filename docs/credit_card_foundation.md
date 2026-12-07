# Technical Design Document

# Credit Card Foundation (Phase 0)

> **Status legend (mapped to current DebtEase codebase)**
>
> | Tag | Meaning |
> |-----|---------|
> | `DONE` | Already implemented and usable |
> | `UPDATE` | Exists, but must change for Phase 0 |
> | `NEW` | Does not exist — create in this phase |
> | `OUT` | Explicitly out of scope for Phase 0 |

---

## Objective

Build the foundational Credit Card **statement** module that allows users to:

* Attach statements to an existing credit card debt (`DONE` — cards already exist as debts)
* Upload a credit card statement (PDF) — `NEW`
* Parse statement contents — `NEW`
* Persist structured statement data — `NEW`
* Display parsed information — `NEW`
* No intelligence or decision engine — `OUT`

Phase 0 is **not** “create credit cards from scratch.” Cards are already a first-class debt subtype. This phase adds **statement upload → parse → store → show**.

---

## How Credit Cards Exist Today

DebtEase does **not** have a standalone `CreditCard` aggregate with issuer/last4.

| Layer | Current model |
|-------|----------------|
| Parent | `debts` row with `type = credit_card` |
| Extension | `credit_cards` table keyed by `debt_id` (1:1) |
| API | Nested under `/api/debts` (not `/api/credit-cards`) |
| Frontend | Under `/dashboard/debts` with a “cards” segment filter |

```text
User
  └── Debt (type=credit_card)
        ├── credit_cards extension (billing cycle, billed/unbilled, grace, min due)
        └── [NEW] statements + uploads   ← Phase 0 adds this
```

Phase 0 must extend this model — do **not** invent a parallel `/internal/creditcard` product domain that duplicates debt CRUD.

---

# Out of Scope

| Item | Tag |
|------|-----|
| Health Score | `OUT` |
| Statement Explainer | `OUT` |
| Utilization Coach | `OUT` |
| Payment Recommendations | `OUT` |
| Transaction Categorization | `OUT` |
| Spending Analytics | `OUT` |
| OCR / AI parsing | `OUT` |
| Email Integration | `OUT` |
| Multiple statement comparison | `OUT` |
| Enabling statement/accrual workers end-to-end (billing-day automation) | `OUT` for Phase 0 UI; workers already exist as code — leave as follow-up unless needed for parse persistence |

---

# High Level Flow

```text
User

↓

My Debts → Credit Card detail   [DONE — extend this surface]

↓

Upload Statement PDF            [NEW]

↓

File Storage                    [NEW]

↓

Parser                          [NEW]

↓

Normalized Statement            [NEW]

↓

Database (new tables)           [NEW]

↓

Parsed Statement View           [NEW]
```

---

# Backend

**Stack (actual):** `debtease-backend-go` — Goose migrations + sqlc + Chi handlers. No Prisma/Drizzle.

## Module Structure

Do **not** create a greenfield `/internal/creditcard/` product CRUD module. Fit Phase 0 into existing layout:

```text
debtease-backend-go/
├── cmd/main.go                          [UPDATE — register statement routes; optionally wire workers later]
├── database/
│   ├── schema/                          [NEW migrations for statements + uploads]
│   └── queries/                         [NEW sqlc queries; UPDATE credit_cards.sql if needed]
├── internal/
│   ├── database/                        [UPDATE — sqlc regen]
│   ├── handlers/
│   │   ├── debts.go                     [DONE — debt + CC create/update]
│   │   ├── payments.go                  [DONE — payments]
│   │   └── statements.go                [NEW — upload / list / get statement]
│   ├── models/
│   │   ├── debts.go                     [UPDATE — return nested credit_card; optional issuer/last4 fields]
│   │   └── statements.go                [NEW — request/response DTOs]
│   ├── service/
│   │   ├── payment.go                   [UPDATE — apply CC bucket updates on payment]
│   │   └── statement.go                 [NEW — upload + parse orchestration]
│   ├── parser/                          [NEW]
│   │   ├── parser.go
│   │   ├── detector.go
│   │   └── icici.go                     # or whichever issuer you use first
│   ├── storage/                         [NEW — object storage for PDFs]
│   ├── worker/
│   │   ├── credit_card_statement.go     [DONE as code — billing cycle; NOT started in main]
│   │   └── daily_accrual.go             [DONE as code — NOT started in main]
│   └── domain/debt/                     [DONE — revolving / instrument classification]
```

### Status vs original TDD folders

| Original proposal | Decision |
|-------------------|----------|
| `creditcard/domain/card.go` as separate entity | `UPDATE` — keep `debts` + `credit_cards`; add optional identity fields if needed |
| `creditcard/api` standalone routes | `UPDATE` — nest under debts or thin `/api/credit-cards` aliases that resolve `debt_id` |
| `parser/`, `storage/` | `NEW` |
| `repository/postgres.go` | Prefer existing sqlc pattern (`database/queries` + `internal/database`) — `NEW` queries, not a new repo package |

---

## Domain Model

### Credit Card (as debt extension) — mostly `DONE`

Current `credit_cards` columns (`DONE`):

```text
debt_id (PK/FK → debts.id)
billing_day
grace_period_days
min_payment_percent
last_statement_date
payment_due_date
billed_balance
unbilled_balance
in_grace_period
minimum_due
created_at / updated_at
```

Parent `debts` already holds (`DONE`): name, lender, outstanding, interest_rate, principal (used as credit limit on FE), due dates, obligation fields (`is_revolving`, `interest_model=revolving`, etc.).

#### Fields from original TDD — mapping

| Original TDD field | Status | Where it lives / what to do |
|--------------------|--------|-----------------------------|
| ID | `DONE` | `debts.id` |
| UserID | `DONE` | `debts.user_id` |
| Issuer | `UPDATE` | Use `debts.lender` today, **or** add `credit_cards.issuer` if lender is too generic |
| CardName | `DONE` | `debts.name` |
| Last4Digits | `NEW` | Add `credit_cards.last4` (nullable) — useful for statement matching |
| CreditLimit | `UPDATE` | FE uses `debts.principal`; prefer explicit `credit_cards.credit_limit` nullable, sync from statement parse |
| Currency | `NEW` (optional) | Default INR; add only if multi-currency needed in Phase 0 |
| CreatedAt | `DONE` | timestamps on debts / credit_cards |

---

### Statement — `NEW`

```go
CreditCardStatement

ID
DebtID                  // was CardID — use debt_id to match existing model
StatementPeriodStart
StatementPeriodEnd
StatementDate
DueDate
StatementAmount
MinimumDue
PreviousBalance
PaymentsReceived
NewBalance
CreditLimit
AvailableCredit
Source                  // MANUAL_PDF | GMAIL | SMS | API
UploadID
CreatedAt
```

No derived / intelligence fields in Phase 0.

---

### Statement Upload — `NEW`

```go
StatementUpload

ID
StatementID             // nullable until parse succeeds, or set after persist
DebtID
OriginalFilename
StoragePath
MimeType
Checksum
Status                  // uploaded | parsing | parsed | failed
ErrorMessage            // for failed
UploadedAt
```

---

# Storage — `NEW`

Use object storage (local disk for dev is fine if abstracted).

```text
credit-card-statements/
    {user_id}/
        {debt_id}/
            {upload_id}.pdf
```

Database stores metadata only.

---

# API

## Existing Debt / Card APIs — `DONE` (with gaps)

| Method | Route | Status | Notes |
|--------|-------|--------|-------|
| POST | `/api/debts` | `DONE` | Creates debt + `credit_cards` row when `type=credit_card` |
| GET | `/api/debts` | `DONE` / `UPDATE` | List works; nested `credit_card` often missing in response |
| GET | `/api/debts/{id}` | `DONE` / `UPDATE` | Same — join/load `GetCreditCardByDebtID` into `CreditCardResponse` |
| PATCH | `/api/debts/{id}` | `DONE` | Can update billing_day, grace, minimum_due |
| POST | `/api/debts/{id}/payments` | `DONE` / `UPDATE` | Records payment on debt; does **not** call `ApplyCreditCardPayment` |
| GET | `/api/debts/{id}/payments` | `DONE` | |
| DELETE | `/api/debts/{id}` | stub | Handler commented out — out of Phase 0 unless needed |

### Original TDD routes → DebtEase mapping

| Original | Phase 0 decision |
|----------|------------------|
| `POST /api/v1/credit-cards` | **Do not duplicate.** Use existing `POST /api/debts` with `type=credit_card`. Optional thin alias later. |
| `GET /api/v1/credit-cards` | Use `GET /api/debts` + client filter, or add `?type=credit_card`. |
| `GET /api/v1/credit-cards/:id` | Use `GET /api/debts/:id`. |

---

## Statement APIs — `NEW`

Prefer nesting under the existing debt resource:

### Upload Statement

```
POST /api/debts/{id}/statements
```

Multipart: `file`

Flow:

```text
Validate PDF
  → Store object
  → Parse
  → Persist statement + upload status
  → Optionally UPDATE credit_cards (minimum_due, dates, credit_limit) from parse
  → Return Parsed Statement
```

### List Statements

```
GET /api/debts/{id}/statements
```

### Statement Detail

```
GET /api/statements/{id}
```

Returns normalized parsed structure. Ownership check via debt → user.

---

# Parser Layer — `NEW`

```go
type StatementParser interface {
    CanParse(document) bool
    Parse(document) (*NormalizedStatement, error)
}
```

Issuer parsers (implement one first):

```text
ICICI   [NEW — start here if that's your card]
HDFC    [NEW — later]
Axis    [NEW — later]
SBI     [NEW — later]
```

---

# Parsing Pipeline — `NEW`

```text
PDF
  → Extract Text
  → Identify Issuer
  → Select Parser
  → Extract Fields
  → Validate
  → Normalized Statement
```

Only deterministic extraction. No AI (`OUT`).

---

# Parser Output — `NEW`

```json
{
  "issuer": "ICICI",
  "last4": "1234",
  "statement_date": "",
  "due_date": "",
  "statement_period_start": "",
  "statement_period_end": "",
  "statement_amount": 0,
  "minimum_due": 0,
  "previous_balance": 0,
  "payments_received": 0,
  "new_balance": 0,
  "credit_limit": 0,
  "available_credit": 0
}
```

After successful parse, service should (`UPDATE` existing card row):

* Set `credit_cards.minimum_due`, `last_statement_date`, `payment_due_date`
* Optionally set `credit_limit` / `last4` / `issuer` if columns added
* Optionally align `debts.outstanding_balance` with `new_balance` (product decision — document in PR)

---

# Validation — `DONE`

Reject or fail when:

* Not PDF
* Unable to identify issuer
* Required fields missing (`parse_incomplete` — partial data may still be saved)

**Password-protected PDFs are supported.** If encrypted and no password supplied → `password_required` (retry without re-upload).

Upload status:

```text
uploaded
parsing
parsed
failed
```

Failure codes: `password_required`, `password_invalid`, `issuer_unknown`, `parse_incomplete`, `invalid_file`, `internal_error`

API codes: `PDF_PASSWORD_REQUIRED`, `PDF_PASSWORD_INVALID`, `ISSUER_UNKNOWN`, `PARSE_INCOMPLETE`

---

# Database

## Existing tables

### `debts` — `DONE`

Core debt row including `type=credit_card`, balances, rates, obligation columns.

### `credit_cards` — `DONE` / `UPDATE`

```text
debt_id                 DONE
billing_day             DONE
grace_period_days       DONE
min_payment_percent     DONE
last_statement_date     DONE  (worker / statement path can populate)
payment_due_date        DONE
billed_balance          DONE  (UPDATE payment path to maintain)
unbilled_balance        DONE  (UPDATE payment + accrual path)
in_grace_period         DONE
minimum_due             DONE
---
last4                   NEW (recommended for Phase 0 matching)
issuer                  NEW or reuse debts.lender
credit_limit            NEW (recommended; stop overloading debts.principal)
```

### `payments_history` — `DONE`

Not changed for Phase 0 statement upload.

---

## New tables — `NEW`

### `credit_card_statements`

```text
id
debt_id                 -- FK → debts(id)  [was card_id]
statement_start
statement_end
statement_date
due_date
statement_amount
minimum_due
previous_balance
payments_received
new_balance
credit_limit
available_credit
source                  -- MANUAL_PDF | GMAIL | SMS | API
upload_id
created_at
```

### `statement_uploads`

```text
id
debt_id
statement_id            -- nullable until parsed
storage_path
original_filename
checksum
mime
status
error_message
uploaded_at
```

Goose migration + sqlc queries required.

---

# Backend — already implemented vs update vs new (summary)

| Area | Status | Detail |
|------|--------|--------|
| Create CC as debt + extension row | `DONE` | `HandleCreateDebt` + `CreateCreditCard` |
| List/get/update debts | `DONE` | |
| Nested `CreditCardResponse` on debt JSON | `UPDATE` | DTO exists; `toDebtResponse` does not load/join CC |
| Obligation classification (revolving) | `DONE` | `domain/debt` |
| Payment record on debt | `DONE` | |
| Apply payment to billed_balance / grace | `UPDATE` | sqlc `ApplyCreditCardPayment` unused from `PaymentService` |
| `UpdateCreditCardBalances` | `UPDATE` | Generated, unused |
| Statement cycle worker | `DONE` (code) | `worker/credit_card_statement.go` — **not started** in `main.go` |
| Daily accrual worker | `DONE` (code) | Same — not started |
| Statement PDF upload API | `NEW` | |
| Object storage | `NEW` | |
| Issuer detection + parsers | `NEW` | |
| `credit_card_statements` / `statement_uploads` | `NEW` | |
| Dedicated `/api/v1/credit-cards` CRUD | skip | Use debts API |

---

# Frontend

**Stack (actual):** `debtease-webapp` — Next.js App Router. Features under `src/features/`; no monorepo packages.

## Navigation — `DONE` / `UPDATE`

Current sidebar (`AppSidebar`):

```text
Dashboard
My Debts          ← credit cards live here (cards segment)
Payment
Tools / calculators
Profile / Settings
```

| Original TDD | Phase 0 decision |
|--------------|------------------|
| Dedicated **Credit Cards** nav item | Optional `UPDATE` — either add `/dashboard/credit-cards` that filters debts, **or** keep cards inside My Debts and add statement UX on card detail. Prefer extending debt detail first to avoid parallel IA. |

---

## Existing Credit Card UI — `DONE`

| Surface | Path | Status |
|---------|------|--------|
| Debts list + cards filter | `/dashboard/debts` | `DONE` |
| Credit card list item (utilization) | debts page | `DONE` |
| Card detail (min due, APR, util) | `/dashboard/debts/[id]` | `DONE` / `UPDATE` — add Statements section |
| Create card wizard | `/dashboard/debts/new` + `features/debts/add/*` | `DONE` |
| Edit card | `/dashboard/debts/[id]/edit` | `DONE` / `UPDATE` — last4, grace, credit limit |
| Record payment | payments + detail | `DONE` |
| API types `DebtEmbeddedCreditCard` | `src/lib/api.ts` | `DONE` / `UPDATE` — unused fields in UI |
| Calculators | `features/calculator` | intentionally **skip** CCs — leave as-is for Phase 0 (`OUT`) |

---

## Credit Cards Page (original empty state)

If keeping cards inside My Debts, empty state already exists for zero debts. For zero **cards**, the cards segment empty copy can be `UPDATE`d:

```text
No Credit Cards Yet

Upload your first statement
to get started.

[ Upload Statement ]   ← NEW CTA → pick/create card then upload
```

If card exists (already roughly `DONE` as list item):

```text
{debt.name}            e.g. ICICI Platinum
•••• {last4}           NEW field when available
Statements
{count}                NEW once statements exist
```

---

# Upload Flow — `NEW`

```text
Credit Card detail
  → Upload PDF
  → Uploading
  → Parsing
  → Completed → Parsed Statement Screen
```

---

# Frontend Folder Structure

Align with existing `features/debts` (do **not** invent a disconnected top-level product):

```text
debtease-webapp/src/
├── app/(app)/dashboard/
│   ├── debts/
│   │   ├── page.tsx                    DONE
│   │   ├── new/page.tsx                DONE
│   │   └── [id]/
│   │       ├── page.tsx                UPDATE — statements section + upload entry
│   │       ├── edit/page.tsx           DONE / UPDATE fields
│   │       └── statements/
│   │           ├── page.tsx            NEW — list statements
│   │           └── [statementId]/
│   │               └── page.tsx        NEW — parsed statement view
│   └── credit-cards/                   NEW optional alias route → filter debts type=credit_card
├── features/
│   ├── debts/                          DONE — add/edit flows
│   └── credit-card/                    NEW — statement UX colocated
│       ├── components/
│       │   ├── StatementUpload.tsx     NEW — drag & drop
│       │   ├── StatementCard.tsx       NEW — list row
│       │   ├── ParsedStatement.tsx     NEW — structured sections
│       │   └── UploadProgress.tsx      NEW
│       ├── hooks/                      NEW (optional; pages currently call api.ts directly)
│       └── types.ts                    NEW
└── lib/api.ts                          UPDATE — statement client functions
```

Original TDD `features/credit-card/pages|CardList` — prefer reusing debts list (`DONE`) rather than duplicating card CRUD UI.

---

# Upload Component — `NEW`

Drag & Drop:

```text
Drop Statement PDF
or
Browse
```

Validation:

```text
PDF only
Max 20 MB
```

---

# Parsing Progress — `NEW`

```text
Uploading...
Parsing...
Extracting fields...
Done
```

---

# Parsed Statement Screen — `NEW`

Show extracted data (not the PDF as primary UI).

### Section — Statement

```text
Statement Date
Due Date
Statement Amount
Minimum Due
```

### Section — Credit

```text
Credit Limit
Available Credit
```

### Section — Account

```text
Issuer
Card Ending (last4)
```

### Footer

```text
Original PDF → Download
```

---

# Error States — `DONE`

| Case | Copy |
|------|------|
| Unknown issuer | We couldn't identify this statement. |
| Missing fields | Statement uploaded, but some fields could not be extracted. |
| Password required | Enter your PDF password to continue parsing. |
| Wrong password | Incorrect PDF password. Try again. |

---

# Frontend — already implemented vs update vs new (summary)

| Area | Status | Detail |
|------|--------|--------|
| CC as debt type in create/edit/list/detail | `DONE` | |
| Cards segment + utilization UI | `DONE` | uses principal as limit |
| Payment against card (min due) | `DONE` | |
| Grace period UI | `UPDATE` | hardcoded `20` on create; not editable |
| Show billed / unbilled / in_grace / last_statement | `UPDATE` | typed in `api.ts`, not rendered |
| last4 / statement count on list | `DONE` / `UPDATE` | last4 from parse; statement count on list page optional |
| Dedicated Credit Cards nav | optional — not added | statements via debt detail |
| Statement upload UI | `DONE` | |
| Parsing progress UI | `DONE` | |
| Parsed statement page | `DONE` | |
| Statement history browse | `DONE` | |
| API client for statements | `DONE` | |
| Calculator support for revolving | `OUT` | keep skip banner |

---

# Acceptance Criteria

### Backend

| Criterion | Status target |
|-----------|----------------|
| Credit card create/list/get via debts API | `DONE` |
| PDF upload endpoint accepts and stores statement files | `DONE` |
| Issuer detection for ICICI Rubyx | `DONE` |
| Parser extracts and persists core statement fields | `DONE` |
| Statement retrieval APIs return normalized data | `DONE` |
| Parser failures are deterministic with clear statuses | `DONE` |
| Password-protected PDF upload + retry | `DONE` |
| Payment updates CC billed/grace buckets | `UPDATE` pending |

### Frontend

| Criterion | Status target |
|-----------|----------------|
| Users can find their credit cards | `DONE` (My Debts → cards) |
| Upload statement PDF from card context | `DONE` |
| Upload / parsing progress visible | `DONE` |
| Parsed statement shown in structured sections | `DONE` |
| Browse previously uploaded statements | `DONE` |
| Empty / loading / error states for statements | `DONE` |
| Optional dedicated Credit Cards nav | nice-to-have |

---

## Design decision (keep)

Even though this phase only supports **PDF uploads**, introduce `source` on every statement:

```text
MANUAL_PDF
GMAIL
SMS
API
```

Today every statement is `MANUAL_PDF`. Later ingestion channels change; the normalized statement model stays the same — consistent with DebtEase’s event-driven / recomputable direction.

---

## Suggested implementation order

1. **`UPDATE`** — Return nested `credit_card` on debt GET/LIST (unblocks honest FE).
2. **`NEW`** — Migrations: `statement_uploads`, `credit_card_statements`; optional `last4` / `credit_limit` on `credit_cards`.
3. **`NEW`** — Storage adapter + upload handler + sqlc.
4. **`NEW`** — One issuer parser + detector + service orchestration.
5. **`NEW`** — FE upload + progress + parsed view on debt detail / statements routes.
6. **`UPDATE`** — On successful parse, write `minimum_due` / dates / limit onto `credit_cards` (+ optional outstanding sync).
7. **`UPDATE` (recommended)** — Wire `ApplyCreditCardPayment` in `PaymentService` so billed/grace stay consistent with statements.

---

## Explicit non-goals for folder layout

| Do not | Do instead |
|--------|------------|
| Standalone card CRUD under `/api/v1/credit-cards` | Extend `/api/debts` |
| New `features/credit-card` create/edit that duplicates debt forms | Keep `features/debts/add|edit` |
| Replace `credit_cards` extension with a new cards table | Add statement tables keyed by `debt_id` |
| Build OCR / AI / Gmail in Phase 0 | Deterministic PDF text parse only |

---

## Implementation status (Jul 2026)

| Area | Status |
|------|--------|
| DB: `statement_uploads`, `credit_card_statements`, `credit_cards.last4/credit_limit/issuer` | `DONE` |
| Storage: local FS via `STATEMENT_STORAGE_PATH` | `DONE` |
| Parser registry + ICICI Rubyx (consolidated dual-network) | `DONE` |
| Password-protected PDF upload + retry parse | `DONE` |
| APIs: upload, list, get, download, retry parse | `DONE` |
| Nested `credit_card` on debt GET/LIST | `DONE` |
| FE: statements on debt detail, upload, list, parsed view | `DONE` |
| HDFC / Axis / SBI parsers | `NEW` — add `issuers/{bank}/` + registry line |
| Payment bucket sync (`ApplyCreditCardPayment`) | `UPDATE` pending |
| Statement/accrual workers enabled in `main.go` | `OUT` follow-up |
