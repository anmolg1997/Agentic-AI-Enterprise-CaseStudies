# Phase 0 Research: AI-Native Procurement Portal

**Spec**: [spec.md](./spec.md) · **Plan**: [plan.md](./plan.md)

This document captures the research that informed the technical choices in
`plan.md`. It does not repeat the WHAT/WHY in the spec; it explains the HOW
decisions and the alternatives rejected.

## 0. Webority baseline (the one we are explicitly beating)

The pilot tenant's collaborator showed Webority Technologies' demo
procurement portal at `demo.webority.com` /
`webority-portal.webority.com/dashboard` as the reference we should
exceed. Captured from authenticated screenshots on 2026-05-17.

**Entire navigation surface** (three menu items):

- Dashboard
- Purchase Order
- Follow Up Tracker

**Dashboard composition**:

1. KPI tile strip: Active POs, Confirmed, At Risk / Delayed, Cannot
   Deliver, Delivered.
2. KPI tile strip: Total Procurement Spend, Follow-Ups Sent, Response
   Rate, Follow-Ups Due.
3. Charts: PO Status Distribution + Spend by Vendor (₹).
4. Alert banner: "N follow-up emails due today or overdue" with a CTA.
5. Auto-scheduler status: "follow-ups sent at 9:00 AM daily" + count
   sent today.
