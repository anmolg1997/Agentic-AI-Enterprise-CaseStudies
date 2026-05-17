# Feature Specification: AI-Native Procurement Portal

**Feature Branch**: `claude/ai-procurement-portal-K0Yqf`

**Created**: 2026-05-14

**Status**: Draft

**Input**: User description: "An AI-native, multi-tenant SaaS procurement portal for Indian interiors / construction / project-driven companies. Replaces a coordinator's day spent on WhatsApp groups, Excel sheets, and phone calls with a single workspace that runs the end-to-end procure-to-pay loop, with vendors and site staff continuing to live on WhatsApp. Targeted at a pilot tenant doing ~400 POs/month across 15–20 daily vendors, with the explicit intent of scaling the same product to other tenants in the same and adjacent verticals. Must onboard direct to Meta's WhatsApp Business Cloud API. Must encode Indian compliance (GST, IRN, e-way bill, TDS, MSME 43B(h) 45-day clock, DPDPA). Designed from day one for multi-tenant SaaS distribution."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Procurement coordinator closes the procure-to-pay loop without chat-screenshots (Priority: P1) 🎯 MVP

A procurement coordinator at an interiors firm receives a Bill of Quantities
(BOQ) from the design studio for a new site. She uploads the BOQ to the
portal, which parses it into project line items with budget. As site execution
starts, she creates Requests for Quotation (RFQs) from BOQ lines, picks
vendors from her vendor master, and broadcasts the RFQ over WhatsApp. Vendors
reply on WhatsApp with photos / PDFs / typed messages; the portal extracts
their quotes into a structured comparison view. She picks a winning quote,
runs one round of negotiation (vendor counter-offers via WhatsApp), gets a
purchase order approved, issues it as a GST-compliant PDF sent on email and
WhatsApp, captures the goods receipt note (GRN) when material arrives at site,
matches the vendor's invoice against the PO and GRN, and schedules payment in
finance's bank file. No part of this loop requires the vendor to log into a
portal or the coordinator to forward WhatsApp screenshots to anyone.

**Why this priority**: This is the minimum coherent product. Without the end-to-end
loop, none of the augmentations (agents, analytics, intelligence) have anything
to operate on. The pilot tenant has stated they will not adopt a tool that does
not close the loop.

**Independent Test**: Onboard a single tenant, ingest a real BOQ, drive ten
real POs across at least three vendors, receive and reconcile invoices for
those POs, mark them paid, and verify that the entire history is reconstructible
from the portal's audit log without referring to a WhatsApp chat or Excel file.

**Acceptance Scenarios**:

1. **Given** a tenant has been onboarded with a WhatsApp Business number and at
   least one vendor with valid GSTIN, **When** the coordinator uploads a BOQ
   spreadsheet, **Then** the portal creates a project, parses the BOQ into line
   items with quantity, unit, rate, and amount; flags rows that fail
   validation; and presents a confirmation screen before persisting.
2. **Given** a project with BOQ line items, **When** the coordinator creates an
   RFQ from selected line items and selects vendors, **Then** the portal sends
   each vendor a WhatsApp template message containing the RFQ details, an opt-in
   confirmation link if the vendor is not yet opted in, and a reference number.
3. **Given** an RFQ has been broadcast, **When** a vendor replies on WhatsApp
   with a quotation as a PDF, image, or typed text, **Then** the portal
   extracts unit rates, taxes, delivery terms, and validity period into the
   RFQ's structured comparison view within five minutes of receipt, and
   timestamps the response for vendor responsiveness scoring.
4. **Given** at least one structured quote exists for an RFQ, **When** the
   coordinator opens the comparison view, **Then** the portal shows side-by-side
   landed costs (including GST, freight, payment-term adjustments) and
   highlights the lowest landed cost row.
5. **Given** a winning quote has been selected and is within the approval
   threshold the tenant has configured, **When** the coordinator requests
   approval, **Then** the portal routes the approval to the configured
   approver(s) and notifies them via their preferred channel (web push,
   WhatsApp, or email).
6. **Given** a PO has been approved, **When** the coordinator clicks "Issue
   PO", **Then** the portal generates a tax-compliant PO PDF with the tenant's
   branding, sends it to the vendor on WhatsApp and email, and records the
   send event in the audit log with both delivery receipts.
