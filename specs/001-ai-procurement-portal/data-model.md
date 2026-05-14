# Phase 1 Data Model: AI-Native Procurement Portal

**Spec**: [spec.md](./spec.md) · **Plan**: [plan.md](./plan.md)

This document enumerates the domain entities, their relationships, and the
invariants the schema MUST enforce. Field lists are illustrative, not
exhaustive; the authoritative schema lives in migrations under
`backend/migrations/`.

## Conventions

- Every tenant-scoped table has a non-nullable `tenant_id uuid` column.
- Postgres row-level security (RLS) is enabled on every tenant-scoped
  table; the session variable `app.current_tenant` is set on every
  connection.
- Primary keys are UUIDv7 (`time-ordered`) so that recent rows cluster.
- All money fields are `numeric(18,2)` in INR unless noted.
- All timestamps are `timestamptz` and stored in UTC; display layer
  applies tenant locale.
- Soft deletes are forbidden on financial entities. Reversal is captured
  as a new row with `reverses_id`.
- `audit_log_entry` is append-only and never updated.
- Field-encrypted fields are marked with **🔐**.

## 1. Tenancy & identity

### `tenant`
| field            | type          | notes                                                                                  |
| ---------------- | ------------- | -------------------------------------------------------------------------------------- |
| `id`             | uuid PK       | UUIDv7                                                                                 |
| `legal_name`     | text          | required                                                                               |
| `gstin`          | text          | unique per active tenant                                                               |
| `udyam_number`   | text          | optional                                                                               |
| `region`         | text          | default `ap-south-1`                                                                   |
| `status`         | text          | `trial` / `active` / `suspended` / `offboarded`                                        |
| `currency`       | text          | default `INR`                                                                          |
| `created_at`     | timestamptz   |                                                                                        |
| `subscription`   | jsonb         | plan, billing-cycle, seats                                                             |
| `whatsapp_waba`  | jsonb         | per-tenant Meta WABA reference + phone-number IDs                                      |

### `user`
| field         | type    | notes                                          |
| ------------- | ------- | ---------------------------------------------- |
| `id`          | uuid PK |                                                |
| `tenant_id`   | uuid FK |                                                |
| `email`       | text    | unique per tenant                              |
| `name`        | text    |                                                |
| `phone`       | text    | optional, E.164                                |
| `status`      | text    | `invited` / `active` / `disabled`              |
| `mfa_enabled` | bool    | required `true` for finance-sensitive roles    |

### `role`, `user_role`, `permission_grant`
- `role`: tenant-defined name + description.
- `user_role`: many-to-many with `user`.
- `permission_grant`: role → permission key (platform-defined enumeration).

### `consent_record` (DPDPA)
- `tenant_id`, `data_principal_phone` / `data_principal_email`, `consent_text_hash`,
  `channel`, `granted_at`, `withdrawn_at`, `evidence_blob_ref`.
- Outbound messaging is gated by an active (not withdrawn) consent.

## 2. Master data

### `vendor`
| field                       | type        | notes                                          |
| --------------------------- | ----------- | ---------------------------------------------- |
| `id`                        | uuid PK     |                                                |
| `tenant_id`                 | uuid FK     |                                                |
| `legal_name`                | text        | required                                       |
| `gstin`                     | text        | validated format + status                      |
| `gstin_status`              | text        | `active` / `suspended` / `cancelled` / `unknown` |
| `gstin_last_checked_at`     | timestamptz |                                                |
| `pan`                       | **🔐** text |                                                |
| `udyam_number`              | text        | nullable; presence marks MSME                  |
| `is_msme`                   | bool        | derived from `udyam_number`                    |
| `default_tds_section`       | text        | `194C` / `194J` / `194Q` / `none`              |
| `default_payment_terms_days` | int        |                                                |
| `categories`                | text[]      | references `vendor_category`                   |
| `bank_account`              | **🔐** jsonb | name, account #, IFSC                         |
| `status`                    | text        | `active` / `hold` / `blacklisted`              |

### `vendor_contact`
- One vendor has many contacts; each contact has `phone` (E.164) and
  optional `email`, `role`, and per-contact consent reference.

### `material` (SKU master)
- `tenant_id`, `code`, `description`, `unit`, `hsn_sac`, `default_gst_rate`,
  `category`, `embedding vector(1536)` for similarity retrieval.

