# Enterprise AgentCore Platform

An enterprise reference architecture for building and governing AI agents on AWS using Amazon Bedrock AgentCore. A central platform team provides shared infrastructure, security and automation while independent DevOps teams develop and operate their own applications and agents.

**Current baseline:** v0.9.11 · Architecture under development

This README is the main reading material for the platform. It explains the overall architecture, how teams use it, security boundaries and the reasons behind the key design decisions. The detailed Solution Architecture Document (SAD) is a supporting reference, not a prerequisite.

## AgentCore components at a glance

AgentCore is a collection of services, not a single agent or a mandatory stack. The platform selects the capabilities needed by each workload.

| Component | Responsibility |
|---|---|
| Runtime | Hosts and isolates agent software. |
| Harness | Provides a managed agent orchestration loop instead of requiring custom orchestration code. |
| Registry | Discovers and publishes approved capabilities; does not grant execution access. |
| Gateway | Connects agents to tools through a governed MCP interface. |
| Policy | Evaluates tool permissions at a configured Gateway. |
| Identity | Supports workload identity and access to downstream credentials. |
| Memory | Stores agent context across interactions where required. |
| Observability and Evaluations | Trace execution and assess agent quality. |
| Browser and Code Interpreter | Optional managed execution tools. |

Amazon Bedrock supplies foundation models; it is distinct from the agent orchestration loop. See the [AWS service overview](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html).

## Two separate architectural flows

**Provisioning (control plane):** Developer portal → YAML manifest → GitHub approval → platform CI/CD → AWS resource configuration.

**Execution (data plane):** Authorised consumer → agent → model and approved tools → response. The portal and provisioning pipeline are not in the live invocation path.

For example, Network Operations can discover or request a Network Diagnostic Agent, obtain approval for its network-status tool, deploy it through the platform pipeline, and later invoke it from an existing application. A separate access request can enable Service Desk to reuse that same agent without redeploying it.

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

Use **AWS Agent Registry** as the proposed common discovery and publication point for approved agents, MCP servers, tools and skills. Teams discover capabilities through the portal or supported Registry interfaces, while the platform curates published records and tracks owners and approved access. Registry is not the tool execution path and discovering a capability does not grant invocation permissions. GitHub remains the approved access/configuration record; Gateways and downstream services enforce tool permissions. Publication approval and invocation approval are separate. The platform must reconcile approved records with deployed targets and policies and prevent unauthorised direct tool access.

**Network design is still planned.** Evaluate AWS PrivateLink for private Runtime invocation, Gateway and control-plane access. Separately assess Runtime outbound VPC access to private enterprise APIs, cross-account and on-premises connectivity, private DNS, network security, endpoint policies and cost. A private ingress path does not automatically provide private outbound access. Physical placement and endpoint topology are not yet selected.

## Gateway sharing strategy

