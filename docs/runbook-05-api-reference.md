# terms-receiver-v6 — API and Swagger reference

DocuSign sends signed XML to POST /v5/terms-receiver/webhook. The HTTP contract tests cover signature handling, response status and payload validation. The related [Terms Service Swagger UI](https://api.topcoder.com/v5/terms/docs/) describes the terms-management API.

## References and evidence

- [src/app.ts](../src/app.ts) · [test/contract.test.ts](../test/contract.test.ts) · [src/receiver.service.ts](../src/receiver.service.ts)
