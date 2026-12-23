# Enterprise AgentCore Platform

Enterprise reference architecture for building, deploying and governing agentic AI solutions with Amazon Bedrock AgentCore on AWS.

**Current architecture baseline: v0.9 — work in progress.**

## Start here

[Read the Solution Architecture Document (SAD)](architecture/SAD.md) — the complete design, architectural decisions, chapter structure and all 13 diagrams.

The platform supports multiple independent application and agent development teams through shared governance, automated provisioning, reusable agent capabilities, controlled deployment and operational standards. This is an independently developed reference design, not a description of any particular organisation's internal systems.

## High-level architecture

![Integrated enterprise architecture](architecture/diagrams/2-2-integrated.svg)

The control plane provisions approved resources and permissions; the execution plane handles application requests without involving the developer portal in every invocation.

## Design principles

- Central platform governance with independent DevOps team delivery.
- Portal-generated application and agent manifests, reviewed through GitHub pull requests.
- One AgentCore Runtime per independently deployable agent by default; shared Runtimes for tightly coupled components.
- Reusable agents, shared Gateways where security and operational boundaries permit.
- Explicit application-to-agent and agent-to-tool authorisation.
- Team-owned software release pipelines with platform-controlled deployment safeguards.
- Registry-first discovery and inventory, with GitHub as the source of approved configuration.
- Mandatory security, observability, evaluation and cost governance.

## Architecture documentation

| Chapters | Subject |
|---|---|
| 1–2 | [Executive summary and high-level solution architecture](architecture/SAD.md#1-executive-summary) |
| 3–4 | [Requirements, architecture principles and team ownership](architecture/SAD.md#3-scope-requirements-and-architecture-principles) |
| 5–9 | [AWS account strategy, AgentCore architecture, reuse and networking](architecture/SAD.md#5-aws-account-and-deployment-architecture) |
| 10–12 | [Identity, authorisation and security](architecture/SAD.md#10-enterprise-identity-and-authentication) |
| 13–15 | [Developer portal, manifests and CI/CD](architecture/SAD.md#13-enterprise-developer-portal) |
| 16–19 | [Observability, resilience, quality and FinOps](architecture/SAD.md#16-observability-and-monitoring) |
| 20–22 | [Reference patterns, roadmap and architectural decisions](architecture/SAD.md#20-enterprise-reference-architecture-patterns) |

Chapters 1–2 are developed; the remaining chapters are reserved for detailed design. [Appendices](architecture/SAD.md#appendices) include the initial compatibility checklist.

## Repository layout

```text
README.md
architecture/
├── SAD.md
└── diagrams/       # 13 editable SVG diagrams
```

As the platform design progresses, this repository can also hold example manifests, IAM and Cedar policies, infrastructure as code, portal components and deployment workflows. No implementation or production deployment is claimed.

## References

- [Amazon Bedrock AgentCore documentation](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/)
- [AWS Agent Registry](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/registry.html)
- Additional service-specific links are included in the SAD.
