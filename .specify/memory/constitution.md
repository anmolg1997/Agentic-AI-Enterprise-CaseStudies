<!--
Sync Impact Report — 2026-05-14
================================
Version change: (initial) → 1.0.0
Bump rationale: Initial ratification — first version of the constitution.

Principles defined (initial set, 7):
  I.   Multi-Tenant by Design (NON-NEGOTIABLE)
  II.  WhatsApp-First Engagement
  III. Indian Compliance as Code
  IV.  Auditability (NON-NEGOTIABLE)
  V.   Human-in-the-Loop for Spend
  VI.  Configurable, Not Custom
  VII. Test-First for Money Paths (NON-NEGOTIABLE)

Sections defined:
  - Security & Data Protection Requirements
  - Development Workflow & Quality Gates
  - Governance

Templates / dependent artifacts:
  - .specify/templates/plan-template.md          ⚠ pending — Constitution Check
    section must enumerate the seven gates above when next plan is authored.
  - .specify/templates/spec-template.md          ✅ no changes required — current
    template already supports the WHAT/WHY discipline this constitution mandates.
  - .specify/templates/tasks-template.md         ✅ no changes required.
  - CLAUDE.md                                    ✅ no changes required.

Follow-up TODOs: none.
-->

# AI-Native Procurement Portal Constitution

This constitution governs the design and delivery of the AI-Native Procurement
Portal: a multi-tenant SaaS for procurement operations in Indian interiors,
construction, and adjacent project-driven industries. It is the supreme source
of design intent. Every spec, plan, task, and review checks against this
document. Where this constitution and another artifact disagree, this
constitution wins.

## Core Principles

### I. Multi-Tenant by Design (NON-NEGOTIABLE)

Every persisted row, log line, queue message, file, secret, and external
integration MUST be scoped to a tenant. Tenant isolation MUST be enforced at
the database layer (e.g., row-level security or equivalent), not only in
application code. No code path may perform writes that span tenants. Background
jobs MUST carry the originating tenant identifier end to end. A single tenant's
failure, traffic spike, or data corruption MUST NOT degrade any other tenant.

Rationale: This product exists to be sold to many companies. Multi-tenancy
retrofitted after launch is a known failure mode; building it in from row one
costs less than half of building it in later.

### II. WhatsApp-First Engagement

For every feature that involves vendors, site supervisors, design coordinators,
or approvers operating outside an office, the WhatsApp experience MUST be
designed before the web experience. Specifications MUST answer "what does this
look like on WhatsApp?" with the same rigour as "what does this look like on
the dashboard?" A feature that requires a vendor to log into a portal is, by
default, broken.

Rationale: The buyer's procurement loop already lives on WhatsApp. Forcing
low-digital vendors to learn a new portal is the single most common failure
mode of incumbent procurement software in the Indian SMB segment.

### III. Indian Compliance as Code

GST validation, e-invoice (IRN) generation, e-way bill (Part A), TDS
computation by section (194C / 194J / 194Q where applicable), MSME / Udyam
capture, the Section 43B(h) 45-day payment clock, HSN / SAC codes, and the
Digital Personal Data Protection Act (DPDPA) consent ledger MUST be encoded as
first-class workflow gates and entities — not optional reports, not afterthoughts,
not bolt-on plugins. A PO MUST NOT be issuable to a vendor with an invalid
GSTIN. An invoice MUST NOT be schedulable for payment past the MSME 45-day
window without a recorded acknowledgement of Section 43B(h) tax-deduction risk.

Rationale: Indian procurement compliance is the difference between this
product and every Western SaaS. Treating it as workflow, not reporting, is the
moat.

### IV. Auditability (NON-NEGOTIABLE)

Every state change on a financially-significant entity (Requisition, RFQ,
Quotation, Negotiation, PO, GRN, Invoice, Debit/Credit Note, Payment, Approval)
MUST produce an append-only audit log row containing: actor (human or agent
identity), timestamp (UTC), tenant, entity reference, before state, after
state, source channel (web / WhatsApp / email / agent), and correlation
identifier. AI agent actions MUST be distinguishable from human actions in the
log. Audit rows are immutable and retained for the longer of seven years or
the period mandated by applicable law.

Rationale: Procurement disputes are inevitable. The audit log is the source of
truth in those disputes, the training set for future AI agents, and a hard
requirement for any meaningful compliance posture.

### V. Human-in-the-Loop for Spend

Any AI action that commits the tenant contractually or financially — issuing
an RFQ, sending a PO, scheduling a payment, raising a debit note, accepting a
counter-offer — MUST be staged for explicit human approval before execution.
AI agents draft, recommend, summarise, route, and follow up; humans decide. An
agent's autonomy ceiling MUST be configurable per tenant; the default ceiling
MUST be the most conservative setting.

