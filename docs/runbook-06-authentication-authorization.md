# terms-receiver-v6 — Authentication and authorization

## Trust decision

The receiver verifies numbered DocuSign signatures against the configured HMAC keys using a timing-safe comparison. Outbound API calls use a separate machine token.

## Verification

For an authorized test identity, compare the requested operation, caller class and target resource with the policy in the linked implementation. Verify an allowed case and the corresponding denial in a controlled environment. Retain the policy revision and outcome. Omit credentials, raw claims and personal identifiers from audit evidence.

## References and evidence

- [src/receiver.controller.ts](../src/receiver.controller.ts) · [test/contract.test.ts](../test/contract.test.ts)
- [test/contract.test.ts](../test/contract.test.ts)
- [Data flow and classification](runbook-04-data-classification.md)
