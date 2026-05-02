# ClearLedger — Technical Specification

## 1. Product Overview

ClearLedger is a micro-SaaS that transforms messy bank statements (PDF/CSV) into clean, accountant-ready spreadsheets.

The system extracts, normalizes, validates, and exports financial transaction data with a confidence layer that reduces manual verification work.

Target users:
- Bookkeepers
- Small business owners
- Freelancers
- Accounting agencies

---

## 2. Core Problem

Users spend hours manually:
- cleaning bank statement formats
- fixing inconsistent transaction data
- validating totals
- preparing files for accounting tools (QuickBooks, Xero, Excel)

Existing tools either:
- require manual configuration
- lack trust/validation
- or still require heavy review

---

## 3. Ugly MVP Scope (v0)

### 3.1 Core Flow

1. User uploads:
   - PDF bank statement OR CSV file

2. System processes file:
   - extracts transactions
   - normalizes structure
   - converts into standard schema

3. System runs validation:
   - total balance checks
   - duplicate detection
   - missing row detection
   - inconsistent formatting detection

4. Output:
   - clean CSV export
   - Excel export

5. Review screen:
   - only problematic rows highlighted
   - user can accept/export result

---

## 4. MVP Features (ONLY WHAT IS REQUIRED)

### Must Have:
- File upload (PDF/CSV)
- Transaction extraction pipeline
- Basic normalization:
  - date formatting
  - amount parsing
  - debit/credit separation
- Validation engine:
  - sum consistency check
  - missing values detection
- Export to CSV
- Simple UI (upload → process → download)

### Must NOT Have:
- multi-user system
- subscriptions
- dashboards
- analytics
- AI agents orchestration
- bank integrations (Plaid etc.)
- categories/AI classification

---

## 5. Validation Layer (Key Differentiator)

Each transaction is assigned:

- status:
  - SAFE
  - WARNING
  - NEEDS REVIEW

Checks include:
- total mismatch
- malformed amounts
- broken dates
- duplicate rows
- inconsistent currency formatting

Goal: increase trust, not just extraction.

---

## 6. Tech Architecture (Suggested)

Frontend:
- Next.js

Backend:
- Node.js API routes OR Python microservice

Processing:
- LLM extraction (structured JSON output)
- optional OCR (for PDF images)

Validation:
- deterministic rules engine (no AI dependency)

Storage:
- Supabase or simple DB (optional for MVP)

File handling:
- temporary storage only (auto-delete)

---

## 7. UX Flow (MVP)

Upload → Processing screen → Review flagged rows → Download CSV

No onboarding complexity.

---

## 8. Next Stage Features (Post-MVP)

### Phase 2 — Trust & Automation
- Confidence scoring per transaction
- Side-by-side diff view (original vs cleaned)
- Smart correction suggestions
- Batch upload (50+ files)

### Phase 3 — AI Assistant Layer
- “Explain this transaction” AI helper
- Auto-detection of merchant categories
- Pattern detection across months

### Phase 4 — Integrations
- QuickBooks export format validation
- Xero direct export templates
- Google Sheets sync

### Phase 5 — Agent Mode (Optional Future)
- “Upload folder → fully processed ledger”
- autonomous cleaning pipeline
- scheduled monthly processing

---

## 9. Success Criteria (MVP)

MVP is successful if:
- user uploads file without confusion
- output is usable without manual reformatting
- user trusts at least 80–90% of output
- at least 5–10 users are willing to repeat usage

---

## 10. Key Principle

This is NOT an AI product.

This is:
> a reliability layer for financial data transformation

AI is only used as a helper, not as the source of truth.s