Rationale: Trust is earned in increments. A product that wires an LLM directly
to a tenant's vendor relationships and bank account before that trust exists
will not survive its first material mistake.

### VI. Configurable, Not Custom

Per-tenant variation (material categories, vendor groups, approval-routing
rules, WhatsApp template copy, branding, locale, integrations, document
templates, KPIs) MUST be expressed in tenant-scoped configuration. Forks of
code per tenant are forbidden. Feature flags are tenant-scoped. New tenant
verticals (e.g., construction main contractor, hospitality fit-out) ship as
preset configuration bundles, not new branches.

Rationale: A SaaS that branches per customer is a services business with a
SaaS pricing page. We are not that.

### VII. Test-First for Money Paths (NON-NEGOTIABLE)

For any code path that computes or moves money — three-way match, tolerance
checks, payment scheduling, TDS / GST computation, BOQ-to-PO reconciliation,
debit / credit notes, MSME aging — tests MUST be written and reviewed by a
second engineer before implementation begins. Other paths follow the project
standard quality bar (lint, unit-test coverage, type checks). UI polish, copy
changes, and observability instrumentation are exempt.

Rationale: The cost of a quiet bug in a money path is the trust of the tenant
that finds it. We accept slower delivery on these paths in exchange for that
trust.

## Security & Data Protection Requirements

- All data at rest MUST be encrypted; bank account numbers, PAN, Aadhaar
  references, and KYC documents MUST be field-encrypted with a tenant-scoped key.
- All data in transit MUST use TLS 1.2 or higher.
- Primary data residency MUST be India (e.g., `ap-south-1`) for Indian-tenant
  data; cross-region replication for disaster recovery is permitted only within
  India unless the tenant explicitly opts in to another region.
- DPDPA-grade consent MUST be captured (timestamp, channel, consent text shown,
  IP / device identifier) before any messaging is initiated with a data
  principal (vendor, site contact). Consent withdrawal MUST stop messaging
  within one business day.
- Roles MUST follow least-privilege. Finance-sensitive actions (payment
  scheduling, bank-detail edits) require multi-factor authentication on every
  session, not only at login.
- All third-party access (Meta WhatsApp Business, LLM providers, OCR / parsing
  services, accounting integrations) MUST be configured per tenant with
  per-tenant credentials and revocable scopes.
- Secrets MUST live in a managed secret store; never in source, environment
  files, or chat logs. Rotation cadence MUST be documented per secret class.

## Development Workflow & Quality Gates

- The flow is: `/speckit-constitution` → `/speckit-specify` → `/speckit-clarify`
  → `/speckit-plan` → `/speckit-tasks` → `/speckit-analyze` → `/speckit-implement`.
  Skipping `/speckit-clarify` is permitted only when the spec contains zero
  `[NEEDS CLARIFICATION]` markers and the author records the reason in the
  spec's Clarifications section.
- Every plan MUST pass an explicit Constitution Check gate before Phase 0
  research begins and again after Phase 1 design.
- Every pull request that touches a money path MUST link to the relevant
  acceptance scenarios in `spec.md` and the relevant tasks in `tasks.md`.
- Migrations that change financial entity shape MUST be backward-compatible
  for at least one release; destructive migrations require a documented
  rollback plan.
- Production data MUST NOT be copied to development or staging environments.
  Synthetic fixtures derived from anonymised production patterns are
  acceptable.
- Observability is not optional: every domain event MUST be logged with a
  correlation identifier, every external API call MUST be traced, and every
  background job MUST emit success / failure metrics.

## Governance

This constitution supersedes all other practices, style guides, or local
conventions in this repository. Amendments follow this process:

1. Open a pull request that modifies `.specify/memory/constitution.md` and
   updates the Sync Impact Report comment at the top.
2. Increment the version per semantic versioning:
   - **MAJOR**: principle removed or redefined in a backward-incompatible way.
   - **MINOR**: new principle added or material expansion of an existing one.
   - **PATCH**: clarifications, wording, typo fixes, non-semantic refinements.
3. The PR description MUST enumerate dependent artifacts (templates, plans in
   flight, runtime docs) that require follow-up, and either update them in the
   same PR or open tracking issues.
4. At least one maintainer not authoring the amendment MUST review and approve.
5. After merge, the next plan authored MUST re-run the Constitution Check
   gate against the amended principles.

Compliance with this constitution is verified at three points: during
`/speckit-plan` (Constitution Check), during `/speckit-analyze` (cross-artifact
consistency), and during code review (any reviewer may block a PR for
constitution violation; the author MUST justify the deviation in a
`Complexity Tracking` table in the relevant `plan.md` or revert the change).

**Version**: 1.0.0 | **Ratified**: 2026-05-14 | **Last Amended**: 2026-05-14
