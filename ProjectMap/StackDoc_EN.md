

# StackDoc.md

# ClearLedger — Technical Stack Document

## 1. Product Architecture Overview

ClearLedger is built as a modern AI-assisted micro-SaaS focused on:
- document ingestion
- structured extraction
- validation
- export workflows

The architecture prioritizes:
- rapid iteration
- low infrastructure overhead
- fast MVP deployment
- scalability after validation

---

## 2. Frontend Stack

### Core Framework

- Next.js

Reason:
- modern React ecosystem
- fast deployment
- SSR support
- excellent Vercel integration
- strong developer experience

---

### UI Library

- React
- TailwindCSS
- shadcn/ui

Reason:
- rapid UI iteration
- clean modern interfaces
- component consistency
- scalable design system

---

### Animation

- Framer Motion

Usage:
- upload transitions
- processing states
- subtle interface feedback

---

## 3. Backend Stack

### API Layer

Option A:
- Next.js API routes

Option B:
- Python microservice for processing pipeline

Recommended:
- hybrid approach

Reason:
- frontend simplicity
- Python flexibility for document processing and AI tooling

---

## 4. AI & Extraction Stack

### OCR

Potential providers:
- OCR.space
- Google Vision API
- Tesseract
- AWS Textract

Final Selection:

[ TO BE FILLED ]

---

### LLM Layer

Potential providers:
- OpenAI
- Anthropic
- Groq

Purpose:
- semi-structured extraction
- transaction normalization
- semantic cleanup
- merchant formatting

Important:
LLM is NOT the source of truth.
Validation layer remains deterministic.

Final Selection:

[ TO BE FILLED ]

---

## 5. Validation Engine

Purpose:
- ensure trust in extracted data
- reduce manual review time

Validation includes:
- duplicate detection
- missing rows
- invalid amounts
- total mismatch
- broken dates
- formatting inconsistencies

Implementation:
- deterministic rule engine
- math consistency checks
- schema validation

---

## 6. Database

Recommended:
- Supabase

Reason:
- rapid MVP setup
- auth included
- PostgreSQL
- file storage support
- scalable enough for MVP stage

Alternative:
- Neon
- Firebase

---

## 7. File Storage

Recommended:
- Supabase Storage

Rules:
- temporary storage
- auto-delete after processing
- secure signed URLs

---

## 8. Authentication

Recommended:
- Supabase Auth

Features:
- email login
- OAuth optional
- password reset

---

## 9. Payments

### Payment Provider

Recommended:
- Stripe

Reason:
- global SaaS standard
- subscriptions
- usage billing
- invoices
- webhooks
- scalable infrastructure

Potential Future Additions:
- LemonSqueezy
- Paddle

---

## 10. Hosting & Deployment

### Frontend Hosting

Recommended:
- Vercel

Reason:
- seamless Next.js deployment
- edge support
- easy CI/CD

---

### Backend Hosting

Potential:
- Railway
- Render
- Fly.io
- Supabase Edge Functions

Final Selection:

[ TO BE FILLED ]

---

## 11. Export Formats

MVP:
- CSV
- XLSX

Future:
- QBO
- OFX
- QIF
- Xero-ready templates

---

## 12. Security & Compliance

Important:
Financial data requires strong handling practices.

MVP Requirements:
- HTTPS only
- temporary file storage
- secure uploads
- no permanent storage unless necessary
- encrypted environment variables

Future Considerations:
- audit logs
- SOC2 readiness
- GDPR compliance
- regional storage rules

---

## 13. Scaling Strategy

### MVP Stage

Goal:
- validate demand
- acquire first paying users
- optimize extraction quality

Infrastructure priority:
- speed over perfection

---

### Growth Stage

Potential additions:
- queue workers
- async processing
- multi-region storage
- GPU extraction workers
- enterprise validation rules

---

## 14. Recommended MVP Build Order

### Phase 1

- upload UI
- PDF ingestion
- extraction pipeline
- CSV export

---

### Phase 2

- validation engine
- confidence scoring
- review screen

---

### Phase 3

- accounts
- payments
- dashboard history

---

### Phase 4

- integrations
- automation
- multi-file batch processing

---

## 15. Engineering Principles

### Core Principle

Do NOT optimize for scale before product validation.

Optimize for:
- reliability
- trust
- fast iteration
- visible value

---

## 16. Anti-Goals

Do NOT build:
- giant ERP systems
- universal accounting suite
- enterprise workflow platform
- over-engineered AI agent system
- multi-year architecture from day one

The first goal is:
> reliable transformation of messy financial data into trusted structured output.

