# Implementation Plan: AI-Native Procurement Portal

**Branch**: `claude/ai-procurement-portal-K0Yqf` · **Date**: 2026-05-14 ·
**Spec**: [spec.md](./spec.md)

**Input**: Feature specification from
`specs/001-ai-procurement-portal/spec.md`

## Summary

A multi-tenant SaaS that runs the end-to-end procure-to-pay loop for
Indian interiors / construction firms, with vendors and site staff
operating entirely on WhatsApp and internal users on a Progressive Web
App. Three principles drive the technical approach: vendor experience
lives on WhatsApp Cloud API (direct, not via a BSP); Indian compliance
(GST, IRN, e-way, TDS, MSME 43B(h), DPDPA) is enforced as workflow
gates; AI augments coordinators with agents that draft, recommend, and
follow up but never spend money without human approval.

## Technical Context

**Language / Version**: Python 3.12 (backend, workers, agents);
TypeScript 5.5 with Node.js 22 LTS (frontend, BFF where needed).

**Primary Dependencies**:
- Backend: FastAPI, SQLAlchemy 2.x, Pydantic v2, Alembic, asyncpg.
- Workers: Celery with Redis broker for short jobs; ARQ for async-native
  long jobs.
- AI / agents: official Anthropic Python SDK (with prompt caching), thin
  hand-written agent loop (no framework lock-in in v1); `pgvector` for
  retrieval.
- Frontend: Next.js 15 (App Router), React 19, TanStack Query, Tailwind,
  shadcn/ui, Zod, react-hook-form.
- Document generation: WeasyPrint for PO PDFs; ReportLab as fallback.
- Auth: OIDC (Google Workspace + WorkOS for SSO and SCIM); custom
  vendor "identity" through WhatsApp phone number.

**Storage**: PostgreSQL 16 (managed) with row-level security and
`pgvector`; Redis (managed) for cache / window-tracker / queues /
idempotency; S3-compatible object storage with tenant-prefixed
encryption.

**Testing**: pytest (backend) with `pytest-asyncio` and contract tests
generated from the OpenAPI; Playwright (E2E for the web app); Vitest
(unit for the frontend); Locust (load).

**Target Platform**: Web (Progressive Web App for internal users);
WhatsApp Business Cloud API for vendor and site-staff personas. AWS
`ap-south-1` primary, `ap-south-2` warm DR.

**Project Type**: Multi-tenant web-service + web-app monorepo.

**Performance Goals**:
- Webhook `200 OK` < 5 s, p99.
- Dashboard initial paint < 2 s on a mid-range Indian mobile (~3 G class).
- BOQ-to-PO reconciliation refresh < 5 s on 10 000 BOQ lines.
- Quote-comparison view load < 3 s on 20-line / 5-vendor RFQ.
- Per-tenant LLM marginal cost < ₹2 500 / month at the pilot scale.

**Constraints**:
- Indian-tenant data MUST remain in India.
- One Meta phone number per tenant; no multiplexing.
- Hard money-path Test-First gate (Constitution VII).
- Audit-log retention 7+ years per Constitution IV.

**Scale / Scope**:
- Year-1 ceiling: 100 tenants, average 400 POs / month each (~40 K POs /
  month aggregate).
- Per-tenant WhatsApp volume: ~20 K messages / month average.
- Vendor base aggregate: ~10 K active vendors year-1.
- Audit-log writes: ~5 M rows / month aggregate at year-1 ceiling.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1
design.*