7. **Given** material has arrived at site, **When** the site supervisor (or
   coordinator on the supervisor's behalf) records a GRN against a PO with
   received quantity, received-on date, condition notes, and at least one
   photo, **Then** the portal updates the PO's fulfilled quantity and flags
   any short-supply.
8. **Given** a vendor has submitted an invoice for a PO with at least partial
   GRN, **When** the portal performs a three-way match within tenant-configured
   tolerance (default ±1% on rate, ±0% on quantity), **Then** matching invoices
   move to "ready to pay" and mismatching invoices move to an exceptions queue
   with the specific mismatched fields listed.
9. **Given** at least one invoice is in the "ready to pay" state, **When**
   finance generates a payment batch, **Then** the portal produces a NEFT /
   RTGS / UPI batch file in the bank-prescribed format, schedules the entries
   on or before the Section 43B(h) 45-day clock for MSME vendors, and computes
   any applicable TDS.
10. **Given** a coordinator opens any past PO, **When** she views the audit
    trail, **Then** the portal shows every state change with actor, timestamp,
    channel (web / WhatsApp / email / agent), and before / after diff, in
    reverse chronological order.

---

### User Story 2 - Managing Director approves spend on his phone in under sixty seconds (Priority: P1)

The MD is the bottleneck. He travels, he sits in meetings, and he is the
hard approver above a tenant-configured spend threshold. Today he approves on
WhatsApp screenshots, often without seeing the BOQ context, the alternative
quotes, or the vendor's track record. The portal sends him an approval
request with the PO PDF, the BOQ line context, a one-line vendor history
("last 90 days: 4 POs, 2 late, ₹X paid"), the comparison view of the quotes
considered, and three actions: Approve, Reject, Ask for revision. He acts
in one tap. The result is logged.

**Why this priority**: Approval latency is the single largest delay in this
buyer's procure-to-pay cycle today. Without mobile-first MD approval, the loop
in US1 stalls on his unavailability.

**Independent Test**: Onboard a tenant, configure an approval rule so that POs
over ₹50,000 require MD approval, simulate ten approval requests across a
working day, and verify that median approval time is under three minutes and
that the MD never has to leave WhatsApp / mobile to act.

**Acceptance Scenarios**:

1. **Given** a tenant has configured an MD approver and a threshold of
   ₹50,000, **When** a coordinator submits a PO of ₹75,000 for approval,
   **Then** the MD receives a WhatsApp message within two minutes containing a
   summary card and a deep link, plus Approve / Reject / Revise buttons.
2. **Given** an MD taps Approve on WhatsApp, **When** the action is received,
   **Then** the PO moves to the "approved, ready to issue" state, the
   coordinator is notified, and the approval is logged with the source channel
   "whatsapp:interactive_reply".
3. **Given** an MD taps Reject with a reason, **When** the action is received,
   **Then** the PO moves to "rejected", the coordinator is notified with the
   reason, and the audit log records the rejection.
4. **Given** an MD is unreachable and the tenant has configured a delegation
   chain, **When** the configured timeout elapses, **Then** the request
   automatically escalates to the delegate and the original request is marked
   "escalated due to timeout".

---

### User Story 3 - An agent chases vendors for delivery, LR copy, and invoice so the coordinator does not (Priority: P2)

Today the coordinator spends most of her day chasing vendors for dispatch
confirmation, lorry receipt (LR) copies, and invoices. Vendors typically
respond after two or three nudges. The portal's follow-up agent runs the
chase autonomously over WhatsApp on a configurable cadence per PO and per
vendor category. It uses utility templates when the 24-hour service window is
closed and free-form messages when open. It parses vendor responses into
structured updates on the PO, escalates to the coordinator only when
intervention is needed, and stops chasing once each milestone is satisfied.

**Why this priority**: This is the largest unit-of-time saving in the buyer's
day. It is also the most defensible AI capability in the product, because the
chase loop is mostly mechanical and benefits from being agentic. It is P2 (not
P1) because US1 must work end to end before this agent has anything to chase.

**Independent Test**: Enable the agent for a tenant with at least five open
POs at varying stages, run for one week, and verify that (a) the coordinator
received fewer than half the inbound vendor messages compared to a control
week, (b) no vendor was over-messaged (escalation correctly suppressed sends
once a milestone was acknowledged), and (c) every agent action is in the audit
log under an "agent:followup" actor.

**Acceptance Scenarios**:

1. **Given** a PO has been issued and the configured days-to-dispatch has
   elapsed without a dispatch confirmation, **When** the agent's next sweep
   runs, **Then** it sends a utility template asking for dispatch status and
   marks the PO as "awaiting dispatch confirmation".
2. **Given** a vendor replies to a dispatch follow-up with "dispatching
   tomorrow" (or equivalent in supported languages), **When** the agent parses
   the reply, **Then** it updates the PO's expected dispatch date and stops
   the dispatch chase loop until that date passes.
3. **Given** a PO has been marked dispatched but no LR / invoice has been
   received within the tenant-configured window, **When** the agent's next
   sweep runs, **Then** it sends a follow-up asking for the LR copy and the
   invoice.
4. **Given** the agent has attempted three follow-ups on the same milestone
   without a usable response, **When** the next sweep would otherwise send a
   fourth, **Then** the agent escalates the case to the assigned coordinator
   and suppresses further automated sends until the coordinator releases the
   hold.

---

### User Story 4 - Coordinator gets historic-pricing intelligence at the moment of decision (Priority: P2)

When a quote arrives, the coordinator needs to answer: "is this a fair price?"
Today she answers it from memory or by digging through past POs. The portal
surfaces, at quote-review time, the last three prices the tenant paid for the
same SKU (with vendor, date, project), the cheapest vendor in the last 90
days, and a recommended target price for the negotiation. It also drafts a
WhatsApp counter-offer she can edit and send in one tap.

**Why this priority**: Saves negotiation prep time and produces measurable
spend savings. Independent of US3.

**Independent Test**: After at least 60 days of PO history on a tenant,
verify that for any new quote on a previously-purchased SKU, the portal shows
the last three prices in under three seconds, and that the negotiation
recommendation is within ±5% of the analyst-computed target on a sample of
ten quotes.

**Acceptance Scenarios**:

1. **Given** a coordinator opens an RFQ comparison with at least one previously
   purchased SKU, **When** the comparison view loads, **Then** each row shows
   a "historic anchor" column with last-paid price, date, vendor, and project.
2. **Given** at least one historic anchor is below the current best quote,
   **When** the coordinator clicks "Draft counter-offer", **Then** the portal
   composes a WhatsApp message anchored to the lower historic price with
   editable tone.

---

### User Story 5 - Manager sees BOQ-versus-PO variance live, not at month-end (Priority: P2)

The procurement manager needs to know, for every active project, how much of
each BOQ line has been ordered, how much remains, and whether the tenant is
over-ordering or under-ordering against the original estimate. The portal
reconciles all POs to BOQ lines in real time and exposes a variance dashboard
per project, with the ability to drill into any line.

**Why this priority**: This is the second-highest-leverage analytic the
manager has identified (after follow-ups). Independent of US3 and US4.

**Independent Test**: Upload a BOQ, raise five POs against it including one
deliberate over-order, and verify that the dashboard correctly classifies
each BOQ line as on-budget, under-spent, or over-spent, with drill-down to
the contributing POs.

**Acceptance Scenarios**:

1. **Given** a project has a BOQ and at least one PO, **When** the manager
   opens the variance dashboard, **Then** each BOQ line shows: ordered
   quantity, ordered amount, remaining quantity, variance against BOQ, and a
   status (on-track / over / under) within tenant-configured thresholds.
2. **Given** a coordinator attempts to issue a PO that would push a BOQ line
   over its quantity threshold, **When** the PO is submitted for approval,
   **Then** the system surfaces the variance to the approver as part of the
   approval context.

---

### User Story 6 - Finance closes the loop with three-way match and MSME-aware payment scheduling (Priority: P2)

Finance receives vendor invoices, matches them against PO and GRN, computes
TDS, tracks the Section 43B(h) 45-day MSME clock, and generates the bank's
payment file. The portal turns this from a spreadsheet job into a queue of
ready-to-act items with one-click matching and tax computation.

**Why this priority**: Required for the loop to actually result in payment
on time and at the right amount. Lifted out of US1 as its own story because
finance is a distinct persona and adoption can be staged.

**Independent Test**: Process 20 vendor invoices including five intentional
mismatches (quantity short, rate off, GST mismatch, missing IRN, MSME aging),
and verify that each is correctly routed to clear / exception / aging-warning
without finance manually computing anything.

**Acceptance Scenarios**:

1. **Given** an invoice is received with an IRN and matches its PO + GRN
   within tolerance, **When** finance opens the invoice, **Then** TDS is
   pre-computed by section, GST input is captured, and the invoice is one
   click away from "scheduled".
2. **Given** an invoice belongs to a vendor with a valid Udyam number,
   **When** day 30 of the 45-day MSME clock passes without payment scheduled,
   **Then** finance and the procurement manager receive a Section 43B(h) tax-
   deduction risk warning with the affected vendors and amounts.
3. **Given** an invoice mismatches its PO on rate by more than tolerance,
   **When** the portal processes it, **Then** it routes to the exceptions
   queue and surfaces the specific mismatched line(s).

---

### User Story 7 - Site supervisor raises a material requisition from his phone (Priority: P3)

Site supervisors today phone or WhatsApp the coordinator with material
needs. The portal lets a site supervisor send a structured request from
WhatsApp (with a photo, a brief description, and a target need-by date), which
appears in the coordinator's queue tagged to the site and project.

**Why this priority**: Improves upstream signal quality but is not required
for the procure-to-pay loop to function.

**Independent Test**: A site supervisor on WhatsApp triggers the requisition
flow, the request appears in the coordinator's queue within sixty seconds,
and the coordinator can link it to an existing RFQ or initiate a new one.

**Acceptance Scenarios**:

1. **Given** a registered site supervisor messages the tenant's WhatsApp
   number with "MR" (or selects "Raise requisition" from a list message),
   **When** the bot prompts for material, quantity, and need-by date, **Then**
   the supervisor's structured replies are captured as a Material Requisition.
2. **Given** a material requisition is created, **When** the coordinator
   opens it, **Then** she can link it to an existing PO, link to an existing
   RFQ in-flight, or start a new RFQ pre-filled from the requisition.

---

### User Story 8 - Short supply, return-to-origin, and debit-note workflow (Priority: P3)

When a GRN records less quantity than the PO (short supply) or material is
rejected on quality at site, the portal drafts a debit note, holds the
matching invoice line from payment, and (if the tenant chooses) opens a
replacement PO linked to the original.

**Why this priority**: Closes a real operational gap, but is rarer than the
main loop and is dependent on US1's GRN flow.

**Independent Test**: Raise a PO for 100 units, record a GRN for 95 units
short-supplied and 5 rejected, and verify that the portal drafts a debit note
covering both, holds payment, and offers a one-click replacement order.

**Acceptance Scenarios**:

1. **Given** a GRN records fewer units than the PO, **When** the GRN is
   saved, **Then** the portal drafts a debit note for the difference and
   places the matching invoice line in "payment hold".
2. **Given** a debit note is drafted, **When** the authorised user reviews it
   and approves, **Then** the debit note is sent to the vendor on WhatsApp +
   email and the payment hold persists until the vendor acknowledges or
   replaces.

---

### User Story 9 - Coordinator productivity and management spend dashboard (Priority: P3)

A live dashboard summarising open RFQs by age, pending follow-ups,
deliveries due today, MSME aging buckets, vendor performance scorecards, and
spend by project / vendor / category. Replaces the manual Excel reports the
manager pulls every Monday.

**Why this priority**: Read-only over data already produced by stories 1–8.
Valuable but not blocking. Will likely be the surface management uses to
justify renewal.

**Independent Test**: After 30 days of usage, the manager can answer any of
five pre-defined operational questions ("how many RFQs older than three days
have no quote?", "which vendors are over MSME day 30?", "what is total spend
on consumables this month versus last?") without opening any other tool.

**Acceptance Scenarios**:

1. **Given** any procurement activity has occurred in the last 30 days,
   **When** the manager opens the dashboard, **Then** the five default
   widgets render within three seconds with current data and drill-throughs.

---

### User Story 10 - Vendor self-service over WhatsApp (Priority: P3)

A vendor messages the tenant's WhatsApp number with "STATUS PO-1042" or
similar and receives a structured reply showing the PO's current state,
dispatch status, invoice status, and payment status — without logging into
anything.

**Why this priority**: Quality-of-life for the vendor side, reduces inbound
coordinator load. Built on top of stories 1, 3, 6.

**Independent Test**: A registered vendor messages a known PO reference and
receives a correct status reply in under sixty seconds, without escalating to
a human.

**Acceptance Scenarios**:

1. **Given** a vendor is opted in and is the assigned vendor on PO-1042,
   **When** they message "STATUS PO-1042", **Then** the bot responds with PO
   status, GRN status, invoice status, and payment status (or scheduled date).

---

### Edge Cases

- A vendor's GSTIN was valid at onboarding but has since become invalid (cancelled
  or suspended). The system MUST refuse to issue new POs to that vendor until
  the GSTIN is re-validated.
- A vendor responds to an RFQ from a phone number not in the vendor master.
  The system MUST hold the message in a triage queue (not auto-attach to the
  RFQ) and notify the coordinator.
- A vendor sends a quotation in a regional script (Hindi / Marathi / Tamil) or
  as a poorly-lit photo. The system MUST attempt extraction with confidence
  scoring and route low-confidence quotes to the coordinator for manual entry.
- The 24-hour WhatsApp service window with a vendor closes mid-RFQ. The system
  MUST switch to utility templates automatically for any further sends and
  surface to the coordinator that templated copy is being used.
- A PO is approved, but the vendor's WhatsApp delivery fails (number changed,
  vendor blocked the business number). The system MUST notify the coordinator
  within five minutes and offer email-only fallback.
