# API Contract Overview

**Spec**: [../spec.md](../spec.md) · **Plan**: [../plan.md](../plan.md)

This document maps the public REST surface of the platform. The detailed
OpenAPI definition lives at `backend/openapi.yaml` and is the source of
truth for client code generation. This file describes the contract at the
resource level.

## Conventions

- Base URL: `https://api.procurement-portal.example/v1`
- Auth: Bearer JWT issued by the platform IdP. `Authorization: Bearer
  <token>`. The token carries `tenant_id` and `user_id` claims; the API
  derives `app.current_tenant` from the JWT.
- All endpoints are tenant-scoped; cross-tenant requests are rejected
  before reaching the handler.
- IDs are UUIDv7.
- Pagination: cursor-based via `?cursor=<opaque>&limit=N` (max 100).
- Errors: RFC 9457 (Problem Details) with `type`, `title`, `status`,
  `detail`, `instance`, plus a platform-specific `errors[]` array for
  field-level validation.
- Idempotency: every mutating endpoint accepts an `Idempotency-Key`
  header; duplicate keys within 24 hours return the original response.

## Resource map (illustrative; not exhaustive)

| Resource                | Endpoints                                                                                                                          |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `tenants` (admin only)  | `POST /tenants`, `GET /tenants/{id}`, `PATCH /tenants/{id}`                                                                        |
| `users`                 | `GET /users`, `POST /users`, `PATCH /users/{id}`, `POST /users/{id}/invite`                                                        |
| `roles`                 | `GET /roles`, `POST /roles`, `PATCH /roles/{id}`                                                                                   |
| `vendors`               | `GET /vendors`, `POST /vendors`, `PATCH /vendors/{id}`, `POST /vendors/{id}/validate-gstin`                                        |
| `vendor-contacts`       | `GET /vendors/{id}/contacts`, `POST /vendors/{id}/contacts`                                                                        |
| `materials`             | `GET /materials`, `POST /materials`, `POST /materials/bulk-import`                                                                 |
| `projects`              | `GET /projects`, `POST /projects`, `GET /projects/{id}`, `PATCH /projects/{id}`                                                    |
| `project-nodes`         | `GET /projects/{id}/nodes`, `POST /projects/{id}/nodes`                                                                            |
| `boq`                   | `POST /projects/{id}/boq/import`, `GET /boq/{id}`, `POST /boq/{id}/confirm`, `GET /boq/{id}/lines`                                 |
| `material-requisitions` | `GET /material-requisitions`, `POST /material-requisitions`, `POST /material-requisitions/{id}/link`                               |
| `rfqs`                  | `GET /rfqs`, `POST /rfqs`, `POST /rfqs/{id}/broadcast`, `GET /rfqs/{id}/comparison`                                                |
| `quotations`            | `GET /quotations`, `POST /quotations/{id}/accept`, `POST /quotations/{id}/counter`                                                 |
| `approval-rules`        | `GET /approval-rules`, `POST /approval-rules`, `PATCH /approval-rules/{id}`                                                        |
| `approval-requests`     | `GET /approval-requests`, `POST /approval-requests/{id}/decide`                                                                    |
| `purchase-orders`       | `GET /pos`, `POST /pos`, `POST /pos/{id}/submit-for-approval`, `POST /pos/{id}/issue`, `POST /pos/{id}/cancel`, `GET /pos/{id}/audit` |
| `grns`                  | `POST /pos/{id}/grns`, `GET /grns/{id}`, `PATCH /grns/{id}`                                                                        |
| `invoices`              | `POST /invoices`, `GET /invoices`, `POST /invoices/{id}/match`, `POST /invoices/{id}/exception`, `POST /invoices/{id}/schedule`    |
| `debit-notes`           | `POST /debit-notes`, `GET /debit-notes`, `POST /debit-notes/{id}/issue`                                                            |
| `payments`              | `POST /payment-batches`, `GET /payment-batches`, `POST /payment-batches/{id}/mark-paid`                                            |
| `dashboards`            | `GET /dashboards/coordinator`, `GET /dashboards/variance/{projectId}`, `GET /dashboards/finance-aging`                             |
| `whatsapp-templates`    | `GET /whatsapp/templates`, `POST /whatsapp/templates/sync`                                                                         |
| `agent-runs`            | `GET /agent-runs`, `POST /agent-runs/{id}/pause`, `POST /agent-runs/{id}/resume`                                                   |
| `audit`                 | `GET /audit?entity_kind=&entity_id=&from=&to=`                                                                                     |
| `webhooks`              | `POST /webhooks/whatsapp` (Meta inbound), `POST /webhooks/bank` (UTR callback)                                                     |

## Key contract notes

- `POST /rfqs/{id}/broadcast` is fire-and-forget: it enqueues per-vendor
  send jobs and returns `202 Accepted`. Per-vendor status surfaces as
  `rfq_vendor.delivery_state`.
- `POST /pos/{id}/issue` is the canonical "money-affecting" endpoint and
  enforces all guards: GSTIN active, consent active, approval approved,
  BOQ variance acknowledged. It returns `409 Conflict` if any guard fails,
  with the specific failure listed in `errors[]`.
- `POST /invoices/{id}/match` triggers the three-way match. Result is
  returned synchronously for small invoices and asynchronously (via an
  Idempotency-Key-keyed `match_result` field) for invoices with > 100
  lines.
- `POST /webhooks/whatsapp` MUST be idempotent: dedup is keyed on the
  Meta `messages[].id` (24-hour Redis TTL). Returns 200 within 5 seconds
  regardless of downstream work, which is handed off to the worker tier.
- `POST /webhooks/bank` accepts a UTR per pending payment entry; the
  body schema is bank-specific and registered per tenant.

## Read-only audit endpoint

`GET /audit` is the platform's single source for compliance review. It
respects role-based filtering: an Auditor sees all entities, a
Coordinator sees only entities she touched. Output is the full
`audit_log_entry` row stream, cursor-paginated.