### `vendor_category`
- Tenant-defined groups (e.g., consumables, electrical, wooden / mica / ply,
  sanitary, modular furniture, chairs, carpets). Carries default SLAs used
  by the follow-up agent.

## 3. Projects & BOQ

### `project`
- `tenant_id`, `name`, `code`, `client_name`, `status`, `start_date`,
  `target_end_date`.

### `project_node`
- A site / floor / zone in a project's hierarchy. Self-referential
  `parent_id`. Path materialised as `ltree` for fast roll-ups.

### `boq`
- `project_id`, `version`, `source_file_ref`, `imported_by`, `imported_at`,
  `status` (`draft` / `confirmed` / `superseded`).

### `boq_line`
| field          | type    | notes                                  |
| -------------- | ------- | -------------------------------------- |
| `id`           | uuid PK |                                        |
| `boq_id`       | uuid FK |                                        |
| `project_node_id` | uuid FK | leaf of project hierarchy            |
| `description`  | text    |                                        |
| `material_id`  | uuid FK | optional once SKU is identified         |
| `unit`         | text    |                                        |
| `quantity`     | numeric |                                        |
| `unit_rate`    | numeric |                                        |
| `amount`       | numeric | derived                                 |
| `parse_confidence` | numeric |                                     |
| `status`       | text    | `active` / `deprecated`                |
| `notes`        | text    |                                        |

### Invariants
- A `boq_line` MUST NOT be hard-deleted once any `po_line` references it;
  use `status='deprecated'`.
- Sum of `po_line.quantity` linked to a `boq_line` against `boq_line.quantity`
  produces the variance computed in US5.

## 4. Requisitions, RFQs, quotations, negotiations

### `material_requisition`
- `tenant_id`, `project_id`, `project_node_id`, `raised_by_user_id` /
  `raised_by_phone`, `created_via` (`web` / `whatsapp`), `status`
  (`new` / `linked` / `closed`), and one or more `material_requisition_line`
  children.

### `rfq`
| field        | type    | notes                                  |
| ------------ | ------- | -------------------------------------- |
| `id`         | uuid PK |                                        |
| `tenant_id`  | uuid FK |                                        |
| `project_id` | uuid FK |                                        |
| `reference`  | text    | tenant-readable, e.g., `RFQ-2026-0432` |
| `status`     | text    | `draft` / `broadcast` / `closed`       |
| `valid_till` | timestamptz |                                    |

### `rfq_line`
- `rfq_id`, `boq_line_id` (nullable), `description`, `quantity`, `unit`,
  `target_rate` (nullable), `notes`.

### `rfq_vendor`
- Many-to-many `rfq` ↔ `vendor` with per-vendor `sent_at`, `delivery_state`
  (`queued` / `delivered` / `read` / `failed`), `quotation_id` (back-fill on
  first matching response).

### `quotation`
| field         | type    | notes                                   |
| ------------- | ------- | --------------------------------------- |
| `id`          | uuid PK |                                         |
| `tenant_id`   | uuid FK |                                         |
| `rfq_id`      | uuid FK |                                         |
| `vendor_id`   | uuid FK |                                         |
| `version`     | int     | starts at 1, increments per negotiation |
| `received_at` | timestamptz |                                     |
| `valid_till`  | timestamptz |                                     |
| `payment_terms_days` | int |                                       |
| `delivery_terms` | text |                                        |
| `source_message_ref` | uuid FK | inbound WhatsApp message         |
| `extraction_confidence` | numeric |                                |

### `quotation_line`
- `quotation_id`, `rfq_line_id`, `unit_rate`, `quantity`, `discount_pct`,
  `gst_rate`, `freight`, `landed_unit_cost` (derived), `notes`.

### `negotiation_round`
- `quotation_id`, `from_user_id`, `proposed_unit_rate`, `proposed_terms`,
  `sent_at`, `responded_at`, `outcome` (`countered` / `accepted` /
  `rejected`), `next_quotation_id` (back-fill on counter).

## 5. Approvals

