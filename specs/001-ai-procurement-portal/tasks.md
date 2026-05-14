---
description: "Task list for the AI-Native Procurement Portal"
---

# Tasks: AI-Native Procurement Portal

**Input**: Design documents in `/specs/001-ai-procurement-portal/`

**Prerequisites**: `plan.md` (required), `spec.md` (required), `research.md`,
`data-model.md`, `contracts/`

**Tests**: Test-First is **MANDATORY** for money-path tasks (see Constitution
principle VII). Non-money paths follow the standard quality bar (lint, types,
unit / integration tests written during or after implementation).

**Organization**: tasks are grouped by user story for independent shipping.

## Format

`[ID] [P?] [Story] Description`

- **[P]**: independent of other `[P]` siblings in the same phase; safe to run
  in parallel.
- **[Story]**: maps the task to its user story (US1–US10) for traceability.
- File paths in descriptions are the concrete deliverable.

## Path conventions

- Backend: `backend/src/...`, tests under `backend/tests/...`.
- Frontend: `frontend/src/...`, tests under `frontend/tests/...`.
- Shared types: `packages/shared/...`.
- Infrastructure: `infra/terraform/...`.

---

## Phase 1 · Setup (shared infrastructure)

- [ ] T001 Initialise monorepo layout: top-level `backend/`, `frontend/`,
      `packages/shared`, `infra/`. Add root `package.json`, `pnpm-workspace.yaml`,
      `Makefile`, and `README.md`.
- [ ] T002 [P] Bootstrap `backend/`: `pyproject.toml`, `uv.lock`, FastAPI app
      shell in `backend/src/main.py`, Pydantic v2 settings in
      `backend/src/config.py`.
- [ ] T003 [P] Bootstrap `frontend/`: Next.js 15 App Router, Tailwind,
      shadcn/ui, TanStack Query, Zod, react-hook-form.
- [ ] T004 [P] Bootstrap `packages/shared`: TypeScript build config + OpenAPI
      type generation script.
- [ ] T005 [P] Configure linting / formatting: `ruff`, `black`, `mypy` for
      Python; `eslint`, `prettier`, `tsc --noEmit` for TypeScript. Add
      `.editorconfig`.
- [ ] T006 [P] CI in `.github/workflows/ci.yml`: lint, type-check, unit tests,
      build for both backend and frontend on push and PR.
- [ ] T007 [P] Dev environment: `docker-compose.yml` with Postgres 16
      (`pgvector` extension), Redis 7, MinIO. `.env.template` documents every
      variable.
- [ ] T008 [P] Pre-commit hooks: `pre-commit` config running ruff + black on
      changed Python and prettier on changed TS.
- [ ] T009 [P] Infrastructure skeleton in `infra/terraform/`: AWS provider
      pinned to `ap-south-1`, S3 backend, modules folder, README.

---

## Phase 2 · Foundational (blocks all user stories)

**⚠️ CRITICAL**: nothing in Phase 3+ may start until this phase is done.

- [ ] T010 Define core multi-tenant Postgres schema and Alembic migration:
      `tenant`, `user`, `role`, `user_role`, `permission_grant`,
      `tenant_setting`. Enable `pgcrypto`, `pgvector`, and `ltree` extensions.
      Backend: `backend/migrations/0001_core_tenancy.py`.
- [ ] T011 Implement row-level security (RLS) policies on every tenant-scoped
      table; session variable `app.current_tenant` set on every connection in
      `backend/src/tenancy/session.py`.
- [ ] T012 [P] OIDC authentication scaffold (Google Workspace + WorkOS) issuing
      platform JWT in `backend/src/auth/`. MFA enforcement helpers.
- [ ] T013 [P] Tenant-resolution middleware that derives `tenant_id` from JWT
      and binds `app.current_tenant` per request: `backend/src/api/middleware/tenancy.py`.
- [ ] T014 Append-only `audit_log_entry` table + partitioning by month;
      Postgres role for inserts only (no UPDATE / DELETE) in migration
      `backend/migrations/0002_audit_log.py`.
- [ ] T015 Audit writer service in `backend/src/audit/writer.py` with a
      typed `record(event, before, after, channel, correlation_id)` API.
- [ ] T016 [P] Tenant-prefixed S3 client + per-tenant KMS-encrypted blob
      helper in `backend/src/storage/objects.py`.
- [ ] T017 [P] Redis client + helpers: idempotency dedup, conversation-window
      tracker, simple distributed locks. `backend/src/cache/redis.py`.