| Principle                                  | Status   | Evidence                                                                                                          |
| ------------------------------------------ | -------- | ----------------------------------------------------------------------------------------------------------------- |
| I. Multi-Tenant by Design (NON-NEGOTIABLE) | ✅ Pass   | RLS on every tenant-scoped table; `app.current_tenant` derived from JWT; tenant-prefixed object storage; one Meta phone per tenant. |
| II. WhatsApp-First Engagement              | ✅ Pass   | Every persona that touches a vendor or site uses WhatsApp; portal is internal-only; PO acknowledgement, MD approval, GRN entry all have WhatsApp surfaces specified. |
| III. Indian Compliance as Code             | ✅ Pass   | GSTIN validation + status job; IRN generation in spec; e-way Part A at issuance; TDS section per vendor / category; MSME 43B(h) clock; DPDPA consent gate. |
| IV. Auditability (NON-NEGOTIABLE)          | ✅ Pass   | `audit_log_entry` is append-only with actor + channel + correlation; agent actions distinguishable; partitioned & retained per Constitution. |
| V. Human-in-the-Loop for Spend             | ✅ Pass   | Approval rule mandatory above tenant threshold; agents draft, never send POs / debit notes / payments without approval. Default autonomy ceiling: lowest. |
| VI. Configurable, Not Custom               | ✅ Pass   | Categories, approval rules, agent autonomy, templates, branding, integrations all `tenant_setting`; new verticals ship as preset bundles. |
| VII. Test-First for Money Paths (NON-NEGOTIABLE) | ✅ Pass | Test plan in `tasks.md` writes the three-way match, TDS, BOQ-variance, MSME-clock, and debit-note tests before implementation. |

No violations to record in `Complexity Tracking`.

## Project Structure

### Documentation (this feature)

```text
specs/001-ai-procurement-portal/
├── plan.md              # this file (/speckit-plan output)
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/           # Phase 1 output
│   ├── api-overview.md
│   └── whatsapp-webhook.md
├── checklists/
│   └── requirements.md
└── tasks.md             # Phase 2 output (/speckit-tasks)
```

### Source Code (repository root)

```text
backend/
├── src/
│   ├── api/             # FastAPI routers (one file per resource)
│   ├── models/          # SQLAlchemy 2.x models, one file per aggregate
│   ├── schemas/         # Pydantic v2 request / response models
│   ├── services/        # Domain services; pure business logic
│   ├── agents/          # Followup, quote-intel, negotiation-prep
│   ├── integrations/    # whatsapp/, gstn/, irp/, bank/, ocr/
│   ├── workers/         # Celery + ARQ jobs
│   ├── compliance/      # gst, tds, msme, dpdpa modules
│   ├── audit/           # Append-only audit-log writer
│   ├── tenancy/         # RLS session context, tenant resolution
│   └── main.py
├── migrations/          # Alembic
├── tests/
│   ├── contract/        # OpenAPI-derived contract tests
│   ├── integration/     # Per-user-story integration tests
│   ├── money/           # ⚠️ Test-First per Constitution VII
│   └── unit/

frontend/
├── src/
│   ├── app/             # Next.js App Router routes
│   ├── components/      # shadcn/ui + domain components
│   ├── features/        # Vertical slices: boq, rfq, po, grn, invoice, payment, dashboards
│   ├── lib/             # API client, hooks, utilities
│   └── styles/

packages/
├── shared/              # TypeScript types generated from OpenAPI
└── ui/                  # Branded design tokens, reusable primitives

infra/
├── terraform/           # AWS modules
├── docker/
└── runbooks/

.specify/                # Spec Kit toolchain
specs/                   # All feature specs
```

**Structure Decision**: Monorepo with `backend/` (FastAPI + workers +
agents under one Python project), `frontend/` (Next.js PWA), and
`packages/` for shared TypeScript types generated from OpenAPI. Workers
and agents share the backend's domain modules so business logic is
written once. The split between web and worker tiers is at the
deployment level (separate processes, separate scaling), not the code
level.

## Complexity Tracking

No constitutional violations require justification. This table remains
empty for v1 and is the first artefact to inspect if any later PR
proposes deviation from the seven principles.

| Violation | Why Needed | Simpler Alternative Rejected Because |
| --------- | ---------- | ------------------------------------ |
| —         | —          | —                                    |
