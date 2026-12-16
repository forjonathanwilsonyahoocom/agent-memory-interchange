# Contributing

This is an exploratory specification effort. The goal is to find the smallest useful convention that allows independently developed agent systems to exchange memory artifacts.

## What belongs here

- Challenges to the Core primitives and their semantics.
- Proposals that improve interoperability without prescribing internal architecture.
- Examples showing how independent systems could exchange and interpret artifacts.
- Security, provenance, identity, licensing, and compatibility analysis.
- Small reference fixtures or test cases that clarify ambiguous requirements.

## What does not belong here (yet)

- A platform or hosted service.
- A required database, model, embedding system, or agent framework.
- A universal ontology.
- Product features unrelated to interchange.
- Requirements that force participants to use a central registry or coordinator.

## How to contribute

1. Read [PROPOSAL.md](PROPOSAL.md).
2. For substantive changes, open an issue or discussion explaining the problem before submitting a large pull request.
3. State which design principles your proposal supports and what trade-offs it introduces.
4. Distinguish normative requirements (`MUST`, `SHOULD`, `MAY`) from examples and implementation suggestions.
5. Include a concrete exchange example where possible.

Challenge the primitives. The current names, structures, and boundaries are provisional. There is no commitment to preserve them if better ones emerge.

The first implementation should test the specification, not become the specification by default.


![Sweet image from https://perchance.org/ai-text-to-image-generator after having duck.ai read an article i posted on linked in](./readme/image6GreaterConnection.jpeg)
