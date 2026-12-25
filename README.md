# Enterprise AgentCore Platform

An enterprise reference architecture for building and governing AI agents on AWS using Amazon Bedrock AgentCore. A central platform team provides shared infrastructure, security and automation while independent DevOps teams develop and operate their own applications and agents.

**Current baseline:** v0.9.4 · Architecture under development

## Platform in a nutshell

The aim is to support many independent DevOps teams across a large enterprise with one centrally governed way to discover, request, deploy, secure and operate AI agents. The platform provides the infrastructure, security and automation required to deploy and operate AI agents. DevOps teams can invoke these agents directly or integrate them into their own applications, regardless of where those applications are hosted, provided they have approved access and network connectivity. A separate application, frontend, backend or application repository is optional. Consumers may be existing applications, scripts, scheduled jobs, other agents or external workloads. Teams retain their own software and identities; the platform governs access to the agent, regardless of the consumer's hosting technology.

**How it works:**

1. **Discover or create.** A developer signs into the platform portal with Microsoft Entra ID, searches AWS Agent Registry and either requests access to an existing agent or registers a new one.
2. **Configure.** For a new agent, select the deployment pattern, approved model, system prompt, tools/MCP integrations, skills and other applicable settings. Start with the AWS managed AgentCore harness for suitable use cases (subject to validation); use a standard Strands Python template or custom code when needed.
3. **Approve and provision.** The portal generates a YAML manifest and opens a GitHub pull request in the central configuration repository. Approval and merge trigger the platform team's provisioning pipeline, which creates or changes the approved AWS resources and access permissions.
4. **Give the team its own repository.** Each independently managed agent receives a team-owned GitHub repository (or approved existing repository) from day one, even when the managed harness needs no Python code. The team can change prompts, skills and tests, release updates through approved CI/CD, and later export supported harness configuration to editable Strands Python and migrate to a custom Runtime.
5. **Connect any authorised consumer (optional at agent creation).** The platform provides the approved invocation details: agent identifier, Runtime or harness ARN, named endpoint, Region, authentication requirements, request/response contract and sample invocation. A developer can use an approved identity to call the agent directly from a laptop or script where network access permits. Existing applications, scheduled jobs and other agents can request access without creating a new UI or deploying new application infrastructure. The consumer's identity and access still require approval and verification; a published endpoint is not an access grant.
6. **Run and govern.** AgentCore Runtime hosts agents; models reason, approved tools access business services, and shared AgentCore Gateways expose compatible tools through MCP. IAM or supported JWT authentication, Cedar tool policies, downstream data authorisation, guardrails, telemetry, evaluations and cost attribution provide separate layers of control.

The central control plane is shared regardless of whether agents run in centralised, federated or hybrid AWS accounts. Prefer a dedicated Runtime for an independently deployed agent and share Gateways only across compatible security and operational boundaries.

| Central AI Platform team owns | Application / agent DevOps teams own |
|---|---|
| Portal, central manifests, IaC, provisioning pipeline, approved templates, Registry governance, Runtime configuration, shared Gateways, resource-side access policies and operational standards | Application UI/backend, workload IAM roles and caller permissions, agent repositories, prompts, skills, custom code, tests and release initiation |

Enterprise identity, security and data owners retain responsibility for their respective identity lifecycle, standards, approvals and business data entitlements. Agent releases use controlled workflows; a team-owned repository is not unrestricted AWS deployment access.

## Architecture

[Read the Solution Architecture Document (SAD)](architecture/SAD.md) — the full design, including all 13 architecture diagrams. Start with Chapters 1 and 2; later chapters will develop the detailed implementation requirements.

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
