# terms-receiver-v6 — Service flow

## Processing sequence

1. Verify the HMAC over the original request bytes, parse the envelope and validate its status and identifier. Completed envelopes enter the transactional agreement path.
2. Resolve the template mapping and check bans and existing agreements. Publish applicable notifications after the transaction. A successful callback alone does not prove downstream delivery.

## Failure at the boundary

A callback can be acknowledged without creating a new agreement. Check completion status, template mapping, ban and prior agreement using only the authorized case reference.

Compare callback time, normalized envelope reference, transaction result and notification delivery. Preserve neither the signed XML nor its signature in shared logs.

## References and evidence

- [src/receiver.service.ts](../src/receiver.service.ts) · [src/receiver.controller.ts](../src/receiver.controller.ts) · [src/integrations.ts](../src/integrations.ts)
- [L1 troubleshooting guide](runbook-09-l1-troubleshooting.md)