### `approval_request`
| field             | type    | notes                                  |
| ----------------- | ------- | -------------------------------------- |
| `id`              | uuid PK |                                        |
| `tenant_id`       | uuid FK |                                        |
| `target_kind`     | text    | `po` / `debit_note` / `payment_batch`  |
| `target_id`       | uuid    |                                        |
| `rule_id`         | uuid FK | resolved rule                          |
| `current_step`    | int     |                                        |
| `status`          | text    | `pending` / `approved` / `rejected` / `escalated` / `expired` |
| `submitted_by`    | uuid FK |                                        |
| `submitted_at`    | timestamptz |                                    |
| `decided_at`      | timestamptz |                                    |
| `channel_used`    | text    | `web` / `whatsapp` / `email`           |
| `reason`          | text    | rejection / escalation reason          |

### `approval_step`
- Children of `approval_request`. Each captures a single approver's decision
  with channel, signature evidence (e.g., WhatsApp message ID), and
  timestamp.

### `approval_rule`
- Tenant configuration. Specifies amount thresholds, applicable scopes
  (project / category / vendor / cost-centre), the approver chain, timeout
  per step, and escalation behaviour.

## 6. Purchase orders, GRN, invoice, payment

### `purchase_order`
| field                | type    | notes                                    |
| -------------------- | ------- | ---------------------------------------- |
| `id`                 | uuid PK |                                          |
| `tenant_id`          | uuid FK |                                          |
| `project_id`         | uuid FK |                                          |
| `vendor_id`          | uuid FK |                                          |
| `reference`          | text    | unique per tenant                        |
| `quotation_id`       | uuid FK | nullable for ad-hoc POs                  |
| `status`             | text    | `draft` / `pending_approval` / `approved` / `issued` / `partially_received` / `closed` / `cancelled` |
| `subtotal`           | numeric |                                          |
| `total_gst`          | numeric |                                          |
| `grand_total`        | numeric |                                          |
| `payment_terms_days` | int     |                                          |
| `delivery_terms`     | text    |                                          |
| `expected_dispatch_date` | date |                                         |
| `expected_delivery_date` | date |                                         |
| `issued_at`          | timestamptz |                                      |
| `acknowledged_at`    | timestamptz |                                      |
| `is_msme_vendor_snapshot` | bool | snapshot at PO time                    |

### `po_line`
- `po_id`, `boq_line_id` (nullable), `material_id` (nullable),
  `description`, `quantity`, `unit`, `unit_rate`, `gst_rate`, `amount`,
  `fulfilled_quantity` (derived from GRNs).

### `grn`
| field             | type    | notes                                  |
| ----------------- | ------- | -------------------------------------- |
| `id`              | uuid PK |                                        |
| `tenant_id`       | uuid FK |                                        |
| `po_id`           | uuid FK |                                        |
| `received_at`     | timestamptz |                                    |
| `recorded_by`     | uuid FK |                                        |
| `is_partial`      | bool    |                                        |
| `condition_notes` | text    |                                        |
| `photo_refs`      | jsonb   | array of object-store refs              |

### `grn_line`
- `grn_id`, `po_line_id`, `received_quantity`, `accepted_quantity`,
  `rejected_quantity`, `notes`.

### `invoice`
| field            | type    | notes                                  |
| ---------------- | ------- | -------------------------------------- |
| `id`             | uuid PK |                                        |
| `tenant_id`      | uuid FK |                                        |
| `vendor_id`      | uuid FK |                                        |
| `irn`            | text    | e-invoice reference                    |
| `invoice_number` | text    | vendor's own                           |
| `invoice_date`   | date    |                                        |
| `received_at`    | timestamptz |                                    |
| `subtotal`       | numeric |                                        |
| `total_gst`      | numeric |                                        |
| `grand_total`    | numeric |                                        |
| `tds_section`    | text    | computed                                |
| `tds_amount`     | numeric | computed                                |
| `status`         | text    | `received` / `matched` / `exception` / `scheduled` / `paid` |
| `match_result`   | jsonb   | line-by-line three-way match summary    |

### `invoice_line`, `invoice_po_link`
- An invoice line links to PO lines via `invoice_po_link`. Many-to-many to
  allow consolidated invoices.

### `debit_note` / `credit_note`
- `tenant_id`, `vendor_id`, `against_invoice_id` (debit) or
  `against_po_id` (credit), `reason`, `amount`, `status`,
  `reverses_id` if a correction.

### `payment_schedule`
- `invoice_id`, `scheduled_date`, `amount`, `tds_deducted`, `holdback`,
  `status` (`scheduled` / `batched` / `paid` / `failed`).

### `payment_batch` / `payment_entry`
- A batch contains many entries (`invoice_id`, `vendor_id`, `amount`,
  `utr` once captured). The bank file is generated from the batch.