- A delivery is partial: 60 units received against a PO for 100. The system
  MUST allow further GRNs against the same PO, maintaining a running fulfilled
  quantity until 100 is reached or the PO is closed early.
- An invoice references a PO from a different financial year. The system MUST
  permit this match but flag it in the audit log.
- The Meta WhatsApp Cloud API is down or throttling. The system MUST queue
  outbound messages, retry with exponential backoff, and surface the outage
  on the operational dashboard. Inbound webhooks MUST be idempotent.
- A coordinator deletes a row in the BOQ after POs have been raised against
  it. The system MUST forbid the delete and offer "deprecate and add new
  line" instead.
- An LLM-extracted quote misreads a unit (kg vs lots, mm vs m). The
  coordinator MUST be able to correct the row in one edit and the correction
  MUST be logged.
- The MD attempts to approve a PO whose vendor's GSTIN went invalid between
  PO draft and approval. The system MUST block approval and surface the
  reason.
- Two coordinators race to issue the same PO. The system MUST enforce optimistic
  concurrency and reject the second send.
- A tenant offboards. Their data MUST be exportable (and on tenant request
  deletable) per DPDPA, with the audit log retained for the legally mandated
  period in encrypted cold storage.

## Requirements *(mandatory)*

### Functional Requirements

#### Tenancy, identity, and onboarding

