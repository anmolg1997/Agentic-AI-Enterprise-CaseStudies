# Contract: WhatsApp Inbound Webhook

**Spec**: [../spec.md](../spec.md)

This endpoint receives all inbound events from Meta's WhatsApp Business
Cloud API across all tenants. It is the single most critical inbound
surface in the platform.

## Endpoint

`POST /webhooks/whatsapp`

Configured in the platform's Meta App. Verification handshake at
`GET /webhooks/whatsapp` (Meta's `hub.challenge` echo).

## Authentication

- Verify the `X-Hub-Signature-256` HMAC against the platform's Meta App
  secret. Reject if absent or invalid.
- The handler MUST NOT trust any tenant identifier from the request
  body; tenant is derived from the embedded `entry[].id` (WABA ID) and
  `changes[].value.metadata.phone_number_id`, looked up against
  `whatsapp_phone_number`.

## Latency contract

- Respond `200 OK` within **5 seconds** regardless of downstream work.
- Heavy work (media download, LLM extraction, agent invocation) is
  handed off to a worker queue.

## Idempotency

- Each `entry[].changes[].value.messages[].id` is the dedup key.
- Maintain a 24-hour Redis set per platform Meta App.
- A duplicate ID is acknowledged with 200 but produces no side effect.

## Message kinds handled

- **`messages.text`**: inbound free-form vendor / site-staff text. Routed
  to the conversation tied to `from`.
- **`messages.image` / `messages.document`**: media — URL is short-lived;
  fetch with the platform's system-user token and persist to tenant-
  scoped object storage within the 5-minute TTL.
- **`messages.interactive`** (button_reply / list_reply): used for MD
  approvals, vendor PO acknowledgements, and site GRN flow.
- **`messages.location`**: used for site verification.
- **`statuses`**: delivery / read / failed for outbound messages. Update
  the corresponding `whatsapp_message.delivery_status`.

## Conversation-window tracking

On every inbound:

1. Look up `(tenant_id, vendor_contact_id)` → `whatsapp_conversation`.
2. Set `service_window_expires_at = now + 24h`.
3. Persist a `whatsapp_message` row with `direction='inbound'`.
4. Enqueue a `process_inbound_message` job carrying the message ID.

## Downstream routing

The worker tier reads the inbound message and dispatches based on:

| Trigger                                         | Action                                                                             |
| ----------------------------------------------- | ---------------------------------------------------------------------------------- |
| Reply to an RFQ template (correlation present)  | Run quote-extraction agent against the message + media; attach to the RFQ vendor.  |
| Reply to a follow-up message                    | Run intent classifier; update PO state (dispatched / LR shared / invoice shared).  |
| Interactive reply on PO approval (MD)           | Decide the approval and notify the coordinator.                                    |
| Interactive reply on PO acknowledgement (vendor) | Mark PO `acknowledged`.                                                            |
| Text from a known site supervisor               | Open or continue a Material Requisition flow.                                       |
| Text from an unknown number                     | Park into triage queue, notify coordinator.                                         |
| Status `failed`                                 | Surface to coordinator; offer email-only fallback for the affected outbound.       |

## Audit

Every inbound produces an `audit_log_entry` with `channel='whatsapp'` and
the correlation identifier set to the related PO / RFQ / GRN when
inferred. Even messages parked into triage are logged.

## Error handling

- Signature failure → 401, no body, no log of payload (only header
  fingerprints).
- Unknown WABA ID → 404, alerted to operations (Meta has routed to us
  without a matching tenant).
- Internal failure after acknowledgement → message is in the queue;
  retried by the worker tier with exponential backoff. Dead-letter
  after N tries with operator alert.