- [ ] T018 [P] Worker bootstrap: Celery (short jobs) and ARQ (long jobs) with
      shared task registration in `backend/src/workers/`.
- [ ] T019 [P] Anthropic SDK client wrapper with mandatory `cache_control`
      breakpoints, token-budget guardrails, and per-tenant spend metering in
      `backend/src/integrations/anthropic/client.py`.
- [ ] T020 [P] Meta WhatsApp Cloud API client (send, template management,
      media download) with embedded-signup helpers in
      `backend/src/integrations/whatsapp/`.
- [ ] T021 [P] OpenAPI generation pipeline: FastAPI emits `backend/openapi.yaml`;
      `packages/shared/` regenerates TypeScript types on every commit.
- [ ] T022 [P] Problem-Details error model and global exception handler in
      `backend/src/api/errors.py`.
- [ ] T023 [P] Idempotency-Key middleware (Redis-backed 24-hour ledger) in
      `backend/src/api/middleware/idempotency.py`.
- [ ] T024 [P] Structured JSON logging + OpenTelemetry tracing scaffolds in
      `backend/src/obs/`.
- [ ] T025 [P] Frontend auth flow (sign-in with Google Workspace via
      WorkOS), protected layout, and session refresh in `frontend/src/app/(auth)/`.
- [ ] T026 [P] Frontend API client generated from OpenAPI + TanStack Query
      hooks scaffold in `frontend/src/lib/api/`.
- [ ] T027 [P] Test infrastructure: pytest + `pytest-asyncio` config and
      shared fixtures (`backend/tests/conftest.py`); Playwright config and
      example E2E (`frontend/tests/e2e/`); Vitest config (`frontend/tests/unit/`).
- [ ] T028 Money-path test directory `backend/tests/money/` with a `pytest`
      marker `money` and a CI job that gates merges on green money-path tests.

**Checkpoint**: Phase 2 is complete when a fresh tenant can be created,
authenticated, and produce a single audit-log entry — verified end-to-end.

---

## Phase 3 · User Story 1 — End-to-end procure-to-pay (Priority: P1) 🎯 MVP

**Goal**: A coordinator can drive a real PO from BOQ ingestion through to
payment, with vendors on WhatsApp and finance on the portal, and reconstruct
the full history from the audit log.

**Independent Test**: `quickstart.md` steps 1–13 pass end-to-end on a fresh
test tenant.

### Money-path tests (Test-First per Constitution VII)

- [ ] T030 [P] [US1] Three-way match with configurable tolerance in
      `backend/tests/money/test_three_way_match.py`.
- [ ] T031 [P] [US1] TDS computation across sections (194C / 194J / 194Q,
      threshold and rate edge cases) in `backend/tests/money/test_tds.py`.
- [ ] T032 [P] [US1] PO totals with CGST + SGST vs. IGST decision logic and
      rounding rules in `backend/tests/money/test_po_totals.py`.
- [ ] T033 [P] [US1] BOQ ↔ PO reconciliation roll-up and variance per line in
      `backend/tests/money/test_boq_variance.py`.
- [ ] T034 [P] [US1] Payment schedule with MSME 43B(h) cap and explicit
      override in `backend/tests/money/test_msme_43bh.py`.
- [ ] T035 [P] [US1] Quickstart integration test covering steps 1–13 in
      `backend/tests/integration/test_us1_quickstart.py`.

### Non-money tests (optional, can follow implementation)

- [ ] T036 [P] [US1] Contract tests generated from `contracts/api-overview.md`
      for every US1 endpoint in `backend/tests/contract/test_us1_endpoints.py`.

### Models

- [ ] T040 [P] [US1] `vendor`, `vendor_contact`, `consent_record` SQLAlchemy
      models + Alembic migration in `backend/src/models/vendor.py`.
- [ ] T041 [P] [US1] `material` model with `pgvector` embedding column in
      `backend/src/models/material.py`.
- [ ] T042 [P] [US1] `project`, `project_node`, `boq`, `boq_line` models in
      `backend/src/models/project.py` and `backend/src/models/boq.py`.
- [ ] T043 [P] [US1] `rfq`, `rfq_line`, `rfq_vendor`, `quotation`,
      `quotation_line`, `negotiation_round` models in
      `backend/src/models/rfq.py`.
- [ ] T044 [P] [US1] `approval_rule`, `approval_request`, `approval_step`
      models in `backend/src/models/approval.py`.
- [ ] T045 [P] [US1] `purchase_order`, `po_line` models in
      `backend/src/models/po.py`.