- **FR-001**: System MUST support an unbounded number of tenants, each with
  isolated data, configuration, branding, and WhatsApp Business Account.
- **FR-002**: System MUST provide a self-serve tenant signup flow that
  collects organisation legal name, GSTIN, registered address, and an admin
  user.
- **FR-003**: System MUST integrate with Meta's WhatsApp Business Cloud API
  directly under a Tech-Provider model, using Meta's Embedded Signup so that
  each tenant ends up owning their own WhatsApp Business Account (WABA) and
  phone number(s).
- **FR-004**: System MUST support a Phase-0 onboarding path via an approved
  Business Solution Provider (BSP) as a fallback when Embedded Signup is
  infeasible for a given tenant, while preserving WABA ownership for later
  migration.
- **FR-005**: System MUST support Google Workspace OAuth as a primary single
  sign-on option for tenant users.
- **FR-006**: System MUST enforce role-based access control with at minimum
  the following roles: Tenant Admin, Procurement Manager, Procurement
  Coordinator, Site Supervisor, Design Coordinator, Managing Director /
  Approver, Finance, Auditor, Vendor (external), Platform Admin.
- **FR-007**: System MUST require multi-factor authentication for any user
  with a finance-sensitive role (Finance, Tenant Admin, Managing Director).
- **FR-008**: Roles MUST be tenant-configurable: a tenant administrator can
  rename roles, define new roles, and edit permission grants within
  platform-defined bounds.

