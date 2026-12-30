# Three monitoring platforms. How many should we keep?

*Fictional decision record for a regulated organisation. The names, constraints and choices below are illustrative.*

Two divisions use different monitoring platforms for the same kind of application. A third platform monitors a group of isolated systems. A contract renewal forces a decision. A count of licences suggests three platforms doing one job. Looking at the work tells a different story.

## What actually needs to differ?

| Platform | Reason it exists | Evidence to check | Decision |
| --- | --- | --- | --- |
| A | Shared service for standard applications | Capacity, coverage and support for the second division | Make it the default for new standard workloads. |
| B | Earlier rollout in a separate division | Alert rules, integrations and local dashboards missing from A | Migrate the missing functions, then retire B. |
| C | An isolated environment must keep alerting during loss of connectivity to the shared service | A witnessed isolation test and the service owner's recovery requirements | Keep C for that scope. Review when A can demonstrate equivalent local operation. |

The isolation requirement belongs to this scenario. Whether a different organisation needs the same control is a separate question.

## Why stop at two?

Moving B to A removes a second set of integrations, upgrades and on-call procedures. Moving C as well would require a new local operating mode. Until that is proven, a smaller tool count would buy a less reliable service.

A and C can still use the same incident process. Both need an agreed severity scale, a named responder for each alert and a way to confirm that the responder received it. There is no reason to maintain two escalation policies just because two tools remain.

## Decision and follow-through

- **Default:** The monitoring service owner accepts standard workloads through one onboarding process. No new workloads go onto B.
- **Migration:** Each application team identifies critical alerts and demonstrates delivery to the duty team before its old alerts are switched off. Rehearse a rollback before the cutover.
- **Retirement:** The migration lead verifies that consumers have moved, required history remains accessible, integrations are disconnected and the contract can end. A migrated dashboard alone does not count as a retired platform.
- **Exception:** The owner of the isolated service records the requirement for C. Revisit it before renewal or when A supports local operation, whichever comes first.

## What to check afterwards

Compare the number of live platforms, support procedures and paid contracts with the starting point. Check missed alerts and time to reach the right team during the same period. If tooling costs fall but teams maintain two sets of procedures indefinitely, the work is unfinished.

[Use the decision record](templates/decision-record.md) · [Back to architecture governance](README.md)