- [ ] T046 [P] [US1] `grn`, `grn_line` models in `backend/src/models/grn.py`.
- [ ] T047 [P] [US1] `invoice`, `invoice_line`, `invoice_po_link`,
      `debit_note`, `credit_note` models in `backend/src/models/invoice.py`.
- [ ] T048 [P] [US1] `payment_schedule`, `payment_batch`, `payment_entry`
      models in `backend/src/models/payment.py`.
- [ ] T049 [P] [US1] `whatsapp_phone_number`, `whatsapp_template`,
      `whatsapp_conversation`, `whatsapp_message` models in
      `backend/src/models/whatsapp.py`.

### Compliance, services & integrations

- [ ] T050 [US1] GSTIN format + status service (live + nightly refresh) in
      `backend/src/compliance/gst.py`.
- [ ] T051 [US1] DPDPA consent gate in `backend/src/compliance/dpdpa.py`,
      hooked into every outbound message send.
- [ ] T052 [US1] BOQ ingestion service: Excel parser + Claude-vision parser
      for PDF, with confidence scoring and confirmation step. Backend
      `backend/src/services/boq_ingest.py`. Worker job in
      `backend/src/workers/boq_ingest_job.py`.
- [ ] T053 [US1] RFQ broadcast service: WhatsApp template send + email
      fallback + per-vendor delivery tracking in
      `backend/src/services/rfq_broadcast.py`.
- [ ] T054 [US1] Inbound message → quotation extraction service using Claude
      vision/text with caching, with manual-fallback queue for
      low-confidence rows in `backend/src/services/quote_extract.py`.
- [ ] T055 [US1] Quote comparison view: landed cost + winner highlight in
      `backend/src/services/quote_compare.py`.
- [ ] T056 [US1] Approval orchestration: rule resolution, step routing,
      WhatsApp / web / email channels, delegation, timeout escalation worker
      in `backend/src/services/approval.py` and
      `backend/src/workers/approval_escalation.py`.
- [ ] T057 [US1] PO total calculation with CGST/SGST/IGST, TDS, and
      MSME-vendor snapshot in `backend/src/services/po_totals.py`.
- [ ] T058 [US1] PO PDF generation (branded template) via WeasyPrint in
      `backend/src/services/po_pdf.py`.
- [ ] T059 [US1] PO issuance service enforcing all guards (GSTIN, consent,
      approval, variance, idempotency) in `backend/src/services/po_issue.py`.
- [ ] T060 [US1] GRN capture service (web + WhatsApp) with photo persistence
      and short-supply flagging in `backend/src/services/grn.py`.
- [ ] T061 [US1] Invoice ingestion + extraction (PDF / image) with IRN parse
      in `backend/src/services/invoice_ingest.py`.
- [ ] T062 [US1] Three-way match service consuming PO + GRN + Invoice in
      `backend/src/services/three_way_match.py`.
- [ ] T063 [US1] TDS computation service in `backend/src/compliance/tds.py`.
- [ ] T064 [US1] Payment scheduling service with MSME 43B(h) cap + override
      ledger in `backend/src/services/payment_schedule.py`.
- [ ] T065 [US1] Bank batch file generator (configurable per-tenant bank
      format) in `backend/src/integrations/bank/`.
- [ ] T066 [US1] UTR capture webhook handler in
      `backend/src/api/webhooks/bank.py`.
- [ ] T067 [US1] WhatsApp template registry & auto-submission of standard
      procurement template pack on tenant onboarding in
      `backend/src/integrations/whatsapp/templates.py`.
- [ ] T068 [US1] Conversation-window tracker in
      `backend/src/integrations/whatsapp/window.py` (Redis-backed).
- [ ] T069 [US1] Inbound webhook handler with HMAC verify, idempotency,
      tenant routing, < 5 s ack in `backend/src/api/webhooks/whatsapp.py`.
- [ ] T070 [US1] Media downloader synchronous on webhook (5-minute TTL),
      tenant-prefixed S3 in `backend/src/integrations/whatsapp/media.py`.
- [ ] T071 [US1] Cross-service audit-log wiring: every US1 state change
      writes via `audit/writer.py`. Verified by `backend/tests/audit/`
      assertions.

### API endpoints

- [ ] T080 [US1] Tenant + user + role endpoints in
      `backend/src/api/routes/tenants.py`, `users.py`, `roles.py`.
- [ ] T081 [US1] Vendor endpoints + GSTIN validation in
      `backend/src/api/routes/vendors.py`.