#### Master data

- **FR-010**: System MUST maintain a Vendor Master per tenant with at minimum:
  legal name, GSTIN, PAN, Udyam (MSME) number where applicable, registered
  address, contact persons, WhatsApp phone number(s), email, bank details,
  default payment terms, vendor categories, and DPDPA consent record.
- **FR-011**: System MUST validate GSTIN format and active status before a
  vendor can be set "active" and re-validate periodically.
- **FR-012**: System MUST maintain a Material Master per tenant with at
  minimum: SKU code, description, unit of measure, HSN/SAC code, default
  GST rate, vendor category, and optional brand / specification.
- **FR-013**: System MUST maintain a Project hierarchy per tenant: Project →
  Site → optional Floor / Zone → BOQ Line, with budget aggregated at every
  level.
- **FR-014**: System MUST support importing existing vendor and material
  masters from spreadsheets, with row-level validation reporting before
  persisting.

#### BOQ ingestion and budgeting

- **FR-020**: System MUST accept a BOQ as an Excel (.xlsx) or PDF document.
- **FR-021**: System MUST parse a BOQ into structured line items with at
  minimum: line description, quantity, unit, unit rate, total amount,
  optional HSN/SAC, optional remarks.
- **FR-022**: System MUST present a confirmation screen for any BOQ before
  persisting, listing parsing confidence per line, and require coordinator
  confirmation.
- **FR-023**: System MUST support revisions to a BOQ via manual override
  with a recorded reason; the original BOQ MUST be retained in version
  history.
- **FR-024**: System MUST associate every PO to one or more BOQ lines (a PO
  may consolidate multiple BOQ lines or be partially against one).

#### RFQ → quotation → comparison

- **FR-030**: System MUST allow creating an RFQ from selected BOQ lines,
  with the ability to add ad-hoc items.
- **FR-031**: System MUST broadcast an RFQ to selected vendors over WhatsApp
  using a tenant-approved utility template, and over email as a fallback.
- **FR-032**: System MUST capture inbound vendor quotations from WhatsApp
  (text, image, or PDF) and parse them into structured rows aligned to the
  RFQ lines.
- **FR-033**: System MUST present a quote comparison view with landed cost
  (including GST, freight, payment-term-adjusted), per-line winner highlights,
  vendor responsiveness, and historic-price anchors.
- **FR-034**: System MUST support at least one round of structured
  negotiation per quote with audit-trail capture of the offer / counter-offer
  exchange.

#### Purchase order

- **FR-040**: System MUST generate a tax-compliant PO document per the
  tenant's branding template, populating HSN/SAC, GST breakup (CGST + SGST or
  IGST), delivery terms, payment terms, and Section-43B(h) MSME indicator
  where applicable.
- **FR-040a**: The PO authoring surface MUST present a live-preview pane
  alongside the input form, rendering the branded PO document as fields are
  edited so users can confirm the final artefact without round-tripping
  through PDF generation.
