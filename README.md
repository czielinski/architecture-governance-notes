# Architecture governance: when do we need another platform?

If two teams need the same capability, I start with the platform we already run. The useful question is which requirement it cannot meet. Sometimes the answer justifies a second platform. Sometimes it points to a gap in the shared service.

## Two decisions to work through

- **[Three monitoring platforms. How many should we keep?](platform-consolidation.md)** Two tools overlap. A third has to keep working in isolation. The example separates a genuine constraint from a historical preference and spells out what it takes to retire a service.
- **[Renew or replace a service platform?](example-decision.md)** The contract expires before the group strategy is clear. When is a limited renewal a better decision than an immediate migration?

Both cases are fictional. They illustrate the trade-offs without describing an employer's systems.

## Use the material

Start with the **[architecture decision record](templates/decision-record.md)**. For a proposed exception, name the requirement, who will own the extra work and what would allow the teams to return to the standard. If only a configuration differs, check whether you can keep a single platform and process.

| Question | Note |
| --- | --- |
| What should a team be able to decide on its own? | [Guardrails and gates](guardrails-vs-gates.md) |
| What will the next team need to know? | [Decision records](decision-records.md) |
| How can we tell whether the process helps? | [Principles](principles.md) |

Once the decision is made, [map responsibility for the shared service](https://github.com/czielinski/infrastructure-operating-model-notes/blob/main/templates/ownership-map.md).

[Christian Zielinski](https://czielinski.de/) · Personal notes and templates · [CC BY 4.0](LICENSE)