- [ ] T082 [US1] Material + bulk-import endpoints in
      `backend/src/api/routes/materials.py`.
- [ ] T083 [US1] Project + project-node endpoints in
      `backend/src/api/routes/projects.py`.
- [ ] T084 [US1] BOQ import / confirm / list endpoints in
      `backend/src/api/routes/boq.py`.
- [ ] T085 [US1] RFQ create / broadcast / comparison endpoints in
      `backend/src/api/routes/rfqs.py`.
- [ ] T086 [US1] Quotation accept / counter endpoints in
      `backend/src/api/routes/quotations.py`.
- [ ] T087 [US1] Approval-rule and approval-request endpoints in
      `backend/src/api/routes/approvals.py`.
- [ ] T088 [US1] PO endpoints (submit / approve / issue / cancel / audit) in
      `backend/src/api/routes/pos.py`.
- [ ] T089 [US1] GRN endpoints in `backend/src/api/routes/grns.py`.
- [ ] T090 [US1] Invoice endpoints (ingest / match / exception / schedule)
      in `backend/src/api/routes/invoices.py`.
- [ ] T091 [US1] Payment-batch endpoints in
      `backend/src/api/routes/payments.py`.
- [ ] T092 [US1] Audit-read endpoint with role-aware filtering in
      `backend/src/api/routes/audit.py`.

### Frontend (Next.js PWA)

- [ ] T100 [P] [US1] Tenant onboarding wizard (Google SSO → WABA Embedded
      Signup → template pack confirmation) in
      `frontend/src/app/(setup)/onboarding/`.
- [ ] T101 [P] [US1] Vendor master screens + bulk-import flow in
      `frontend/src/features/vendors/`.
- [ ] T102 [P] [US1] Material master screens in
      `frontend/src/features/materials/`.
- [ ] T103 [P] [US1] Project + BOQ import + confirmation screens in
      `frontend/src/features/projects/`.
- [ ] T104 [P] [US1] RFQ create + broadcast screens in
      `frontend/src/features/rfq/`.
- [ ] T105 [P] [US1] Quote comparison screen (landed cost, historic anchor
      placeholder for US4) in `frontend/src/features/quotes/`.
- [ ] T106 [P] [US1] PO draft + approval + PDF preview in
      `frontend/src/features/po/`.
- [ ] T107 [P] [US1] GRN capture (responsive, photo capture, offline buffer)
      in `frontend/src/features/grn/`.
- [ ] T108 [P] [US1] Invoice match + exceptions screens in
      `frontend/src/features/invoices/`.
- [ ] T109 [P] [US1] Payment scheduling + bank file download in
      `frontend/src/features/payments/`.
- [ ] T110 [P] [US1] Audit trail viewer in
      `frontend/src/features/audit/`.

**Checkpoint**: User Story 1 is complete when `quickstart.md` passes in
staging.

---

## Phase 4 · User Story 2 — MD mobile approval (Priority: P1)

**Goal**: median approval latency < 1 working hour; MD never leaves WhatsApp /
mobile to act on a PO.

**Independent Test**: ten simulated PO submissions in a day with median
approval-completion time < 3 minutes from MD's seat.

- [ ] T120 [US2] Approval-rule editor in
      `frontend/src/features/approvals/rules/`: amount / category / project /
      composite predicates.
- [ ] T121 [US2] WhatsApp approval template + interactive button handler
      wired through US1's webhook router; signature evidence captured in
      `approval_step.channel_used='whatsapp:interactive_reply'`.
- [ ] T122 [US2] Mobile-optimised PO summary card (single-page PWA) at
      `frontend/src/app/(mobile)/approve/[id]/page.tsx` with quote
      comparison, vendor history, and BOQ context.
- [ ] T123 [US2] Delegation-chain logic + timeout escalation worker
      enhancements in `backend/src/services/approval_delegation.py`.
- [ ] T124 [US2] Bulk approval ergonomics (queue → "approve all matching" with
      attestation step) in `frontend/src/features/approvals/queue/`.

**Checkpoint**: User Story 2 stands alone over the US1 baseline.

---

## Phase 5 · User Story 3 — Autonomous follow-up agent (Priority: P2)

**Goal**: vendor-chase tasks no longer reach the coordinator's inbox unless
escalation is justified.

**Independent Test**: enable for a tenant with ≥ 5 open POs; one-week diff
versus a control week shows ≥ 60 % reduction in inbound vendor messages
routed to the coordinator.