### Invariants
- A PO is `issuable` only when (a) vendor GSTIN status is `active`,
  (b) consent for the vendor's primary phone is active, (c) any breaching
  BOQ variance has approver acknowledgement, (d) the approval request is
  `approved`.
- An invoice is `scheduled` only when its three-way match is within
  tolerance OR an exception has been resolved by an authorised user.
- A payment for an MSME vendor cannot be scheduled past 45 days from the
  invoice acceptance unless an explicit Section 43B(h) acknowledgement is
  attached.

## 7. WhatsApp substrate

### `whatsapp_phone_number`
- One-or-more per tenant; `meta_phone_number_id`, `display_name`,
  `quality_rating`, `tier`, `verified_business`.

### `whatsapp_template`
- Per-tenant; `name`, `category` (utility / authentication; marketing
  forbidden), `language`, `body_text`, `variables`, `meta_status`
  (`approved` / `pending` / `rejected`), `last_updated_at`.

### `whatsapp_conversation`
- `tenant_id`, `vendor_contact_id`, `service_window_opened_at`,
  `service_window_expires_at`. Updated on every inbound. Used by the
  send-time policy to choose template vs. free-form.

### `whatsapp_message`
| field                | type    | notes                                  |
| -------------------- | ------- | -------------------------------------- |
| `id`                 | uuid PK |                                        |
| `tenant_id`          | uuid FK |                                        |
| `conversation_id`    | uuid FK |                                        |
| `direction`          | text    | `inbound` / `outbound`                 |
| `meta_message_id`    | text    | unique per Meta App                    |
| `template_id`        | uuid FK | nullable                               |
| `payload`            | jsonb   | redacted of PII for logs               |
| `media_refs`         | jsonb   | object-store keys (downloaded sync.)   |
| `actor`              | text    | `user:<id>` / `agent:<name>` / `vendor` |
| `correlation_id`     | uuid    | ties to PO / RFQ / GRN                 |
| `delivery_status`    | text    | `queued` / `sent` / `delivered` / `read` / `failed` |
| `created_at`         | timestamptz |                                    |

## 8. Agents, automation, configuration

### `agent_run`
- `tenant_id`, `agent` (`followup` / `quote_intel` / `negotiation_prep`),
  `subject_kind`, `subject_id`, `started_at`, `finished_at`, `status`,
  `tokens_input`, `tokens_output`, `model`, `cache_hit_pct`, `cost_estimate`.

### `agent_action`
- Granular actions an agent took during a run (e.g., "sent template
  dispatch-followup-v2", "updated PO expected_dispatch_date to YYYY-MM-DD").
- Every `agent_action` produces a corresponding `audit_log_entry`.

### `tenant_setting`
- A namespaced config bag per tenant: approval rules, agent autonomy
  ceilings, vendor-category SLAs, language preferences, branding,
  integration credentials (encrypted), feature flags.

## 9. Audit

### `audit_log_entry`
| field             | type    | notes                                  |
| ----------------- | ------- | -------------------------------------- |
| `id`              | uuid PK |                                        |
| `tenant_id`       | uuid FK |                                        |
| `at`              | timestamptz |                                    |
| `actor`           | text    | `user:<id>` / `agent:<name>` / `system` |
| `entity_kind`     | text    |                                        |
| `entity_id`       | uuid    |                                        |
| `action`          | text    | e.g., `po.issued` / `invoice.matched` / `vendor.gstin_suspended` |
| `before`          | jsonb   |                                        |
| `after`           | jsonb   |                                        |
| `channel`         | text    | `web` / `whatsapp` / `email` / `agent` / `system` |
| `correlation_id`  | uuid    |                                        |

### Invariants
- Insert-only; UPDATE / DELETE forbidden at the role level.
- Indexed on `(tenant_id, at desc)` and `(entity_kind, entity_id, at desc)`.

## 10. Cross-cutting indexes & retention

- All tenant-scoped tables: `(tenant_id, status, created_at desc)` where
  status is a filter column.
- `whatsapp_message`: `(tenant_id, conversation_id, created_at desc)`.
- `audit_log_entry`: partitioned monthly; partitions older than 12 months
  moved to cold storage but retained for the legally mandated period.
- `consent_record`: never deleted; withdrawal is captured by setting
  `withdrawn_at`, not by deletion.