- **FR-040b**: System MUST support composable, named additional-charge
  components on a PO (e.g., Freight & Forwarding, Loading / Unloading,
  Installation, Packing, Transportation, and tenant-defined custom charges)
  added per PO line or per PO header, each carrying its own
  GST-applicability flag and HSN/SAC where chargeable; totals MUST roll up
  into the PO subtotal, GST breakup, and grand total.
- **FR-041**: System MUST route POs for approval through tenant-configured
  rules (amount-based, category-based, project-based, or composite) with
  delegation chains and timeout escalation.
- **FR-042**: System MUST support approval on web (one-click), WhatsApp
  (interactive reply buttons), and email link.
- **FR-043**: System MUST issue the PO to the vendor on WhatsApp (PDF
  attachment) and email simultaneously, recording delivery receipts on both
  channels.
- **FR-044**: System MUST block issuance of a PO when (a) the vendor's GSTIN
  is invalid, (b) the BOQ-line variance limit is breached without approver
  acknowledgement, or (c) the vendor's DPDPA consent is missing or expired.

#### Goods receipt, three-way match, invoice

- **FR-050**: System MUST capture a GRN against a PO with received quantity,
  received-on date, condition notes, and at least one photograph.
- **FR-051**: System MUST support partial and multiple GRNs against the
  same PO until the PO is closed.
- **FR-052**: System MUST ingest vendor invoices from WhatsApp, email, and
  manual upload; extract invoice number, date, IRN, amount, GST breakup,
  HSN-wise totals, and TDS-applicable amounts.
- **FR-053**: System MUST perform a three-way match (PO ↔ GRN ↔ Invoice)
  within tenant-configured tolerances and route mismatches to an exceptions
  queue with the specific mismatched fields enumerated.
- **FR-054**: System MUST compute TDS by section (default 194C for goods /
  works contracts; 194J for professional services; 194Q for purchases above
  the legal threshold) per tenant configuration.

#### Payments

- **FR-060**: System MUST maintain a payment schedule per invoice with
  configurable rules: standard payable date (e.g., PO terms), MSME-43B(h)
  cap, retention holdback, advance / part payment.
- **FR-061**: System MUST generate a bank-prescribed NEFT / RTGS / UPI batch
  file for the tenant's bank (configurable bank format) for any selected set
  of "ready to pay" invoices.
- **FR-062**: System MUST capture the UTR / transaction reference returned by
  the bank against each invoice and mark "paid" only on UTR capture.
- **FR-063**: System MUST surface MSME 43B(h) tax-deduction-risk warnings
  starting on configurable day-N of the 45-day clock (default day 30) to
  Finance and the Procurement Manager.

#### WhatsApp messaging substrate

- **FR-070**: System MUST send all outbound vendor messages either as a
  Meta-approved utility template (when the 24-hour service window is closed)
  or as a free-form service message (when the window is open), preferring
  free-form when permissible for cost reasons.
- **FR-071**: System MUST maintain a per-tenant template library, automatically
  submitting a standard procurement template pack on tenant onboarding for
  Meta approval.
- **FR-072**: System MUST download inbound media (images, PDFs) from Meta's
  signed URL to durable tenant-scoped storage within the URL's validity
  window.
- **FR-073**: System MUST be idempotent on inbound webhook delivery: a
  duplicate webhook MUST not produce a duplicate side-effect.
- **FR-074**: System MUST capture and persist DPDPA consent (timestamp,
  channel, consent text shown, identifier) for any data principal before any
  outbound message is sent; consent withdrawal MUST stop messaging within one
  business day.
- **FR-075**: System MUST support per-tenant phone numbers; multiplexing
  tenants on a shared number is forbidden.

#### Autonomous follow-up agent

- **FR-080**: System MUST run a tenant-configurable agent that, for each
  open PO, decides whether and how to follow up on dispatch, LR copy, and
  invoice milestones based on elapsed time, vendor category SLA, and prior
  responses.
- **FR-081**: The agent MUST stop following up on a milestone once the
  milestone is satisfied; it MUST escalate to a human after a
  tenant-configurable number of unanswered attempts (default 3).
- **FR-082**: The agent MUST attribute every action in the audit log under a
  distinguishable agent identity (e.g., `agent:followup`).
- **FR-083**: An authorised user MUST be able to pause, resume, or override
  the agent on any specific PO or tenant-wide.

#### Quote intelligence

- **FR-090**: System MUST surface, at quote review, for each previously
  purchased SKU: last three prices paid (with vendor, date, project), 90-day
  best price, and a recommended target price.
- **FR-091**: System MUST draft a counter-offer message anchored to a
  historic or comparable price, in the tenant's preferred language and tone,
  editable before send.

#### Variance and analytics

