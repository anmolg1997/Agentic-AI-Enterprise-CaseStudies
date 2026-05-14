# Quickstart: Validating User Story 1 End-to-End

**Spec**: [spec.md](./spec.md) · **Plan**: [plan.md](./plan.md)

This quickstart is the executable validation of the MVP. If a developer
can run this script-by-script against a freshly deployed environment and
the assertions pass, User Story 1 is considered shippable.

## Prerequisites

- A clean environment of the platform deployed to AWS `ap-south-1`.
- A test Meta Business App in development mode bound to the platform's
  Tech-Provider configuration; one test WhatsApp Business phone number
  allocated for the test tenant.
- Two test mobile numbers configured in Meta as WhatsApp recipients
  (these stand in for "MD" and "Vendor A" during the test).
- Tenant-test seed: a small material master, two vendors with valid
  test GSTINs, and a BOQ fixture (`fixtures/boq-100-lines.xlsx`).

## Steps

### 1. Onboard the test tenant
- Run the onboarding API to create the tenant, attach the test WABA,
  and submit the standard template pack.
- **Assert**: all standard templates are `approved` within the Meta
  test-mode window. The tenant appears in `GET /tenants` with status
  `trial`.

### 2. Seed masters
- Bulk-import the test material master via `POST /materials/bulk-import`.
- Create the two test vendors via `POST /vendors` and validate their
  GSTINs via `POST /vendors/{id}/validate-gstin`.
- Capture explicit DPDPA consent for each vendor's primary phone (this
  test environment fakes the consent UI but writes a real
  `consent_record`).
- **Assert**: each vendor has `gstin_status='active'`, `is_msme` set
  correctly, and an active `consent_record`.

### 3. Import the BOQ
- `POST /projects` with the test project metadata.
- `POST /projects/{id}/boq/import` uploading `fixtures/boq-100-lines.xlsx`.
- **Assert**: parsing returns ≥ 95 % confidence on at least 80 lines and
  a confirmation screen is presented. Confirm the BOQ via
  `POST /boq/{id}/confirm`.

### 4. Raise an RFQ
- Pick five BOQ lines and create an RFQ to both vendors via `POST /rfqs`.
- Broadcast via `POST /rfqs/{id}/broadcast`.
- **Assert**: both vendors receive the RFQ utility template on their
  test WhatsApp numbers; `rfq_vendor.delivery_state` becomes `delivered`
  within 60 seconds.

### 5. Receive quotes
- From the vendor test numbers, reply with one quote each — one as
  typed text, one as an uploaded PDF (`fixtures/quote-vendor-b.pdf`).
- **Assert**: both quotes appear in the comparison view within 5
  minutes, both parsed into structured rows with confidence scores.
  The comparison view highlights the lower landed-cost row.

### 6. Negotiate one round and accept
- Click "Counter" on the higher quote with a target rate; the platform
  sends a WhatsApp counter-offer to that vendor.
- The vendor (test) replies with an updated rate.
- Accept the winning quote via `POST /quotations/{id}/accept`.
- **Assert**: a new `quotation` row version is created; the accepted
  quotation drafts a PO automatically.

### 7. Approve
- Submit the draft PO for approval. Approval rule directs to the test
  "MD" number above ₹50 000.
- The MD test number receives an interactive WhatsApp message and taps
  Approve.
- **Assert**: PO status moves to `approved` within seconds; audit log
  records `channel='whatsapp'` on the decision.

### 8. Issue
- `POST /pos/{id}/issue`.
- **Assert**: vendor receives the PO PDF on WhatsApp and on email;
  `whatsapp_message.delivery_status='delivered'` and email delivery
  receipt captured.

### 9. Vendor acknowledges
- The vendor test number taps the "Acknowledge" button in the PO
  message.
- **Assert**: PO `acknowledged_at` is set; follow-up agent is enabled
  for the PO.

### 10. Capture a GRN
- The "site supervisor" number messages "GRN PO-… 100 units received"
  with a photo (`fixtures/grn-site-photo.jpg`).
- **Assert**: a GRN row is created against the PO with the photo
  attached; the PO line `fulfilled_quantity` updates.

### 11. Process the invoice
- The vendor sends the invoice PDF (`fixtures/invoice-vendor-a.pdf`).
- The platform extracts and runs `POST /invoices/{id}/match`.
- **Assert**: three-way match passes within tolerance; TDS computed by
  vendor's `default_tds_section`; invoice moves to `matched`.

### 12. Schedule payment
- `POST /invoices/{id}/schedule` with a date that respects the MSME
  43B(h) window.
- Generate a bank batch file via `POST /payment-batches`.
- Capture the UTR via the bank webhook stub.
- **Assert**: invoice moves to `paid` after UTR capture; the PO is now
  fully closed.

### 13. Reconstruct from audit
- `GET /audit?entity_kind=purchase_order&entity_id=<po_id>`.
- **Assert**: every step above is present in the log, including channel
  and actor.

## Pass / fail

The quickstart passes if and only if all 13 steps succeed without
human intervention beyond the explicit test-tenant inputs, and every
assertion holds. Any failure documents a defect in the MVP and blocks
shipping User Story 1.
