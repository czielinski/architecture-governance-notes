# Architecture decisions across teams

If a team needs a second monitoring tool, I want to understand which alert it would miss using the one we already have. Sometimes the missing feature is a configuration change. Sometimes a whole site needs to be able to operate independently.

## Two examples

[Three monitoring platforms. How many should we keep?](platform-consolidation.md) Two divisions can share a platform. An isolated group of systems still needs its own monitoring. The decision record shows what the teams would test before switching off the redundant service.

[Renew or replace a service platform?](example-decision.md) A contract expires before the group has decided how closely to integrate its IT operations. A short renewal might be worth paying for.

Both examples use fictional organisations.

## Recording a decision

The [decision record](templates/decision-record.md) has space for the options and the reasons behind the choice. For an exception I’d also write down the specific condition that would make it unnecessary. If that condition changes, the next team has a reason to revisit the decision.

- [Guardrails and gates](guardrails-vs-gates.md) covers decisions a team can take without another review.
- [Decision records](decision-records.md) explains what’s worth keeping for the next project.
- [Principles](principles.md) suggests ways to check whether the review process helps.

Once the teams agree on a platform, [work out who will run it](https://github.com/czielinski/infrastructure-operating-model-notes/blob/main/templates/ownership-map.md).

[Christian Zielinski](https://czielinski.de/) · [CC BY 4.0](LICENSE)
