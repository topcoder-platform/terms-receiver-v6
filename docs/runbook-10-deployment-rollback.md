# terms-receiver-v6 — Deployment and rollback

## Production promotion

1. Review the code and configuration promoted to master. Record the currently healthy task revision and image digest before promotion. Release approval in CircleCI occurs at approve-prod before deploy-prod.
2. The production workflow builds the candidate and the deployment identity uses repository-bound OIDC. The deployer evaluates the candidate image and promotes the approved digest to ECS.
3. Follow service events to steady state. Compare the running image digest with the approved candidate, verify the task probe and exercise a representative read or worker outcome.

## Rollback decision and verification

If the rollout fails, inspect ECS deployment events and circuit-breaker status. Confirm which revision is actually serving. If operator action is required, the release owner can restore the last healthy compatible task revision through the approved ECS release process. Recheck task health, digest and the affected business operation.

A task rollback changes executable code. Evaluate schema compatibility, secret versions and external side effects before rolling back a release that has already processed writes or events.

## References and evidence

- [Production workflow](https://github.com/topcoder-platform/terms-receiver-v6/blob/de71331ee542932e427b2721d273fcd9e4d60a65/.circleci/config.yml) · [Production target selection](https://github.com/topcoder-platform/terms-receiver-v6/blob/de71331ee542932e427b2721d273fcd9e4d60a65/deploy/prod.json) · [Production deployment job](https://app.circleci.com/workflow/edcb6cf1-fd25-495d-a41c-d047fabf8099/job/1403f975-1aa8-40eb-8a9f-6f038043fa6d) · [Merged production PR](https://github.com/topcoder-platform/terms-receiver-v6/pull/51)
- [deploy/README.md](../deploy/README.md) · [scripts/deploy.py](../scripts/deploy.py)
- [Production task probe](https://github.com/topcoder-platform/terms-receiver-v6/blob/de71331ee542932e427b2721d273fcd9e4d60a65/deploy/health-checks.json)
