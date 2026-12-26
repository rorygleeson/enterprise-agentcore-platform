# Enterprise AgentCore Platform

An enterprise reference architecture for building and governing AI agents on AWS using Amazon Bedrock AgentCore. A central platform team provides shared infrastructure, security and automation while independent DevOps teams develop and operate their own applications and agents.

**Current baseline:** v0.9.9 · Architecture under development

This README is the main reading material for the platform. It explains the overall architecture, how teams use it, security boundaries and the reasons behind the key design decisions. The detailed Solution Architecture Document (SAD) is a supporting reference, not a prerequisite.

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

[Read the Solution Architecture Document (SAD)](architecture/SAD.md) — the full design, including all 13 architecture diagrams. Chapter 1 contains the high-level architecture; most detailed design sections are still planned.

![High-level enterprise architecture](architecture/diagrams/2-2-integrated.svg)

### How the agent processes a request

The agent is software executing inside AgentCore Runtime, not the Runtime itself. The AWS managed harness provides the orchestration loop, or a team can implement it in custom agent code.

1. The consumer sends a request to the approved Runtime or harness endpoint.
2. The agent calls Amazon Bedrock (or an approved model provider) with its instructions and the request.
3. If the model requests a tool, the agent invokes the authorised tool through the Gateway or an approved direct integration.
4. The result returns to the agent, which supplies it to the model. This loop repeats as needed, within configured limits.
5. The agent returns the response to the consumer.

The **agent**, not the model, coordinates model and tool calls. Bedrock and AgentCore Gateway are separate dependencies, not consecutive steps in a fixed network path. The platform portal is not involved in this live request.

## Central catalogue and private networking

Use **AWS Agent Registry** as the proposed common discovery and publication point for approved agents, MCP servers, tools and skills. Teams discover capabilities through the portal or supported Registry interfaces, while the platform curates published records and tracks owners and approved access. Registry is not the tool execution path and discovering a capability does not grant invocation permissions. GitHub remains the approved access/configuration record; Gateways and downstream services enforce tool permissions.

**Network design is still planned.** Evaluate AWS PrivateLink for private Runtime invocation, Gateway and control-plane access. Separately assess Runtime outbound VPC access to private enterprise APIs, cross-account and on-premises connectivity, private DNS, network security, endpoint policies and cost. A private ingress path does not automatically provide private outbound access. Physical placement and endpoint topology are not yet selected.

## Gateway sharing strategy

**Share Gateways by default; do not deploy one per agent or team.** An AgentCore Gateway provides a common secured MCP interface to existing MCP servers, Lambda functions and APIs. It can serve many compatible authorised agents, while Cedar policies restrict individual tool calls.

Start with one shared IAM Gateway per environment and compatible trust boundary if IAM is the initial requirement. Add a separate JWT Gateway only when an approved use case requires JWT inbound access. Two Gateways are an illustrative starting arrangement, not an enterprise-wide limit.

```mermaid
flowchart TD
    A["Many independently deployed agents"]
    A --> I["Shared IAM Gateway<br/>IAM inbound"]
    A --> J["Shared JWT Gateway<br/>Only when required"]
    I --> T["Approved enterprise tools"]
    J --> T
```

The diagram represents alternative compatible connections, not permission for every agent to access both Gateways or every tool. Each Gateway has its own targets, permissions and credentials.

| Reason for a new Gateway | Decision |
|---|---|
| New DevOps team, agent or compatible tool | Reuse an existing Gateway where possible. |
| Different required inbound authentication | Use a compatible Gateway or create one if none exists. |
| Sensitive tools, different credentials or trust boundaries | Consider a dedicated Gateway. |
| Different account, network, owner, capacity or recovery requirements | Assess whether separation is justified. |
| Production versus non-production | Keep environment security boundaries separate. |

Sharing reduces duplicate integration and policy administration, but concentrates quotas, failure exposure and security policy complexity. The platform team must test per-caller tool permissions, prevent bypass of required controls, monitor capacity and review ownership. Approved direct integrations remain possible where equivalent controls are enforced.

