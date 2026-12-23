# Enterprise AgentCore Platform

An enterprise reference architecture for building and governing AI agents on AWS using Amazon Bedrock AgentCore. A central platform team provides shared infrastructure, security and automation while independent DevOps teams develop and operate their own applications and agents.

**Current baseline:** v0.9.2 · Architecture under development

## Architecture

[Read the Solution Architecture Document (SAD)](architecture/SAD.md) — our main design document, including all 13 diagrams.

![High-level enterprise architecture](architecture/diagrams/2-2-integrated.svg)

## Documentation status

| Chapters | Subject | Status |
|---|---|---|
| 1–2 | [Executive summary and high-level architecture](architecture/SAD.md#1-executive-summary) | Drafted and reviewed |
| 3 | [Scope, requirements and architecture principles](architecture/SAD.md#3-scope-requirements-and-architecture-principles) | Next |
| 4 | [Operating model and ownership](architecture/SAD.md#4-operating-model-and-ownership) | Planned |
| 5–9 | [Platform foundation](architecture/SAD.md#5-aws-account-and-deployment-architecture) | Planned |
| 10–12 | [Identity, security and governance](architecture/SAD.md#10-enterprise-identity-and-authentication) | Planned |
| 13–15 | [Developer portal, manifests and CI/CD](architecture/SAD.md#13-enterprise-developer-portal) | Planned |
| 16–19 | [Operational architecture](architecture/SAD.md#16-observability-and-monitoring) | Planned |
| 20–22 | [Reference patterns, roadmap and decisions](architecture/SAD.md#20-enterprise-reference-architecture-patterns) | Planned |
| A–F | [Appendices](architecture/SAD.md#appendices) | Initial compatibility checklist; others planned |

## Reference implementation

These folders are placeholders. No platform code or infrastructure has been implemented yet.

| Area | Purpose |
|---|---|
| [Portal](portal/) | Developer onboarding and access requests |
| [Manifests](manifests/) | Declarative application and agent configuration |
| [Infrastructure](infrastructure/) | Platform infrastructure as code |
| [Security](security/) | IAM, Cedar and guardrail configuration |
| [Registry](registry/) | Agent discovery, publication and inventory |
| [Delivery](delivery/) | CI/CD and controlled releases |
| [Observability](observability/) | Tracing, metrics, evaluations and cost attribution |
| [Examples](examples/) | End-to-end reference use cases |

This is an independent reference design, not a description of any particular organisation's internal systems.

[Official AWS AgentCore documentation](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/)