- **FR-100**: System MUST reconcile every PO to BOQ lines and expose a
  variance view per project with on-track / under / over status per line.
- **FR-101**: System MUST expose a coordinator productivity dashboard
  summarising open RFQs by age, pending follow-ups, deliveries due today,
  MSME aging, vendor performance scorecards, and spend by project / vendor /
  category.

#### Short supply, debit notes, RTO

- **FR-110**: System MUST draft a debit note when a GRN records short supply
  or rejection, place the matching invoice line on payment hold, and offer a
  one-click replacement PO that references the original.

#### Audit, governance, security

- **FR-120**: Every state change on Requisition, RFQ, Quotation,
  Negotiation, PO, GRN, Invoice, Debit / Credit Note, Payment, or Approval
  MUST produce an append-only audit log row containing actor, timestamp,
  tenant, entity reference, before, after, source channel, and correlation
  identifier.
- **FR-121**: System MUST encrypt at rest and in transit; bank account
  numbers, PAN, Aadhaar references, and KYC documents MUST be field-encrypted
  with a tenant-scoped key.
- **FR-122**: System MUST keep Indian-tenant data in an India region;
  cross-region replication for disaster recovery is permitted only within
  India unless the tenant explicitly opts out.
- **FR-123**: System MUST support per-tenant data export (machine-readable,
  full history) and per-tenant data deletion (right-to-erasure under DPDPA),
  while preserving the audit log in encrypted form for the legally mandated
  retention period.

#### Areas requiring confirmation from the pilot tenant

- **FR-130**: System MUST require explicit vendor acceptance of a PO before
  the PO is considered "in fulfilment" — [NEEDS CLARIFICATION: should silence
  for N hours after PO delivery be auto-treated as acceptance, and if so what
  is N? Alternative: require an explicit WhatsApp button confirmation from
  the vendor before any follow-up agent activates].
- **FR-131**: System MUST support a delegation chain when an approver is
  unavailable — [NEEDS CLARIFICATION: what is the default chain when the MD
  is the only configured approver above the threshold? Auto-escalate to
  Procurement Manager after how many hours? Hard cap on the delegate's spend
  limit?].
- **FR-132**: System MUST permit raising a debit note for short supply or
  rejection — [NEEDS CLARIFICATION: is a coordinator authorised to issue a
  debit note unilaterally, or does any debit note above a threshold require
  the same approval chain as a PO of that value?].

### Key Entities *(include if feature involves data)*

- **Tenant**: An organisation that has signed up for the platform; owns its
  own users, vendors, projects, configuration, WABA, and brand.
- **User**: A human within a tenant with one or more roles.
- **Role**: A named bundle of permissions; tenant-configurable above a
  platform-defined baseline.
- **Vendor**: A legal entity that sells goods or services to a tenant; has
  one or more contacts, one or more WhatsApp numbers, KYC details, and a
  DPDPA consent record.
- **Material (SKU)**: A purchasable line item with description, unit, HSN/SAC,
  default GST rate, and category.
- **Project**: A piece of work for which procurement is being run; contains a
  BOQ and zero or more Sites / Zones.
- **BOQ Line**: A budgeted line within a project's Bill of Quantities; links
  to zero or more POs.
- **Material Requisition**: A request for material from a Site Supervisor or
  Design Coordinator; precedes (or skips into) an RFQ.
- **RFQ**: A request for quotation from a tenant to one or more vendors,
  composed of one or more lines.
- **Quotation**: A vendor's response to an RFQ, possibly across multiple
  revisions; lines align to RFQ lines.
- **Negotiation Round**: A captured exchange of offer / counter-offer on a
  specific quotation; produces a new Quotation revision.
- **Purchase Order (PO)**: An issued, vendor-acknowledged commitment to buy
  specific quantities at specific prices and terms; links to BOQ lines.
- **Goods Receipt Note (GRN)**: A record of material physically received at
  site against a PO; may be partial.
- **Invoice**: A vendor's bill against one or more POs; carries IRN, GST,
  HSN totals, TDS-applicable amounts.
- **Debit Note / Credit Note**: An adjustment against an invoice for short
  supply, rejection, or correction.
- **Payment**: A scheduled or executed outflow against one or more invoices,
  carrying TDS deductions and a UTR.
- **Approval**: A captured decision by an approver on a PO (or other
  thresholded artefact), with channel, actor, timestamp, outcome, reason.
- **WhatsApp Conversation**: A per-vendor 24-hour service-window tracker and
  message stream.
- **Template**: A Meta-approved WhatsApp message template scoped to a tenant.
- **Audit Log Entry**: Append-only record of any state change on a tracked
  entity.
- **Consent Record**: A DPDPA-grade record of a data principal's consent to
  receive messages, with channel, text, timestamp, and identifier.
- **Configuration**: Tenant-scoped settings for categories, approval rules,
  delegation chains, templates, branding, integrations, and agent autonomy.
