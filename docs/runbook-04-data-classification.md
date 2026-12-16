# terms-receiver-v6 — Data flow and classification

## Personally identifiable information (PII)

**Signing callbacks.** The receiver processes signed DocuSign XML containing an envelope identifier, status and, when supplied, signer email and template name. A completion event can link a member to a specific agreement or tax-form template. [receiver.controller.ts](../src/receiver.controller.ts) · [receiver.service.ts](../src/receiver.service.ts)

**Handling.** Classify that association and the raw callback as restricted legal PII. Reconcile using an authorized envelope reference and status. Omit signer addresses and XML from general incident logs.

## Data in motion

Verify the HMAC over the original request bytes, parse the envelope and validate its status and identifier. Completed envelopes enter the transactional agreement path. Resolve the template mapping and check bans and existing agreements. Publish applicable notifications after the transaction. A successful callback alone does not prove downstream delivery.

| Boundary | Data or operation | Handling |
| --- | --- | --- |
| Business data | Envelope identifiers, signer email, template and agreement status | Restricted legal acceptance and personal data. |
| Raw callback and shared terms storage | Signed XML at ingress, envelope ID, completion and agreement rows in storage | Keep signer information private. Preserve input bytes only within the approved verification or case process. |
| Bus publication | Completion and agreement notifications with member or envelope references | Treat outbound acceptance evidence as restricted even after the callback is acknowledged. |
| Diagnostic record | Time, operation, status and redacted correlation reference | Internal operational data. Restrict access to any identifier that can be joined back to a person. |
| Authentication boundary | Credentials, tokens and signed capabilities used by this workload | Restricted. Keep values out of URLs shared for support, exports and scan evidence. |

## Persistence and disclosure

The receiver verifies numbered DocuSign signatures against the configured HMAC keys using a timing-safe comparison. Outbound API calls use a separate machine token.

Use the classifications above as engineering handling guidance. The data owner supplies the applicable retention period and deletion schedule for each production store and export.

## References and evidence

- [prisma/schema.prisma](../prisma/schema.prisma) · [src/receiver.service.ts](../src/receiver.service.ts) · [src/receiver.controller.ts](../src/receiver.controller.ts) · [src/integrations.ts](../src/integrations.ts)
- [Architecture diagram](runbook-02-architecture.md)
- [Backup, recovery and disaster recovery](runbook-11-backup-recovery-dr.md)
