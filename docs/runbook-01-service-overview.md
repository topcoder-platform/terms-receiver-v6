# terms-receiver-v6 — Service overview

Receives DocuSign Connect callbacks and updates the shared Terms agreement state. The v6 implementation preserves the existing webhook contract.

CircleCI promotes an image digest to ECS. The production manifest identifies the service, task family and container-to-image mapping.

Reviewed against [`develop@2ea8df59`](https://github.com/topcoder-platform/terms-receiver-v6/tree/2ea8df59af461515df8682863fe0f3a4b31ecda4) and [`master@de71331e`](https://github.com/topcoder-platform/terms-receiver-v6/tree/de71331ee542932e427b2721d273fcd9e4d60a65) on 10 December 2026. The release job identifies the artifact deployed for a particular run.

## Runbook

- [Architecture diagram](runbook-02-architecture.md)
- [Service flow](runbook-03-service-flow.md)
- [Data flow and classification](runbook-04-data-classification.md)
- [API and Swagger reference](runbook-05-api-reference.md)
- [Authentication and authorization](runbook-06-authentication-authorization.md)
- [Secrets and certificate management](runbook-07-secrets-certificates.md)
- [Logging and monitoring](runbook-08-logging-monitoring.md)
- [L1 troubleshooting guide](runbook-09-l1-troubleshooting.md)
- [Deployment and rollback](runbook-10-deployment-rollback.md)
- [Backup, recovery and disaster recovery](runbook-11-backup-recovery-dr.md)
- [Vulnerability and patch management](runbook-12-vulnerability-patch-management.md)
- [Known risks and security exceptions](runbook-13-risks-exceptions.md)

## References and evidence

- [README.md](../README.md) · [.nvmrc](../.nvmrc)
- [Production workflow](https://github.com/topcoder-platform/terms-receiver-v6/blob/de71331ee542932e427b2721d273fcd9e4d60a65/.circleci/config.yml) · [Production target selection](https://github.com/topcoder-platform/terms-receiver-v6/blob/de71331ee542932e427b2721d273fcd9e4d60a65/deploy/prod.json) · [Production deployment job](https://app.circleci.com/workflow/edcb6cf1-fd25-495d-a41c-d047fabf8099/job/1403f975-1aa8-40eb-8a9f-6f038043fa6d) · [Merged production PR](https://github.com/topcoder-platform/terms-receiver-v6/pull/51)
