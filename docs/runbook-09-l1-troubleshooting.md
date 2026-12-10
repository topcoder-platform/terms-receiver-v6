# terms-receiver-v6 — L1 troubleshooting guide

## Initial triage

1. Record the UTC onset, affected operation, observed status and scope of impact. Identify the last successful request or event without collecting its payload.
2. Compare desired and running ECS task counts, deployment events and the latest task probe for `/health`. Determine whether the first failure coincided with a new task revision.
3. Compare callback time, normalized envelope reference, transaction result and notification delivery. Preserve neither the signed XML nor its signature in shared logs.

## Completed envelope has no agreement

A callback can be acknowledged without creating a new agreement. Check completion status, template mapping, ban and prior agreement using only the authorized case reference.

If the affected state remains ambiguous, escalate to the service on-call with the revision, time window, correlation reference and dependency observations. Route suspected disclosure or incorrect authorization to Security through the restricted incident channel. Leave write retries, replay and rollback with the incident owner.

## Read-only ECS triage

With the production account and region selected, obtain the cluster and service from the linked target. This query returns rollout counts without fetching task environment values.

```bash
aws ecs describe-services --cluster "$ECS_CLUSTER" --services "$ECS_SERVICE" \
  --query 'services[].{desired:desiredCount,running:runningCount,pending:pendingCount,deployments:deployments[].[status,rolloutState,runningCount,desiredCount]}'
```

A healthy primary deployment with continuing business failures directs the investigation to the request or consumer path. Repeated task starts or a failed rollout directs it to the service events, stopped reason and application log stream.

## References and evidence

- [Production task probe](https://github.com/topcoder-platform/terms-receiver-v6/blob/de71331ee542932e427b2721d273fcd9e4d60a65/deploy/health-checks.json)
- [src/receiver.service.ts](../src/receiver.service.ts) · [src/receiver.controller.ts](../src/receiver.controller.ts) · [src/integrations.ts](../src/integrations.ts)
- [Logging and monitoring](runbook-08-logging-monitoring.md)
- [Deployment and rollback](runbook-10-deployment-rollback.md)
- [Production target selection](https://github.com/topcoder-platform/terms-receiver-v6/blob/de71331ee542932e427b2721d273fcd9e4d60a65/deploy/prod.json)