- [ ] T130 [US3] Agent loop scaffolding (Anthropic SDK + `cache_control` +
      tool registry) in `backend/src/agents/loop.py`.
- [ ] T131 [US3] Follow-up agent module: decision policy per milestone +
      cadence per vendor category in `backend/src/agents/followup/`.
- [ ] T132 [US3] Intent classifier for inbound replies (Haiku) in
      `backend/src/agents/intent.py`.
- [ ] T133 [US3] Suppression rules (window expiry, escalation count,
      tenant-config pause) in `backend/src/agents/followup/suppress.py`.
- [ ] T134 [US3] `agent_run` + `agent_action` tracking + audit-log wiring.
- [ ] T135 [US3] Agent observability dashboard (token spend, cache-hit %,
      escalation rate) in
      `frontend/src/features/admin/agents/`.
- [ ] T136 [US3] Pause / resume API + UI hooks in
      `backend/src/api/routes/agent_runs.py` and
      `frontend/src/features/admin/agents/controls/`.

---

## Phase 6 · User Story 4 — Quote intelligence (Priority: P2)

**Goal**: at quote-review time, surface decisive pricing context in < 3 s.

**Independent Test**: on a tenant with ≥ 60 days of PO history, ten new
quotes display correct last-three-prices and a target recommendation within
±5 % of analyst computation.

- [ ] T140 [US4] Material embedding pipeline (Anthropic / open-source
      embedding model) populating `material.embedding` in
      `backend/src/services/material_embed.py`.
- [ ] T141 [US4] Historic-anchor retrieval (top-K via `pgvector`) in
      `backend/src/services/historic_anchors.py`.
- [ ] T142 [US4] Counter-offer drafter (Sonnet) producing tenant-tone
      messages in `backend/src/agents/negotiation_prep/`.
- [ ] T143 [US4] Quote-comparison UI enrichment: historic anchor column +
      "draft counter-offer" action in `frontend/src/features/quotes/anchors/`.

---

## Phase 7 · User Story 5 — BOQ variance dashboard (Priority: P2)

- [ ] T150 [US5] PO ↔ BOQ reconciliation materialised view in
      `backend/migrations/0010_view_boq_variance.py`.
- [ ] T151 [US5] Variance API endpoint in
      `backend/src/api/routes/dashboards.py`.
- [ ] T152 [US5] Variance dashboard UI in
      `frontend/src/features/dashboards/variance/`.
- [ ] T153 [US5] Approval-time variance guard surfacing variance to the
      approver in `backend/src/services/approval.py`.

---

## Phase 8 · User Story 6 — Finance close (Priority: P2)

- [ ] T160 [US6] Finance queue UI (matched / exception / aging) in
      `frontend/src/features/finance/queue/`.
- [ ] T161 [US6] Exception-management UI with diff explanations in
      `frontend/src/features/finance/exceptions/`.
- [ ] T162 [US6] MSME 43B(h) aging warning worker firing on day-N (default
      30) in `backend/src/workers/msme_aging.py`.
- [ ] T163 [US6] Per-tenant bank file format registry in
      `backend/src/integrations/bank/formats/`.
- [ ] T164 [US6] Payment-batch UI with attestation + bank-file download in
      `frontend/src/features/finance/payments/`.

---

## Phase 9 · User Story 7 — Site supervisor mobile MR (Priority: P3)

- [ ] T170 [US7] WhatsApp MR flow: list message → structured replies → MR
      record in `backend/src/services/material_requisition.py`.
- [ ] T171 [US7] MR queue UI and link-to-RFQ flow in
      `frontend/src/features/requisitions/`.

---

## Phase 10 · User Story 8 — Short supply / debit notes (Priority: P3)

- [ ] T180 [US8] Debit-note drafting service triggered by GRN shortfall in
      `backend/src/services/debit_note.py`.
- [ ] T181 [US8] Payment-hold logic (line-level) in
      `backend/src/services/payment_hold.py`.
- [ ] T182 [US8] Replacement-PO one-click flow linking to the original in
      `backend/src/services/po_replacement.py`.
- [ ] T183 [US8] Debit-note UI in `frontend/src/features/debit-notes/`.

---

## Phase 11 · User Story 9 — Coordinator productivity dashboard (Priority: P3)

- [ ] T190 [US9] Dashboard data marts (denormalised SQL views) in
      `backend/migrations/0020_dashboard_views.py`.
- [ ] T191 [US9] Dashboard API endpoint in
      `backend/src/api/routes/dashboards.py` (coordinator widget set).
