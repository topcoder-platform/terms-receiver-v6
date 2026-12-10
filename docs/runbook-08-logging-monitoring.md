# terms-receiver-v6 — Logging and monitoring

The production task checks `/health` every 30 seconds with a 10-second timeout, 3 retries and a 30-second startup period.

Compare callback time, normalized envelope reference, transaction result and notification delivery. Preserve neither the signed XML nor its signature in shared logs.

## Locating and preserving evidence

In ECS, select the running revision and its application container. Resolve the log driver and destination from that revision. For awslogs, use the configured CloudWatch log group and the affected task’s stream. Compare UTC events with task replacement and the start of the release.

Capture a narrow UTC interval, revision, status trend and redacted event reference. Confirm alarm routing, thresholds and log retention against the active production configuration when supplying audit evidence.

## Production observation

At 05:43 UTC on 10 December 2026, the active application task definition specified the awslogs driver. The CloudWatch log group for the active application revision had a 30-day retention setting. The setting describes this log group. Downstream exports and archived copies have independent retention.

## References and evidence

- [Production task probe](https://github.com/topcoder-platform/terms-receiver-v6/blob/de71331ee542932e427b2721d273fcd9e4d60a65/deploy/health-checks.json)
- [src/receiver.service.ts](../src/receiver.service.ts) · [src/receiver.controller.ts](../src/receiver.controller.ts)
- [Production target selection](https://github.com/topcoder-platform/terms-receiver-v6/blob/de71331ee542932e427b2721d273fcd9e4d60a65/deploy/prod.json)
- [Restricted CloudWatch log groups](https://us-east-1.console.aws.amazon.com/cloudwatch/home?region=us-east-1#logsV2:log-groups)
