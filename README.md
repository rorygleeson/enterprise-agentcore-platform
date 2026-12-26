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

### How the agent processes a request

The agent is software executing inside AgentCore Runtime, not the Runtime itself. The AWS managed harness provides the orchestration loop, or a team can implement it in custom agent code.

1. The consumer sends a request to the approved Runtime or harness endpoint.
2. The agent calls Amazon Bedrock (or an approved model provider) with its instructions and the request.
3. If the model requests a tool, the agent invokes the authorised tool through the Gateway or an approved direct integration.
4. The result returns to the agent, which supplies it to the model. This loop repeats as needed, within configured limits.
5. The agent returns the response to the consumer.

The **agent**, not the model, coordinates model and tool calls. Bedrock and AgentCore Gateway are separate dependencies, not consecutive steps in a fixed network path. The platform portal is not involved in this live request.

## Authentication and authorisation

**Authentication** establishes who or what is making a request. **Authorisation** determines what that identity is allowed to do. They apply at several different points, not just when an agent is first invoked.

For example, an application may have permission to invoke a Network Diagnostic Agent, but that does not automatically permit the agent to use every tool or read every network record.

### Security boundaries at runtime

The diagram shows a typical live request using AgentCore Gateway as an MCP server. The developer portal and provisioning pipeline configure the security controls beforehand; they are not in the live request path.

```mermaid
flowchart TD
    U["Human user (if applicable)"]
    C["Approved consumer<br/>Application, script, job or another agent"]
    subgraph Runtime["AgentCore Runtime — invocation permissions"]
        R["Agent software<br/>Managed harness or custom code"]
    end
    M["AI model<br/>Model access and guardrails"]
    G["AgentCore Gateway (MCP endpoint)<br/>Gateway access and Cedar tool policies"]
    T["Target: MCP server, Lambda or API<br/>Target authentication and permissions"]
    D["Enterprise service / data<br/>Business and record-level authorisation"]

    U -->|"Entra ID sign-in and application access"| C
    C -->|"IAM / SigV4 or OAuth / JWT"| R
    R -->|"Approved model credentials"| M
    R -->|"IAM / SigV4 or OAuth / JWT"| G
    G -->|"Target-specific credentials"| T
    T -->|"Service or delegated user identity"| D
```

A script or scheduled job may start at the consumer box without a human user or an application frontend. The agent can also use an approved direct tool integration without a Gateway, provided equivalent security controls are enforced.

### Main authentication and authorisation methods

| Where | Authentication | Authorisation |
|---|---|---|
| **Developer portal / business application** | Microsoft Entra ID for human sign-in | Approved groups, application roles and business entitlements |
| **Consumer → AgentCore Runtime** | AWS IAM credentials (SigV4) **or** OAuth JWT bearer token | Caller IAM permissions and applicable Runtime/endpoint resource policies, or JWT issuer, audience, client and claim restrictions as configured |
| **Agent → AgentCore Gateway (MCP)** | IAM/SigV4 **or** OAuth/JWT | Gateway access permissions; Cedar policies can additionally permit or deny specific tool calls and supported conditions |
| **Gateway → target tool or external MCP server** | Gateway IAM role, OAuth client credentials or delegated OAuth, API key or other supported target-specific mechanisms | Target's own permissions, including service roles, scopes and application rules |
| **Tool → enterprise API or data** | Service identity or trusted delegated user identity, according to the destination | Business API and data-level rules, e.g. department, customer record or permitted operation |
| **Agent → model** | Approved AWS execution role for Bedrock, or approved provider credentials | Approved model permissions and enforced model guardrails where required |

The production baseline is IAM or JWT authentication for inbound Runtime and MCP Gateway access. Each Runtime and Gateway has its own selected inbound configuration; do not assume they can accept both modes simultaneously. The choice for Runtime ingress does not dictate the choice for Gateway ingress or its outbound target credentials. Managed harness invocation has its own API and permissions, which must also be validated.

**MCP is a protocol, not an identity provider.** It standardises how agents discover and call tools. AgentCore Gateway can expose an MCP endpoint with AWS-native authentication and Cedar tool-level authorisation. A separately hosted MCP server can also enforce its own authentication and tool permissions; HTTP MCP commonly uses OAuth. MCP itself does not guarantee authentication or authorisation. The platform requires approved protection for enterprise tools regardless of how they are exposed.

**Identity does not automatically travel through the chain.** If an application invokes an agent with its IAM role, the agent knows the workload identity, not necessarily the individual employee. Where a downstream decision depends on that employee, the design must explicitly propagate a verified user identity or obtain a scoped delegated token. A username in a prompt or JSON body is not proof of identity.

### Example: network diagnostics

1. An authorised employee signs into the Network Operations application using Entra ID.
2. The application uses its approved IAM role to invoke the Diagnostic Agent.
3. The agent calls the MCP Gateway using its separate approved identity.
4. Cedar permits a network-status lookup but denies an unauthorised network-change operation, where the policy engine is configured to enforce those rules.
5. The target API checks its own credentials and determines which records the effective caller may access. If individual user permissions are needed, trusted user identity must reach that enforcement point.

The same agent can be invoked by an approved automation job without the employee sign-in step. IAM access to the agent is not permission to call every tool, and tool permission is not permission to access every business record. Guardrails and evaluations supplement these controls; they do not replace them.

## Design status and further detail

Chapters 1 and 2 cover the executive summary and high-level architecture. Chapter 3 (requirements and architecture principles) is next. The remaining chapters and appendices are planned; implementation folders are placeholders, not deployed infrastructure.

The full architecture document linked above contains the detailed design, chapter index, architecture decisions and supporting references. The README is the starting point for understanding the platform.

This is an independent reference design, not a description of any particular organisation's internal systems.

[Official AWS AgentCore documentation](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/)