The default pattern below concerns agent-to-tool connectivity. Consumers invoke approved Runtime endpoints directly by default. A Gateway-mediated invocation pattern is an exception to evaluate for a common enterprise endpoint, central invocation policy, MCP-compatible specialist agents or endpoint abstraction. It adds latency, cost, identity propagation complexity and a shared failure boundary. Validate protocol compatibility and prevent direct invocation bypass before approval. See [ADR-21](architecture/SAD.md#adr-21--direct-agent-invocation-by-default-proposed).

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

**Inbound authentication constraint:** Each deployed AgentCore Runtime configuration and Gateway uses one configured inbound authentication mode: IAM/SigV4 or OAuth/JWT under the approved platform patterns. Gateway outbound authentication is configured independently per target; for example, an IAM-authenticated Gateway can invoke a Lambda using its service role and an external MCP server using OAuth, subject to target compatibility.

Where the same agent must support both IAM and JWT consumers, evaluate separate Runtime versions and named endpoints, separate deployments or an approved authentication intermediary. Validate the selected pattern before offering it through the portal. The detailed options are covered in [ADR-16](architecture/SAD.md#adr-16--single-native-inbound-authentication-mode-proposed).

AWS also provides Gateway inbound modes `AUTHENTICATE_ONLY` (confirms IAM identity but delegates authorisation) and `NONE` (no native inbound authentication/authorisation). Neither is an approved default in this design. Emerging outbound mechanisms, such as preview JWT-SVID, are subject to separate validation. API keys identify or authenticate a client in some implementations; they are not proof of an individual user's identity.

Registry discovery supports IAM or JWT according to its configuration; Registry administration uses IAM. Supporting AWS services such as Memory, Identity, Browser and Code Interpreter have their own IAM controls. Registry discovery never grants agent invocation, and access to Memory or credentials must be scoped separately. The detailed compatibility matrix belongs in the SAD.

**MCP is a protocol, not an identity provider.** It standardises how agents discover and call tools. AgentCore Gateway can expose an MCP endpoint with AWS-native authentication and Cedar tool-level authorisation. A separately hosted MCP server can also enforce its own authentication and tool permissions; HTTP MCP commonly uses OAuth. MCP itself does not guarantee authentication or authorisation. The platform requires approved protection for enterprise tools regardless of how they are exposed.

**Identity does not automatically travel through the chain.** If an application invokes an agent with its IAM role, the agent knows the workload identity, not necessarily the individual employee. Where a downstream decision depends on that employee, the design must explicitly propagate a verified user identity or obtain a scoped delegated token. A username in a prompt or JSON body is not proof of identity.

### Mandatory end-user tracking and chargeback

**Every human-initiated request must be attributable to the original employee — even when the application, agent and downstream tools use IAM service roles rather than OAuth.**

For example, an employee in Network Operations signs in with Microsoft Entra ID. Their application calls AgentCore using its IAM role. The application backend must include the employee's stable user ID and tenant ID in our standard request context, together with a request ID and approved cost-centre reference.

```json
{
  "requestId": "req-12345",
  "actor": {
    "type": "human",
    "userId": "<Entra object ID>",
    "tenantId": "<Entra tenant ID>"
  },
  "costCentre": "NET-OPS",
  "prompt": "Show open network incidents"
}
```

| What we track | Why |
|---|---|
| Original user ID and tenant | Identify the employee who initiated the request. |
| Immediate IAM identity | Identify the application, agent or service that actually made each AWS call. |
| Request ID | Correlate agent and tool activity end to end. |
| Approved department/cost centre | Allocate measured usage to the correct business owner for chargeback. |

**Important distinction:** A user ID in our own payload is not proof of user identity. It is an assertion made by the authenticated application backend, which must derive it from its established Entra session rather than accept arbitrary frontend values. This is useful for traceability. If access to a tool or record depends on the employee's permissions, use verified delegated identity or a separately validated trusted identity mechanism; never authorise based solely on a plain user ID.

The platform defines and enforces the request contract. Missing required identity context must be rejected before agent processing. Human-triggered asynchronous and agent-to-agent calls retain original attribution. Genuine scheduled jobs identify their approved workload instead of inventing a user. Cost-centre values must be resolved or verified against approved mappings; employee department and the team paying for the workload may differ.

The exact payload/header mechanism, standard validation layer and chargeback implementation remain to be designed. Keep identity metadata outside prompts and do not log tokens or credentials. Not every downstream tool needs the employee's details; correlated audit records may suffice where individual authorisation is not required.

See [ADR-20](architecture/SAD.md#adr-20--mandatory-end-user-attribution-and-chargeback-context-proposed).

### Example: network diagnostics

1. An authorised employee signs into the Network Operations application using Entra ID.
2. The application uses its approved IAM role to invoke the Diagnostic Agent.
3. The agent calls the MCP Gateway using its separate approved identity.
4. Cedar permits a network-status lookup but denies an unauthorised network-change operation, where the policy engine is configured to enforce those rules.
5. The target API checks its own credentials and determines which records the effective caller may access. If individual user permissions are needed, trusted user identity must reach that enforcement point.

The same agent can be invoked by an approved automation job without the employee sign-in step. IAM access to the agent is not permission to call every tool, and tool permission is not permission to access every business record. Guardrails and evaluations supplement these controls; they do not replace them.

## Architecture decisions

An Architecture Decision Record (ADR) explains what we decided, why we chose that approach and its trade-offs. The following summary explains each of the 21 decisions in practical terms. Select its number to read the expanded rationale, example, alternatives, consequences and validation in the SAD. Decisions are working design directions, not production approvals.

| ADR | Decision | What this means in practice |
|---|---|---|
| [01](architecture/SAD.md#adr-01--central-governance-independent-delivery) | Central governance, independent delivery | Platform owns shared security and provisioning; teams own their business software. Central governance does not require one AWS account. |
| [02](architecture/SAD.md#adr-02--portal-driven-declarative-provisioning) | Portal-driven provisioning | Developer chooses model, authentication and tools in a form. Portal produces YAML describing the requested configuration, rather than deploying immediately. |
| [03](architecture/SAD.md#adr-03--github-pull-requests-control-platform-changes) | GitHub PR approvals | Review the generated request before central CI/CD applies it. An approved PR and a successful deployment are separate events. |
| [04](architecture/SAD.md#adr-04--separate-agent-and-consumer-desired-state) | Separate agent and consumer configuration | Create Diagnostic even before an application exists. Add or revoke caller access independently of agent code. |
| [05](architecture/SAD.md#adr-05--many-to-many-agent-reuse) | Many-to-many reuse | Network Operations and Service Desk can use the same Diagnostic agent, while each also uses other agents. |
| [06](architecture/SAD.md#adr-06--dedicated-runtime-for-independent-agents) | Dedicated Runtime by default | Diagnostic and Reporting can have separate releases, execution roles and endpoints. Changing one need not redeploy the other. |
| [07](architecture/SAD.md#adr-07--shared-runtime-for-cohesive-multi-agent-software) | Cooperating agents in one Runtime | A coordinator and two specialists can run as one software package with one release lifecycle. They are not automatically three separately securable services. |
| [08](architecture/SAD.md#adr-08--one-coordinated-release-owner-per-runtime) | One release owner per Runtime | Two teams cannot independently replace different packages in the same Runtime and expect AWS to merge them. Collaborate on one release or use separate Runtimes. |
| [09](architecture/SAD.md#adr-09--consumer-teams-own-workload-identities) | Consumer owns its calling identity | A Lambda team owns its execution role; an ECS team owns its task role. The platform does not prescribe the application technology or create every caller role. |
| [10](architecture/SAD.md#adr-10--platform-governs-runtime-and-endpoint-access) | Platform controls receiving-side permissions | Even if a consumer can change its IAM policy, it must not control the agent's resource policies. Cross-account IAM access requires both sides; test same-account restrictions separately. |
| [11](architecture/SAD.md#adr-11--separate-provisioning-and-software-delivery-lifecycles) | Separate delivery workflows | Grant access via platform CI/CD, improve an agent via its delivery workflow, and change an app via its own pipeline. These do not inherently trigger each other. |
| [12](architecture/SAD.md#adr-12--skills-are-reusable-agent-instructions) | Skills are reusable instructions | A diagnostic procedure can be shared without hosting another agent. Tools perform operations; skills do not grant permissions. |
| [13](architecture/SAD.md#adr-13--separate-user-entitlements-from-infrastructure) | User entitlements have a separate lifecycle | Change Entra group membership or a reviewed individual entitlement without redeploying agent software. Per-user decisions require verified identity. |
| [14](architecture/SAD.md#adr-14--aws-agent-registry-for-discovery) | Registry for discovery | Find the approved agent or tool and its owner. GitHub records intended grants, deployment checks confirm configuration, and telemetry shows usage. |
| [15](architecture/SAD.md#adr-15--controlled-privileged-agent-releases-proposed) | Controlled privileged releases | Agent teams build and initiate releases; protected automation deploys approved artifacts without allowing teams to change IAM or networking arbitrarily. |
| [16](architecture/SAD.md#adr-16--single-native-inbound-authentication-mode-proposed) | One native inbound authentication mode | Many IAM callers can use one compatible Runtime or Gateway; JWT requires a compatible configuration. Gateway outbound credentials are selected separately for each target. |
| [17](architecture/SAD.md#adr-17--enforced-model-tool-and-data-controls-proposed) | Layered security | Guardrails address content risks, IAM controls AWS access, Cedar restricts Gateway tool calls, and downstream systems enforce business permissions. |
| [18](architecture/SAD.md#adr-18--configuration-first-agents-with-team-owned-repositories-proposed) | Configuration-first agents with a team repository | Start with approved managed harness settings where suitable. Keep a team repo from day one and assess export to Strands if custom code is needed. |
| [19](architecture/SAD.md#adr-19--share-gateways-within-compatible-boundaries-proposed) | Shared Gateways by default | Separate agent Runtimes can share a secured Gateway. Add Gateways for demonstrated authentication, trust, network or capacity needs, not simply a new team. |
| [20](architecture/SAD.md#adr-20--mandatory-end-user-attribution-and-chargeback-context-proposed) | Mandatory end-user tracking and chargeback | Every human-initiated request carries the original user ID and approved cost centre, even with IAM-only service calls. A plain user ID is attribution, not authorisation. |
| [21](architecture/SAD.md#adr-21--direct-agent-invocation-by-default-proposed) | Direct agent invocation by default | Consumers invoke approved Runtime endpoints directly; a shared invocation Gateway requires a justified exception. |

**How the decisions fit together:** ADRs 02–03 explain how platform changes are requested and approved; 04–05 cover independent configuration and reuse; 06–08 separate Runtime deployment and release ownership; 09–10 distinguish caller-side IAM from receiving-side access; 11 and 15 distinguish delivery workflows from privileged deployment. The detailed examples in Chapter 8 explain these differences.

Read the [complete architecture decision register](architecture/SAD.md#8-architecture-decision-records) for the full rationale, alternatives, consequences and validation requirements. ADRs remain in the SAD; there is no separate ADR document. These are working design directions, not production-approved configurations.

## Design status and further detail

We maintain only two main architecture documents:

| Document | How to use it |
|---|---|
| README (this page) | Main reading material: understand the complete platform at a high level and its key decisions. |
| [Solution Architecture Document](architecture/SAD.md) | Detailed reference: implementation architecture, full ADRs, diagrams, technical constraints, design options and validation requirements. |

The SAD has eight chapters. The overview in Chapter 1 and 21 architecture decisions in Chapter 8 are developed; detailed requirements and Chapters 2–7 are mainly placeholders. No detailed implementation has been completed. The repository contains this README, the SAD and its diagrams. Implementation folders will be introduced only when code, schemas, policies or workflows are developed. Avoid duplicating the README and SAD.

This is an independent reference design, not a description of any particular organisation's internal systems.

[Official AWS AgentCore documentation](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/)