6. Insights & Alerts list with per-PO call-outs (e.g., "QMS-PO-003 —
   Sharma Interiors cannot deliver. Action required") and per-row
   View buttons.

**PO Create screen** (the only "AI" surface in their product):

- Split-screen layout: form on the left, "Live Preview" of the rendered
  PO PDF on the right, updating as the user types ("Updates as you
  type"). Good UX worth matching.
- "Upload Vendor Quotation PDF" dropzone with a single
  **AI Auto-fill** button. Constraint surfaced inline: "Text-based PDFs
  only · All fields remain fully editable after import" — i.e., no
  OCR or vision pipeline, so any image PDF is unsupported.
- Adjacent **Add AI Key** button — they ship a Bring-Your-Own-LLM-Key
  model, presumably because they cannot run inference economically at
  their scale.
- Form sections: Upload Quotation → Vendor Selection → PO Details
  (Site Name dropdown, Delivery Date, Ship-to Address) → Line Items
  (Item dropdown, Description, + Add Row) → **Additional Charges as
  composable quick-add chips** (Freight & FWD, Loading / Unloading,
  Installation [GST tagged], Packing & Forwarding, Transportation,
  custom) → Order Summary.
- Tax model is **GST @ 18% hardcoded**, not HSN-driven. A real gap —
  Indian GST varies by HSN.
- Generated PO PDF: registered company header with GSTIN, DELIVERY
  DETAILS table (Site / Delivery By / Ship To), Line Items (# /
  Description / HSN / Qty), totals, and "Computer-generated · No
  physical signature required" footer — correct Indian e-invoice
  convention.

**Recent PO row pattern** carries an inline "N / 4 FU" counter (e.g.,
"3 / 4 FU") next to each PO showing follow-ups attempted, plus a
status badge (Confirmed / At Risk / Cannot Deliver / Delivered) and
the amount. Useful density.

**What it does not have** (open ground for us):

- No BOQ ingestion, no project hierarchy, no budget tracking.
- No Vendor master surface, no GSTIN / MSME / KYC capture.
- No RFQ, no Quotation versioning, no quote comparison, no
  negotiation rounds.
- No Approval workflow (single user, "Procurement Agent" role only).
- No GRN, no three-way match, no Invoice, no Payment, no UTR capture.
- No India-compliance surfaces beyond a hardcoded 18 % GST line and
  a static GSTIN on the PO header. No IRN, no e-way, no TDS, no MSME
  43B(h).
- No WhatsApp integration; channel is email only (Outlook is the
  adjacent open browser tab in every screenshot). Follow-ups are sent
  as emails on a single 9:00 AM batch.
- No agentic loop. The "auto-scheduler" is a daily cron, not a
  per-PO cadence policy.
- No HSN-driven tax computation; the form does not surface HSN as a
  taxable axis.
- No audit trail surface, no multi-tenant signals, no role / approval
  configuration.
- No AI beyond PDF auto-fill; no comparison intelligence, no
  recommendation, no agents.

**Additional observations from PO-list and Follow-Up Tracker pages**:

- PO-list status filter chips: All / **Confirmed / Awaiting Reply / At
  Risk / Delayed / Cannot Deliver / Delivered**. "Awaiting Reply" is
  the explicit follow-up-in-flight state.
- Site filter is "All Sites" — confirms shallow hierarchy (Site A/B/C
  only), no project / floor / BOQ-line nesting. Our spec's
  Project → Project Node → BOQ Line model is materially richer.
- Follow-Up Tracker is its own module with KPI strip (TOTAL POs,
  CONFIRMED, AWAITING REPLY, …) and a "N POs need follow-up" banner.

**The "Date Simulator" panel — implementation tell**:

The demo includes a Date Simulator with quick-add chips
(+1d / +3d / +7d / +14d / +30d), a live preview of which follow-ups
will fire on the simulated date, and an "Advance & Run Scheduler"
button described as "Advances the app's clock and auto-sends all
follow-up emails due on or before the selected date." This exposes
how their engine works:

- Fixed cadence: **maximum 5 follow-up attempts per PO**
  (`FU1/5`, `FU2/5`, … `FU5/5`). No per-vendor-category SLA, no
  adaptive cadence, no escalation policy distinct from "send another
  email".
- Single batch trigger: cron at 9:00 AM. No event-driven sends.
- No intent parsing on inbound replies: status changes (Confirmed,
  At Risk, Cannot Deliver) must be entered manually by the
  coordinator, because email replies are not parsed.
- No agent identity: the "Procurement Agent" role is a job title, not
  an autonomous actor.

This is the exact gap our US3 follow-up agent (FR-080…FR-083, tasks
T130–T136) targets: per-vendor-category SLA, adaptive cadence
keyed off conversation-window state, intent-classified inbound
parsing on WhatsApp, suppression on milestone satisfaction,
configurable escalation after N attempts, and an audit-distinguishable
`agent:followup` actor.

**UX patterns worth lifting** (folded into our spec / tasks):

- Per-PO "Insights & Alerts" rows with specific entity references and
  one-click View — better than a generic widget (US9 task T192).
- A persistent primary-action CTA (e.g., "+ New PO") in the dashboard
  header (US1 task T106 in our PO feature).
- An "action banner" above the fold for the single most important
  pending action (US9 task T192).
- Inline "N / N FU" counter on each PO row (US9 task T192).
- Split-screen Create-PO with live PDF preview (US1 tasks T058 / T106 —
  made explicit by FR-040a in `spec.md`).
- Composable Additional-Charges quick-add chips on PO create with a
  GST-applicability flag per charge (FR-040a in `spec.md`).
- Status filter chip set on the PO list, including an explicit
  "Awaiting Reply" state (US9 task T192).
- "Upcoming follow-ups" preview before triggering a send batch — the
  *good* part of their Date Simulator, surfaced inside US3 task T135
  (agent observability dashboard).

**Conclusion**: Webority is a PO tracker plus a daily email reminder
tool. Our scope (P1 alone) is an order of magnitude larger and
addresses the actual coordinator job — BOQ-to-payment — with
WhatsApp-native vendor channel, agentic follow-up, and Indian
compliance. We do not need to copy any of their entity model; we
should match or beat their dashboard density and the "specific entity,
one-tap action" pattern.

## 1. Competitive landscape — chosen positioning

| Bucket                            | Examples                                                | Why we are not them                                                                                                                            |
| --------------------------------- | ------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| Enterprise S2P                    | SAP Ariba, Coupa, GEP SMART, Ivalua, Oracle Procurement | Inaccessible price floor (≥ ₹50 lakh / yr) and 6-month implementations. Useful for stealing IA concepts (Smart Intake, agentic bid analysis).  |
| US / EU mid-market procurement    | Procurify, Precoro, Zip, Levelpath, Ramp, ProcureDesk   | Strong UX + AI; no GST / IRN / MSME stack; assume vendors will use a supplier portal. Adoption guaranteed to fail in the Indian SMB segment.   |
| AP-leaning (procure-to-pay light) | Tipalti, Stampli, Bill.com, AvidXchange                 | Invoice-OCR depth without sourcing depth; no BOQ; US payment rails.                                                                            |
| Indian incumbents                 | TYASuite, Powerplay, Onsite                             | Closest peers. Local tax + project + BOQ awareness. Thin AI, weak vendor-side mobile UX, no WhatsApp-native loop, dated dashboards.            |
| Marketplaces                      | Moglix, Infra.Market                                    | Sell material; do not run the buyer's workflow. Complementary, not competitive.                                                                |

**Chosen wedge**: WhatsApp-native, BOQ-aware, agentic procurement for Indian
interiors / construction SMBs. Differentiators: (i) vendors never log into a
portal; (ii) compliance is workflow, not reports; (iii) agents close the
follow-up loop, not just notify; (iv) historic price intelligence at the
moment of decision; (v) multi-tenant SaaS from row one, not a fork-per-client
services build.

**Indian pricing benchmarks** (ceiling our pricing must respect):
- Powerplay: ₹3,099–₹9,999 / quarter + 18 % GST.
- Onsite: ₹12,000–₹15,000 / user / year.
- Western SMB SaaS at $500 / mo (~₹42,000 / mo) does not translate.

**Decisions taken from this analysis**:
- Default deployment region for tenant data: AWS Mumbai (`ap-south-1`).
- Default vendor-side surface: WhatsApp Business; web portal is the
  internal-user surface.
- v1 explicitly excludes: full payments rail, reverse auction, CLM, cXML
  punchout, ESG, native mobile apps, fully-autonomous negotiation bots,
  inventory beyond GRN, full ERP / accounting.

## 2. WhatsApp Business Cloud API — chosen onboarding model

**Verdict**: Direct Meta Cloud API + Embedded Signup under a Tech-Provider
model is feasible and recommended in 2026 for an Indian multi-tenant SaaS.

| Path                            | Per-tenant monthly cost (400 POs × ~50 msgs)                                                                                            | Lock-in                            |
| ------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------- |
| **Direct Meta Cloud API**       | **~₹760 / mo** (incl. 18 % GST) — most utility traffic is inside the 24-hour service window so attracts the per-message free-window rate. | Low — WABA portable.               |
| BSP (AiSensy, Gupshup, Wati, …) | ~₹3,000 / mo                                                                                                                            | Variable; AiSensy is least sticky. |
| Twilio WhatsApp                 | ~₹6,500 / mo                                                                                                                            | Medium.                            |

Costed against 100 tenants the direct path saves ~₹26 lakh / year compared
to a BSP-fronted path; the engineering cost of running Embedded Signup,
template registry, webhook router, and quality monitoring is a one-time
investment of weeks, not months.

**Architecture commitments**:
- Single Meta App, single webhook URL; route inbound events to the correct
  tenant by `entry[].id` (WABA ID) and `changes[].value.metadata.phone_number_id`.
- One dedicated WhatsApp Business phone number per tenant. Multiplexing
  tenants on a number is forbidden (vendor expectation + Meta policy).
- Pre-curated tenant-specific template pack auto-submitted on onboarding
  (~15 procurement-specific utility templates).
- Inbound media (image / PDF) downloaded from Meta's 5-minute signed URL
  **synchronously** on webhook receipt, persisted to tenant-scoped object
  storage.
- Conversation-window tracker (Redis key
  `tenant:{id}:vendor:{phone}:window_expires_at`) so the platform prefers
  in-window free-form sends when policy permits.
- DPDPA-grade consent (timestamp, channel, text shown, identifier) is a hard
  gate on any vendor send.
- Single Meta App, **idempotent** inbound handling: store `messages[].id` in
  Redis (24-hour TTL) as a dedup key; 200 in < 5 s; queue heavy work.

**BSP fallback (Phase 0)**: AiSensy. Negotiated up-front release-on-request +
2FA-PIN handover so we can migrate the tenant to direct API in Phase 1
without WABA loss. Templates and quality rating survive migration; chat
history must be exported to object storage first.

**India-specific gotchas baked into the design**:
- Avoid marketing templates entirely; procurement traffic is utility +
  service-window.
- Template wording is linted at submission to dodge Meta's auto-recategorisation
  to "marketing" (10 × cost increase) since April 2025.
- General-purpose AI chatbots are banned in WhatsApp policy; our agents are
  task-specific by design.

## 3. AI stack — Claude as primary

**Verdict**: Anthropic Claude API is the default LLM provider for the
platform.

- **Claude Opus 4.7** (`claude-opus-4-7`) — multi-step negotiation prep,
  complex quotation reasoning, debit-note drafting, audit-summary
  generation.
- **Claude Sonnet 4.6** (`claude-sonnet-4-6`) — high-volume RFQ broadcast
  scoring, quote-vs-history comparison, follow-up-message composition.
- **Claude Haiku 4.5** (`claude-haiku-4-5-20251001`) — classification
  (message intent), short structured extraction, cheap routing.

**Other AI components**:
- **Document extraction**: Claude vision for BOQ / quote / invoice
  multi-modal extraction. Fallback to a dedicated OCR (e.g., a managed
  Indian-document service) only on confidence-score miss.
- **Embeddings for historic price retrieval**: store SKU description
  embeddings in `pgvector`; retrieve top-K similar SKUs across the tenant's
  history to ground "fair price" judgements.
- **Agent orchestration**: a thin orchestrator that the follow-up agent
  uses to plan its actions; tool definitions per agent are tenant-scoped and
  versioned. No off-the-shelf agent framework is mandated — see "Architecture
  decisions, deferred" below.

**Prompt caching is mandatory**: tenant-static context (vendor master excerpt,
material master excerpt, BOQ excerpts) is sent under the `cache_control`
breakpoint to keep recurring inference costs predictable. Cache hit rate
targets are tracked per request class.

**Cost guardrails**:
- Token budget per follow-up tick: ≤ 4 K input + ≤ 1 K output (Haiku class).
- Token budget per quote intelligence call: ≤ 16 K input + ≤ 4 K output
  (Sonnet class).
- Token budget per negotiation prep / debit-note draft: ≤ 32 K input + ≤ 8 K
  output (Opus class).
- Per-tenant monthly LLM spend ceiling configurable; breach generates an
  alert and falls back to coordinator action.

## 4. Compliance research

- **GSTIN format + status**: validated on entry and on a daily refresh job.
- **e-Invoice IRN**: tenants with aggregate turnover above the prevailing
  threshold (₹5 cr at spec date) must generate IRN; the platform talks to
  the chosen IRP via the tenant's GSP credentials.
- **E-way bill**: Part A generated at PO issuance for goods movements above
  the prevailing threshold; Part B (vehicle) is captured at dispatch from
  the LR copy.
- **TDS**: encoded as a config per vendor / category — default 194C (1 % /
  2 %) for goods / works contracts, 194J (10 %) for professional services
  (e.g., design studio fees), 194Q where the prevailing aggregate-purchase
  threshold is crossed (₹50 lakh at spec date).
- **MSME (Udyam) + Section 43B(h)**: any vendor with a captured Udyam
  number is auto-flagged MSME; payment scheduling caps at 45 days from
  invoice acceptance unless finance explicitly overrides with an
  acknowledgement of the Section 43B(h) disallowance risk.
- **DPDPA**: opt-in is recorded (timestamp, channel, text shown,
  identifier) before any first send; opt-out is honoured within one
  business day; data export and right-to-erasure are tenant-administered.

## 5. Architecture decisions, made

- **Multi-tenant data isolation**: Postgres with row-level security (RLS)
  on every tenant-scoped table; `app.current_tenant` set on every
  connection by the API tier. Tenant cross-talk is therefore impossible
  even if a service-layer bug forgets a `WHERE tenant_id = ?` clause.
- **Primary persistence**: Postgres 16 (managed). `pgvector` for embedding
  retrieval. JSONB columns kept narrow and well-named; never used as a
  generic dump.
- **Cache + queue**: Redis (managed) for the 24-hour-window tracker,
  webhook dedup, rate limits, and a lightweight job queue. Heavier
  long-running jobs (BOQ parse, invoice OCR) go to a separate worker pool
  via a dedicated queue.
- **Object storage**: S3-compatible, tenant-prefixed, encrypted with
  tenant-scoped KMS keys for sensitive bundles (KYC, bank documents).
- **Search**: Postgres full-text plus `pgvector` covers the v1 needs;
  Elasticsearch is deferred until v2.
- **API**: REST + JSON over HTTPS as the platform surface. Webhooks
  inbound from Meta and the bank.
- **Auth**: OIDC. Tenant Admins SSO into Google Workspace by default;
  vendor users do not have logins (WhatsApp identity instead).
- **Observability**: structured JSON logs with tenant + correlation IDs;
  tracing on every external call; SLO dashboards per critical path.
- **Region**: AWS Mumbai (`ap-south-1`) primary; Hyderabad
  (`ap-south-2`) for warm DR.

## 6. Architecture decisions, deferred

- **Agent framework**: we will start with a small, dependency-light agent
  loop hand-written against the Anthropic SDK with `cache_control` and tool
  use. Adopting an off-the-shelf framework is reconsidered after the
  follow-up agent has produced ≥ 1 000 cases of training data.
- **Native mobile apps**: deferred to v2; v1 is a Progressive Web App for
  internal users and WhatsApp for vendors / site staff.
- **ERP / accounting integration**: an export to Tally and Zoho Books is
  a P3 story (US9-adjacent). Live two-way ERP integration is out of scope
  for v1.
- **Voice agents**: explicitly out of scope for v1. The earlier "15–100
  calls" hypothesis was clarified to "15–100 WhatsApp messages" per PO
  lifecycle in the discovery conversation.
- **Bank-direct integration**: the platform generates the bank's file
  format and consumes the bank's UTR callback. Direct integrations with
  banks (e.g., ICICI Connected Banking) are evaluated only after the file
  loop is solid in production.

## 7. Open research items

- Final pilot tenant resolution of FR-130 / FR-131 / FR-132 (vendor
  acceptance, MD delegation chain, debit-note authority). Pending the
  pilot tenant's response.
- Final choice of GSP (GST Suvidha Provider) for IRN / e-way bill APIs
  per tenant. Two viable vendors identified; selection deferred until
  pricing of two real-tenant volumes is in hand.
- Vendor scorecard weighting (delivery on-time vs. price competitiveness
  vs. responsiveness): pending one cycle of pilot data; v1 ships a
  documented default.