See [ADR-19 — Gateway sharing strategy](architecture/SAD.md#adr-19--share-gateways-within-compatible-boundaries-proposed).

## Authentication and authorisation

**Authentication** establishes who or what is making a request. **Authorisation** determines what that identity is allowed to do. They apply at several different points, not just when an agent is first invoked.

For example, an application may have permission to invoke a Network Diagnostic Agent, but that does not automatically permit the agent to use every tool or read every network record.

### Security boundaries at runtime

Each arrow below is a separate connection at which authentication and authorisation may be required. The portal and provisioning pipeline configure the controls beforehand; they are not in the live request path.

```mermaid
flowchart TD
    U["Human user (optional)"] --> C["Application / script / job / agent"]
    C -->|"Runtime inbound"| R
    subgraph RT["AgentCore Runtime"]
        R["Agent software / harness"]
    end
    R -->|"Model access"| M["Amazon Bedrock"]
    R -->|"Gateway inbound"| G["AgentCore Gateway (MCP)<br/>Cedar tool policies"]
    G -->|"Per-target outbound auth"| T["MCP server / Lambda / API"]
    T -->|"Business access"| D["Enterprise system / data"]
```

A script or scheduled job may start at the consumer box. The Gateway is optional for approved direct integrations.

### Authentication and authorisation by component

| Component / boundary | Supported authentication options | Selection and authorisation |
|---|---|---|
| Developer portal / application | Entra ID (OIDC sign-in) | Groups and app roles determine user access. |
| AgentCore Runtime / harness — inbound | IAM/SigV4 **or** OAuth/JWT | **One inbound mode per deployed configuration.** IAM and applicable resource policies, or JWT validation and configured claims; harness-specific permissions also apply. |
| AgentCore Gateway — inbound | IAM/SigV4 **or** OAuth/JWT (approved options) | **One inbound authoriser per Gateway.** IAM permissions or configured JWT restrictions determine Gateway access. |
| Gateway tool authorisation | Uses the authenticated caller context | Cedar policies can independently allow or deny specific tools and supported conditions. Policy enforcement must be enabled. |
| Gateway — outbound | Gateway IAM role, OAuth flows, API key; selected targets also support caller IAM credentials or token passthrough | **Configured per target.** A single Gateway can use different authentication methods for different targets. Not all target types support all options. |
| External MCP server / API / Lambda | Depends on the target: IAM, OAuth/JWT, API key or another supported mechanism | The target enforces its own applicable permissions, scopes and operation rules. A Lambda target uses the Gateway service role. |
| Enterprise system / data | Service identity or trusted delegated user identity | The business system enforces record and operation permissions. |
| Amazon Bedrock model | AWS IAM/SigV4 using the approved execution role | IAM controls model invocation; guardrails are separate safety controls. |

**Key design constraint: one inbound authentication mode does not mean one caller.** AWS supports IAM/SigV4 and OAuth/JWT overall, but each deployed Runtime configuration accepts one of these modes, not both simultaneously. One IAM-authenticated Runtime can serve many separately authorised IAM roles, including callers in other AWS accounts. One JWT-authenticated Runtime can serve multiple compatible authorised consumers. Likewise, each AgentCore Gateway has one configured inbound authoriser, but can serve many compatible authorised callers. Gateway outbound authentication is configured separately for each target: an IAM-facing Gateway can call a Lambda using its service role and an external MCP server using OAuth, subject to compatibility.

If an IAM consumer and a JWT consumer need the same agent, they cannot both directly use the same native inbound configuration. Evaluate separately versioned Runtime configurations and named endpoints (AWS documents different Runtime versions with different inbound modes), separate deployments, or an approved authentication intermediary. Validate the endpoint and policy behaviour before offering any mixed-mode pattern. The portal must offer a single-select inbound authentication option and check consumer compatibility before granting access; do not create a separate Runtime or Gateway simply because another compatible caller needs access.

AWS also provides Gateway inbound modes `AUTHENTICATE_ONLY` (confirms IAM identity but delegates authorisation) and `NONE` (no native inbound authentication/authorisation). Neither is an approved default in this design. Emerging outbound mechanisms, such as preview JWT-SVID, are subject to separate validation. API keys identify or authenticate a client in some implementations; they are not proof of an individual user's identity.

Registry discovery supports IAM or JWT according to its configuration; Registry administration uses IAM. Supporting AWS services such as Memory, Identity, Browser and Code Interpreter have their own IAM controls. Registry discovery never grants agent invocation, and access to Memory or credentials must be scoped separately. The detailed compatibility matrix belongs in the SAD.

**MCP is a protocol, not an identity provider.** It standardises how agents discover and call tools. AgentCore Gateway can expose an MCP endpoint with AWS-native authentication and Cedar tool-level authorisation. A separately hosted MCP server can also enforce its own authentication and tool permissions; HTTP MCP commonly uses OAuth. MCP itself does not guarantee authentication or authorisation. The platform requires approved protection for enterprise tools regardless of how they are exposed.

**Identity does not automatically travel through the chain.** If an application invokes an agent with its IAM role, the agent knows the workload identity, not necessarily the individual employee. Where a downstream decision depends on that employee, the design must explicitly propagate a verified user identity or obtain a scoped delegated token. A username in a prompt or JSON body is not proof of identity.

### Example: network diagnostics

1. An authorised employee signs into the Network Operations application using Entra ID.
2. The application uses its approved IAM role to invoke the Diagnostic Agent.
3. The agent calls the MCP Gateway using its separate approved identity.
4. Cedar permits a network-status lookup but denies an unauthorised network-change operation, where the policy engine is configured to enforce those rules.
5. The target API checks its own credentials and determines which records the effective caller may access. If individual user permissions are needed, trusted user identity must reach that enforcement point.

The same agent can be invoked by an approved automation job without the employee sign-in step. IAM access to the agent is not permission to call every tool, and tool permission is not permission to access every business record. Guardrails and evaluations supplement these controls; they do not replace them.

## Architecture decisions

An Architecture Decision Record (ADR) explains what we decided, why we chose that approach and its trade-offs. The following summary groups the 19 current decisions by subject, so readers can understand the design without reading every detailed record.

| Key decision | Why we chose it | ADRs |
|---|---|---|
| One logically central platform, independent DevOps teams | Avoid duplicating infrastructure and security while preserving team ownership and release autonomy. | 01 |
| Portal-generated YAML and approved GitHub pull requests | Make requests repeatable, reviewable and auditable without giving the portal unrestricted production access. | 02–03 |
| Independent agent and consumer registration; many-to-many reuse | An agent can be provisioned without an application. Authorised applications, scripts, jobs and other agents can reuse it without duplicating software. | 04–05 |
| Dedicated Runtime by default for independently released agents; shared Runtime only for cohesive software | Preserve security and release boundaries. Cooperating agents with a common owner and lifecycle can share a package without unnecessary remote calls. | 06–08 |
| Consumers own their workload identities; platform governs agent-side permissions; human entitlements have a separate lifecycle | Avoid coupling the platform to application hosting. Keep access least-privilege, accountable and independently revocable. | 09–10, 13 |
| Separate infrastructure, agent and application delivery workflows; restrict privileged releases | Allow independent software delivery without bypassing approved IAM, networking and Runtime configuration. | 11, 15 |
| Reusable skills and AWS Agent Registry | Avoid rebuilding domain instructions and reusable capabilities. Discovery does not grant invocation permission. | 12, 14 |
| One native inbound authentication mode per deployed Runtime configuration or Gateway; many compatible authorised callers | Match callers to the appropriate endpoint and avoid assuming IAM and JWT can be used simultaneously on one native configuration. Gateway target credentials are independent. | 16 |
| Independently enforced model, tool and business-data controls | Model instructions and guardrails alone cannot enforce access permissions. Test each boundary. | 17 |
| Configuration-first agents with team-owned GitHub repositories | Avoid unnecessary custom orchestration while retaining ownership, versioning and a path to editable custom code. Managed harness suitability must be validated. | 18 |
| Shared Gateways by default within compatible boundaries | Reduce integration duplication and operational overhead without imposing a fixed Gateway count or weakening isolation. | 19 |

Read the [complete architecture decision register](architecture/SAD.md#8-architecture-decision-records) for the full rationale, alternatives, consequences and validation requirements. ADRs remain in the SAD; there is no separate ADR document. These are working design directions, not production-approved configurations.

## Design status and further detail

We maintain only two main architecture documents:

| Document | How to use it |
|---|---|
| README (this page) | Main reading material: understand the complete platform at a high level and its key decisions. |
| [Solution Architecture Document](architecture/SAD.md) | Detailed reference: implementation architecture, full ADRs, diagrams, technical constraints, design options and validation requirements. |

The SAD has eight chapters. The overview in Chapter 1 and 19 architecture decisions in Chapter 8 are developed; detailed requirements and Chapters 2–7 are mainly placeholders. No detailed implementation has been completed. The implementation folders contain brief placeholders, not additional design documents or deployed infrastructure. As implementation begins, add technical documentation alongside code only where necessary; avoid duplicating the README and SAD.

This is an independent reference design, not a description of any particular organisation's internal systems.

[Official AWS AgentCore documentation](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/)