- **Integration Credential**: Per-tenant credentials for external services
  (Meta WABA, accounting system, bank file format, LLM provider, OCR).

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A coordinator processes an RFQ end-to-end to PO issuance in
  under thirty minutes of active work time, versus a current baseline of
  approximately two hours.
- **SC-002**: The median time from PO submitted-for-approval to PO approved
  is under one working hour for tenants where the approver is on the
  platform.
- **SC-003**: At least 80 % of vendor-submitted quotes are parsed into the
  structured comparison view without coordinator correction.
- **SC-004**: The autonomous follow-up agent reduces inbound vendor messages
  routed to the coordinator's queue by at least 60 % within 30 days of
  enabling.
- **SC-005**: Three-way-match exception rate (invoices needing manual
  intervention) is under 10 % of total invoices once a tenant has 60 days of
  PO history.
- **SC-006**: 100 % of POs issued have a complete audit trail reconstructable
  without reference to WhatsApp chat history or external spreadsheets.
- **SC-007**: 100 % of POs issued to vendors with valid Udyam numbers have a
  scheduled payment date that respects the Section 43B(h) 45-day cap unless
  finance has acknowledged the tax-deduction-risk warning in writing.
- **SC-008**: Tenant onboarding (including WhatsApp Business Cloud API
  Embedded Signup and standard template pack approval) completes in under 10
  business days for the median tenant.
- **SC-009**: Per-tenant variable monthly cost (WhatsApp messaging + LLM +
  OCR + storage) at the pilot scale of 400 POs / month is under ₹2,500 net
  of GST, leaving headroom for a healthy gross margin.
- **SC-010**: Platform availability for tenant-facing surfaces is at least
  99.5 % monthly, with planned maintenance excluded.
- **SC-011**: Zero cross-tenant data leakage incidents.
- **SC-012**: A new tenant in the same vertical (interiors / construction
  fit-out) can be onboarded with only configuration changes — no new code —
  within two business days of receiving their masters.

## Assumptions

- The pilot tenant runs on Google Workspace; email integration uses Google
  OAuth.
- Vendor interaction in v1 happens in English plus Hindi; additional Indian
  languages will be added in priority order based on tenant request.
- Voice agents (auto-dialling vendors) are out of scope for v1; the messaging
  cadence the pilot tenant described is 15–100 WhatsApp messages per PO over
  its lifecycle, which the follow-up agent in US3 satisfies.
- The pilot tenant does not currently run an ERP or formal procurement
  system; integration is therefore optional in v1 (export to Tally / Zoho is
  a P3 capability, US9 adjacent).
- The pilot tenant accepts WhatsApp button approvals from the MD as a
  binding sign-off; explicit digital signatures are out of scope for v1.
- BOQ documents arrive in Excel or PDF; CAD / DXF native ingestion is out
  of scope for v1.
- Returns where material has already been paid for ("RTO with refund claim")
  are rare and handled by a debit-note + manual refund chase in v1, with full
  refund orchestration deferred to v2.
- Per the WhatsApp feasibility research, direct Meta Cloud API onboarding
  under a Tech-Provider model is feasible and is the default; an approved
  BSP is the fallback for tenants who cannot complete Embedded Signup.
- The pilot tenant has agreed to the deal structure "deliver as a project,
  they use it, then they decide" — meaning the spec must support a 30–60 day
  trial-driven adoption, not a multi-quarter rollout.
- Indian tax / regulatory parameters (TDS sections, MSME 45-day clock under
  Section 43B(h), e-invoice IRN thresholds, GSTIN format and validation) are
  current as of the spec date and configurable to track future changes.

## Clarifications

### Session 2026-05-14 (initial author)

This spec was authored from a long-form discovery conversation with the
pilot tenant plus competitive and feasibility research. The conversation
established the following defaults, recorded here for traceability:

- Multi-tenant SaaS, retained as platform IP, with the intent to scale beyond
  the pilot tenant.
- Direct Meta WhatsApp Business Cloud API integration is the chosen path
  (Tech-Provider model with Embedded Signup), with BSP fallback for tenants
  unable to complete Embedded Signup.
- Voice agents are not in v1; "15–100 calls" mentioned in early notes was
  clarified to mean "15–100 WhatsApp messages" over the lifetime of a PO.
- Payments are orchestrated within the platform (file generation, scheduling,
  MSME clock); execution remains with the tenant's bank.
- Returns / debit notes / short-supply handling are in scope; full refund
  orchestration is deferred.
- The pilot deal structure is "build → trial → decide". The spec therefore
  optimises for the trial demonstrating end-to-end value rather than a
  staged multi-year rollout.

Three open questions remain and are tagged in the requirements with
`[NEEDS CLARIFICATION]` (FR-130, FR-131, FR-132). These will be resolved by
the pilot tenant before `/speckit-plan` is run.