- [ ] T192 [US9] Coordinator dashboard UI with the five default widgets in
      `frontend/src/features/dashboards/coordinator/`.
- [ ] T193 [US9] Spend analytics queries (by project / vendor / category) in
      `backend/src/services/spend_analytics.py`.

---

## Phase 12 · User Story 10 — Vendor self-service over WhatsApp (Priority: P3)

- [ ] T200 [US10] Vendor query intent (status lookup) in
      `backend/src/agents/vendor_self_service/`.
- [ ] T201 [US10] Vendor reply composer with PO / GRN / invoice / payment
      status in `backend/src/services/vendor_status_reply.py`.

---

## Phase N · Polish & cross-cutting concerns

- [ ] T300 [P] Internationalisation pass: English + Hindi UI copy and
      WhatsApp template translations.
- [ ] T301 [P] PWA install + offline GRN buffer in
      `frontend/src/lib/pwa/`.
- [ ] T302 Load testing with Locust against the quickstart scenario in
      `backend/tests/load/`.
- [ ] T303 Disaster-recovery drill: restore `ap-south-1` → `ap-south-2`
      under a recorded RPO / RTO target.
- [ ] T304 [P] Tenant-admin documentation in `docs/admin/`.
- [ ] T305 [P] Developer onboarding documentation in
      `docs/developer/`.
- [ ] T306 [P] Security review against OWASP top 10 and DPDPA controls
      checklist; output stored in `docs/security/review-2026Q3.md`.
- [ ] T307 Run `quickstart.md` against staging.
- [ ] T308 Run `quickstart.md` against production with the pilot tenant.

---

## Dependencies & execution order

### Phase dependencies

- **Phase 1 (Setup)**: no deps.
- **Phase 2 (Foundational)**: depends on Phase 1; blocks every user-story
  phase.
- **Phase 3 (US1)**: depends on Phase 2. Money-path tests (T030–T034) MUST
  pass before any US1 implementation merges (Constitution VII).
- **Phases 4–12 (US2–US10)**: each depends on Phase 2 and on the US1
  artefacts that the story integrates with (e.g., US3 needs the PO from
  US1). Where stated independently testable, each may be staffed in
  parallel once Phase 3 lands the minimum surface it integrates against.
- **Phase N (Polish)**: depends on whichever user-story phases are in scope
  for the current release.

### Within each user-story phase

- Money-path tests, where listed, MUST be written and reviewed before
  implementation.
- Models before services. Services before endpoints. Endpoints before UI.
- Each user story should be deployable on its own after its checkpoint.

### Parallel opportunities

- All `[P]` Setup tasks (T002–T009) — independent files, no deps.
- All `[P]` Foundational tasks (T012, T016–T027) — independent files.
- All `[P]` US1 model tasks (T040–T049) — different files, depend only on
  Phase 2.
- All `[P]` US1 frontend feature folders (T100–T110).
- All `[P]` Polish tasks (T300, T301, T304, T305, T306).

---

## Implementation strategy

### MVP first

1. Complete Phase 1: Setup.
2. Complete Phase 2: Foundational. Verify checkpoint: a fresh tenant can
   authenticate and produce a single audit-log entry.
3. Complete Phase 3 (User Story 1).
4. Validate against `quickstart.md` on staging.
5. Run the pilot tenant's first ten real POs through the MVP.

### Incremental delivery

After US1 is in production:

- US2 (mobile MD approval) lifts approval latency.
- US3 (follow-up agent) reduces coordinator load.
- US4 / US5 / US6 deepen value for procurement-manager and finance personas.
- US7–US10 round out the surface area.
- Polish phase items are scheduled per release.

### Parallel team strategy

Once Phase 2 lands, three engineers can run in parallel:

- Engineer A drives US1 backend (services + endpoints).
- Engineer B drives US1 frontend (features).
- Engineer C builds US2 + US3 against US1's stubs.

The shared OpenAPI contract acts as the synchronisation point; types in
`packages/shared/` regenerate on every backend merge.

---

## Notes

- `[P]` tasks are independent within their phase.
- `[Story]` mapping is preserved for traceability all the way to the spec's
  acceptance scenarios.
- Money-path Test-First is non-negotiable; CI gates merges on the `money`
  marker.
- Stop at every Checkpoint to validate the story end-to-end before moving on.
- Audit-log assertions (`backend/tests/audit/`) are run as part of the
  integration test for every story; missing audit-trail coverage is a
  merge-blocker.
