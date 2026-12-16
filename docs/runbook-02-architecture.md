# terms-receiver-v6 — Architecture diagram

Receives DocuSign Connect callbacks and updates the shared Terms agreement state. The v6 implementation preserves the existing webhook contract.

```mermaid
flowchart LR
    inputNode["DocuSign Connect"] -->|"signed XML over HTTPS"| serviceNode["terms-receiver-v6 on ECS"]
    serviceNode -->|"record completed envelopes and agreements"| dep0["Terms PostgreSQL"]
    serviceNode -.->|"publish completion notifications"| dep1["Bus API"]
```

CircleCI promotes an image digest to ECS. The production manifest identifies the service, task family and container-to-image mapping.

## References and evidence

- [src/receiver.service.ts](../src/receiver.service.ts) · [src/receiver.controller.ts](../src/receiver.controller.ts) · [src/integrations.ts](../src/integrations.ts)
- [Production target selection](https://github.com/topcoder-platform/terms-receiver-v6/blob/de71331ee542932e427b2721d273fcd9e4d60a65/deploy/prod.json)
- [Restricted infrastructure evidence](https://github.com/topcoder-platform/v6-services-iac/blob/dee28e8a34b08f5c049c863f49560f96f01b7ae7/services/terms-receiver-v6/deploy/prod-runtime.json)
