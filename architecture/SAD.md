# Enterprise Agentic AI Platform — AWS AgentCore

**Solution Architecture Document (SAD)**

Public enterprise reference design. It explains how a central platform team supports multiple independent DevOps teams using AWS AgentCore.

**Main reading material:** [Platform README](../README.md) — the high-level design and key decision summary.

**Detailed reference:** [Overview](#1-executive-summary-and-high-level-architecture) · [High-level architecture](#16-high-level-solution-architecture) · [Architecture decisions](#8-architecture-decision-records) · [Version history](#version-history)

| Document control | Value |
|---|---|
| Version | 0.9.11 |
| Date | 28 December 2026 |
| Status | Architecture under development — high-level overview and ADRs developed; most detailed design sections are placeholders |
| Structure | Eight chapters and six appendices; README is primary reading material |
| Architecture owner | Enterprise Architecture (proposed) |
| Service owner | AI Platform team (proposed) |
| Audience | Business sponsors, enterprise and solution architects, security, identity, platform engineering, DevOps and operations |
| Approval | Chapter-level review; no production or organisational approval implied |

### Reading guide

This document is intended for architects with an understanding of enterprise applications, security and software delivery, and familiar AWS and DevOps concepts, but does not assume prior knowledge of Amazon Bedrock AgentCore. Chapters introduce the business problem and the purpose of each component before describing the proposed design. Later chapters provide implementation detail, using the same terms and examples throughout.

Start with the [main platform README](../README.md) for a complete high-level introduction. Use this SAD for detailed supporting design. Chapter 1 contains the developed overview; its detailed requirements are still planned. Chapters 2–7 are principally placeholders for further design, and Chapter 8 holds the 20 current ADRs and their rationale. Appendix B contains an initial compatibility checklist; other appendices are planned. The chapter headings are sections of one document, not separate deliverables.

## Table of contents

| Chapter | Scope | Status |
|---|---|---|
| [1. Executive Summary and High-Level Architecture](#1-executive-summary-and-high-level-architecture) | Purpose, requirements and high-level architecture | Overview drafted; requirements planned |
| [2. Operating Model and Ownership](#2-operating-model-and-ownership) | Team ownership and responsibilities | Planned |
| [3. AWS Platform Architecture](#3-aws-platform-architecture) | Accounts, AgentCore, Registry, tools, networking | Planned |
| [4. Identity, Security and Governance](#4-identity-security-and-governance) | Identity, access, Cedar and guardrails | Planned |
| [5. Developer Experience and Provisioning](#5-developer-experience-and-provisioning) | Portal, manifests, CI/CD | Planned |
| [6. Operations and Cost Management](#6-operations-and-cost-management) | Telemetry, resilience, quality and FinOps | Planned |
| [7. Reference Patterns and Implementation Roadmap](#7-reference-patterns-and-implementation-roadmap) | Reference solutions and delivery plan | Planned |
| [8. Architecture Decision Records](#8-architecture-decision-records) | 20 decision records and rationale | Decision records drafted |

### Appendix index

- [A. Terminology and abbreviations](#appendix-a-terminology-and-abbreviations)
- [B. AWS capability compatibility matrix](#appendix-b-aws-capability-compatibility-matrix)
- [C. Sample IAM and Cedar policies](#appendix-c-sample-iam-and-cedar-policies)
- [D. Complete manifest examples](#appendix-d-complete-manifest-examples)
- [E. Requirements traceability matrix](#appendix-e-requirements-traceability-matrix)
- [F. Official technical references](#appendix-f-official-technical-references)

---

## 1. Executive Summary and High-Level Architecture

### 1.1 Purpose of the platform

Consider a large enterprise with many independent delivery teams. Several teams want to add AI to their existing applications. Network Operations wants to investigate faults, Customer Service wants to explain outages, and Finance wants to generate reports. Each team could build its own AI hosting and security arrangements, but doing so would repeatedly solve the same problems: how to run the AI software, control access to enterprise systems, release changes safely and understand usage.

An enterprise AI platform solves the common problems once and provides a consistent way for teams to use the resulting capabilities. It does not require every team to use the same application or surrender ownership of its software.

**What is an AI agent?** An agent is software that uses a large language model (LLM) to interpret a request, decide what action to take and, when appropriate, invoke other software. For example, an agent may interpret a request about a network outage, call a network-status service and summarise the results. A tool is the callable operation that retrieves the status; a skill is a reusable set of instructions and optional supporting resources that explains how to conduct an investigation. Neither a tool nor a skill needs to be a separate agent.

**What is AgentCore?** Amazon Web Services (AWS) provides Amazon Bedrock for access to AI models and Amazon Bedrock AgentCore for managed capabilities that support agent hosting, integration, identity, security and operations. In this architecture, AgentCore is a foundation for the enterprise platform, not the entire platform itself. The organisation must still develop its portal, define ownership, implement approval workflows and establish business-specific security controls.

The Enterprise Agentic AI Platform provides a governed, reusable foundation for the development, deployment and operation of AI applications and agents using Amazon Bedrock AgentCore. It enables multiple independent delivery teams to introduce AI capabilities into existing applications or build new AI-enabled products without independently designing the hosting, integration, security and operational controls required for every agent.

The platform is an internal enterprise product rather than a single AI application or a collection of manually administered AWS resources. Its consumers are application, automation and agent development teams; its service owner is the central AI Platform team. It supports consumers that invoke several agents and agents that are reused by several authorised consumers, including consumers from different business domains.

**An application is optional.** An independently deployed agent is a callable service. A team may provision and publish an agent without first building or registering a business application. Once approved access is configured, the agent may be invoked by a script on a developer's workstation, a scheduled job, an existing application, another agent or an external workload, provided the caller has the approved authentication, permissions and network connectivity. The portal supplies the invocation contract and access configuration, not a mandatory frontend or backend. A published agent can have no consumers initially; registering or approving a caller is a separate operation. A logical consumer record or approved developer entitlement is required for access governance and attribution, but a separately deployed application is not.

The architecture establishes the shared platform capabilities, ownership boundaries and approved delivery mechanisms necessary to operate this model securely at enterprise scale. It does not prescribe a common frontend, application hosting technology or agent implementation framework for every delivery team.

#### The platform at a glance

Imagine that the Network Operations team wants to add an AI diagnostic assistant to an existing web application. Today the team would need to design where the agent runs, how it connects to network systems, how applications are authorised and how changes are deployed. With this platform the team selects an approved pattern through a common developer portal and receives a governed agent capability that it can own and evolve. The central platform team does not build the team's application or decide what its agent should say.

The following is the complete high-level lifecycle. It is deliberately presented before the detailed architecture: it describes the intended user experience, not a requirement to understand every AWS API.

| Stage | What the delivery team does | What the platform provides |
|---|---|---|
| 1. Discover | Sign into the developer portal using Microsoft Entra ID and search for an existing agent, skill or integration. | AWS Agent Registry as the discovery catalogue; ownership and approved capability metadata. |
| 2. Choose | Register a new agent or request access to an existing capability. For a new agent, select the approved model, system prompt, tools, skills, deployment pattern and applicable settings. | Supported dropdown choices and pre-approved configuration templates, with security-sensitive choices restricted. |
| 3. Request and approve | Review the generated YAML configuration file and submit it for approval in GitHub. | A central configuration repository, validation and pull-request workflow. |
| 4. Provision | Supply any prerequisites, such as the application's actual calling identity, and track progress. | A central CI/CD pipeline (automated delivery workflow) provisions approved AWS infrastructure and resource permissions after the pull request is approved and merged. Pending prerequisites are visible. |
| 5. Develop and release | Use the agent's own GitHub repository to maintain prompts, skills, tests and, where needed, Python or other code. Use the application's own repository and CI/CD to release its frontend and backend. | Repository creation or approved linking, starter templates, protected deployment workflows, verified Runtime endpoints and controlled releases. |
| 6. Invoke | An approved script, job, application or other agent calls one or more approved agents with its authorised identity or token; no frontend is required. | Published invocation details, AgentCore Runtime or harness, model/tool integrations and configured security boundaries; a single reusable agent may serve several authorised consumers. |
| 7. Operate and evolve | Monitor behaviour, investigate failures, improve the agent and request material access or configuration changes. | Common telemetry, evaluations, audit, cost attribution, access review and revocation; a managed-agent-to-custom-code migration path. |

**Not every team must write an agent.** An agent commonly needs a loop that sends the request and instructions to a model, executes selected tools, supplies results back to the model and repeats until the response is ready or a limit is reached. AWS AgentCore harness provides that loop as a managed capability backed by AgentCore Runtime. The proposed first choice for suitable agents is therefore a configuration-based harness; a platform-maintained Strands starter and a custom-code Runtime are alternatives. Each independently managed agent gets its own team-controlled GitHub repository or approved repository binding, even when no customer Python is needed. It starts with versioned configuration, prompts, skills and tests. If custom orchestration becomes necessary, the team can export supported harness configuration to editable Strands Python and use the same repository in a controlled migration. AWS still owns the original managed loop. Feature and security compatibility must be proven before enabling the managed pattern in production.

**Two distinct GitHub responsibilities.** The platform's central repository records approved infrastructure, security and access configuration. The agent team's repository records its own software or managed-harness configuration and behaviour. Application teams retain their existing application repositories. A prompt improvement should not require a new infrastructure request, while adding a sensitive tool or broadening an IAM permission must follow the appropriate central approval. The team can initiate a release without acquiring unrestricted privileges to change AWS resources.

**How the platform scales.** One central portal and provisioning mechanism can support many delivery teams and environments, irrespective of account placement. Agents may run in shared AI workload accounts, separate business-unit accounts or a hybrid. Each independently released agent normally has a dedicated Runtime; tightly coupled software agents can share one Runtime only within a common owner, security and release boundary. Gateways can be reused by compatible agents, rather than deploying one Gateway for every Runtime. These are proposed defaults and trade-offs, not fixed resource counts.

**What makes this enterprise-grade.** Entra groups and app roles govern human entitlements; IAM roles or approved JWT authentication govern application-to-agent invocation; agent execution identities, Cedar policies where applicable and downstream services govern tools and records. Individual access changes follow identity governance or reviewed, time-limited exceptions rather than requiring an agent rebuild. Model safety controls, evaluation, monitoring and cost attribution are mandatory standards. Application and agent teams remain accountable for their software; the platform team owns the shared provisioning and security configuration; identity, security and data owners govern their respective controls. The controls must be tested, not merely provisioned.

Section 1.6 explains the architecture and workflows. Section 1.7 and Chapters 2–7 will develop the detailed requirements, ownership, AWS topology, integrations, identity, security, delivery and operational design. Chapter 8 records the rationale for current decisions.

### 1.2 Business drivers

The business case is not simply to introduce another AWS service. It is to remove repeated platform engineering while keeping business-specific development with the teams that understand it. For example, both Finance and Network Operations may need a reporting capability, but their data permissions and application workflows differ. The shared platform can provide the reporting service and standard access mechanism while the business teams remain responsible for their respective applications.

| Driver | Business need |
|---|---|
| Delivery efficiency | Reduce duplicated engineering and shorten the path from an approved AI use case to production. |
| Security and governance | Apply consistent identity, authorisation, data protection and AI safety controls across independently delivered solutions. |
| Reuse | Make approved agents, skills and enterprise integrations discoverable and consumable across business domains. |
| Team autonomy | Allow delivery teams to develop, release and operate applications and agent software without routine manual intervention from the platform team. |
| Operational accountability | Establish clear ownership, service health visibility, incident response and recovery responsibilities. |
| Financial accountability | Attribute AI consumption to applications, teams and cost centres, including consumption of shared agents. |
| Controlled evolution | Introduce new models, integrations and deployment patterns through reviewed, versioned standards rather than bespoke implementations. |

### 1.3 Proposed solution

There are two different activities to consider. The first is preparing an AI capability: a team requests an agent, receives approval and obtains a secure environment in which to run it. The second is using that capability: a business user submits a request to an application and the agent processes it. These activities have different actors, timing and security requirements.

The **control plane** is the management side of the platform, responsible for creating and governing approved resources. The **execution plane** is the live application and agent environment, responsible for processing requests. For example, approving access to a reporting agent is a control-plane activity; generating a report is an execution-plane activity.

Before describing the automated workflow, three terms are useful. A *manifest* is a structured configuration file describing the desired outcome; a *pull request* is a proposed, reviewable change to a Git repository; and a *CI/CD pipeline* (continuous integration and continuous delivery/deployment) is automation that validates, builds or applies approved changes. The platform uses these mechanisms so that a portal submission is not an uncontrolled production change.

An approved configuration template is a platform-maintained combination of AWS settings, Infrastructure as Code (IaC) modules (version-controlled definitions of AWS resources) and security requirements. It is not an AgentCore resource or AWS configuration profile. Developers choose from supported configurations rather than inventing arbitrary combinations.

#### How a team uses the platform

The proposed solution separates a centrally governed **control plane** from the **execution plane** that processes business requests. The control plane provides the developer portal, approved configuration templates, catalogues, version-controlled manifests, pull-request approval, automated provisioning, policy validation and operational governance. The execution plane comprises team-owned applications, AgentCore Runtimes, agents, Gateways, tools, models and enterprise services. Section 1.6 establishes the high-level architecture and illustrates these two planes and their interactions.

AWS Agent Registry is a core component of the proposed platform. It provides a searchable inventory of agents, Model Context Protocol (MCP) servers that expose tools, skills and related integration metadata, so teams can discover an existing capability before requesting a new deployment. The developer portal uses Registry information alongside approved application and agent manifests to show ownership, dependencies and access status. Discovery does not grant invocation permissions; these are managed separately through provisioning and enforced at the appropriate AWS resource and application boundaries.

Application teams register their applications and request access to approved agents through the developer portal. Agent teams register new agent capabilities and declare their infrastructure, identity, integration and operational requirements. The portal generates declarative desired-state configuration (for example a YAML structured text file) for review in GitHub. Following approval, the central platform provisioning pipeline validates the configuration and creates or updates the required AWS resources and application-to-agent permissions. The portal does not directly create or modify production AWS resources.

Application delivery teams retain ownership of their application infrastructure, source code, workload identities and application CI/CD. Agent delivery teams own agent behaviour, prompts, skills, testing and operational support, and release their software through approved deployment mechanisms. The central AI Platform team owns the provisioning automation, shared services, platform-managed security configuration and mandatory delivery controls. Independent software delivery is preserved without allowing delivery teams to bypass the enterprise security baseline.

#### How teams start simply and retain ownership

The portal offers three deployment patterns: a configuration-based AWS managed AgentCore harness (proposed default for suitable and validated use cases), a platform-maintained standard Strands template and custom agent code. In every case the delivery team has its own version-controlled agent repository, with a platform-approved release pathway. The developer can begin with a system prompt, model, selected approved tools and skills, then evolve those instructions or migrate to custom code without losing ownership of the agent. The platform does not give the model access to every available tool merely because it appears in the Registry or is exposed by an MCP server. See [Section 1.6.4.1](#1641-configuration-based-and-custom-agent-deployment-patterns).

#### Where agents run and how they are reused

An agent needs a place to execute its software. AgentCore Runtime is the managed hosting resource that receives invocation requests and runs the deployed agent code. A Runtime is not itself the intelligence: it hosts that intelligence. A Python program may contain one agent or multiple cooperating agents, just as a conventional application may contain multiple functions. An independently reusable agent is one that other applications can invoke as a service, rather than merely an internal software component.

The architecture treats the AgentCore Runtime as the deployment and AWS resource boundary, and an agent as software executing within that boundary. Independently deployed, secured and reusable agents normally receive dedicated Runtimes. Closely related agents may share a Runtime where they have a common owner, compatible permissions and a coordinated release lifecycle. Shared Runtimes are not independently managed deployment environments for unrelated teams. This distinction supports reuse while retaining clear security, versioning and operational boundaries.

#### How access is controlled

Security has two related but distinct questions: authentication establishes who is calling; authorisation establishes what that caller may do. Microsoft Entra ID (formerly Azure Active Directory) manages enterprise identities, including human users and groups. AWS Identity and Access Management (IAM) governs access to AWS resources, including permissions granted to application workloads through IAM roles. OAuth is a standard for delegated access using tokens. These mechanisms serve different purposes and must be connected explicitly rather than treated as interchangeable.

For example, an Entra group can identify Network Operations users who are entitled to open an application. The application itself may use an IAM role to invoke a particular agent. A downstream network API may then need to check the individual user's permission to see a specific network record. Passing the first check does not imply passing the others.

Microsoft Entra ID is the working enterprise identity-provider assumption. Entra security groups and application roles provide governed mechanisms for developer portal access, approval responsibilities and business application entitlements. Group membership alone does not grant unrestricted access to all agents, tools or data. Application-to-agent permissions, agent-to-tool permissions and downstream business authorisation are separate controls. For IAM-based application invocation, delivery teams retain their existing workload IAM roles and manage their identity-based permissions; the platform governs Runtime and endpoint resource-based policies, and also governs approved JSON Web Token (JWT) authoriser settings and applicable resource policy conditions for token-based access. OAuth-based and delegated-user patterns are supported through approved authentication and authorisation configurations, subject to technical compatibility and validation. Trusted user identity must be preserved where individual authorisation or audit requires it.

**Important AWS design constraint.** A single deployed Runtime configuration uses either IAM/SigV4 or OAuth/JWT for native inbound calls, not both simultaneously. A Gateway similarly has one configured inbound authoriser. This does not limit either resource to one consumer: many approved callers can share the resource using the selected compatible mode. Runtime inbound authentication, Gateway inbound authentication and outbound target credentials are independent choices. The portal must therefore check authentication compatibility as well as authorisation when a team requests reuse. Section 1.6.5.1 explains the implications and alternatives.

#### How the platform is operated

Operating an agent also requires knowing whether it is performing correctly and safely. Observability means collecting monitoring and audit records such as request timings, errors and the sequence of model and tool calls. Evaluations assess the quality and behaviour of the agent, rather than simply whether its hosting environment is available. Guardrails are controls that limit unsafe or inappropriate model interactions; they complement, rather than replace, access permissions. Cost attribution connects usage to a responsible team or application.

The platform applies mandatory security, observability and evaluation standards. Amazon Bedrock Guardrails must be applied through a supported model or application integration; provisioning a guardrail resource alone does not enforce it on every agent call. The mandatory standards include least privilege, appropriate policy enforcement, AI guardrails, sensitive-data handling, trace correlation, operational alarms and consumption attribution. Downstream service owners remain authoritative for business operations and data access. Native AWS capabilities are used where suitable; the portal, manifest validation and translation into IaC, approval workflows, access policy updates and cost allocation are platform capabilities that must be engineered.

The logical control plane is centralised; the physical placement of Runtimes, Gateways and supporting resources is not predetermined. Account topology, network connectivity and environment isolation will be established in Sections 3.1 and 3.5 based on security boundaries, service constraints, operational ownership, resilience and business requirements.

### 1.4 Business benefits

A useful way to assess the proposed platform is to compare a team onboarding an agent with and without shared infrastructure. Without the platform, the team repeatedly designs hosting, access, monitoring and release controls. With the platform, it requests an approved configuration, uses the provided resources and focuses on the business logic. The expected benefit is a more repeatable and governable delivery process, not the elimination of all engineering effort.

The platform is expected to deliver the following benefits when the proposed controls and delivery mechanisms are implemented and validated:

- **Faster onboarding:** reusable IaC templates and automated infrastructure updates reduce repetitive infrastructure and security configuration.
- **Reduced engineering duplication:** approved agents, skills, tools and shared services can be reused rather than rebuilt for each application.
- **Consistent governance:** reviewed manifests and mandatory delivery controls create auditable GitHub approvals, pipeline logs and deployment records.
- **Independent delivery:** application and agent teams can release approved changes without unnecessarily coordinating unrelated deployments.
- **Improved operational control:** defined ownership, monitoring, versioning, rollback and revocation mechanisms support controlled incident response.
- **Transparent consumption:** application and cost-centre attribution makes shared and dedicated agent consumption visible to business owners.

These are expected outcomes, not measured benefits. Quantified savings, service-level commitments and onboarding targets will be established against measured baselines during implementation planning.

### 1.5 Target outcomes

The target outcomes translate the business drivers into observable results. A successful deployment alone is not sufficient: the platform must also demonstrate that unapproved requests fail, that teams can release independently and that operations staff can diagnose and recover from problems. The following table identifies the evidence expected, before Section 1.7 establishes detailed requirements.

| Outcome | Evidence of achievement |
|---|---|
| Governed onboarding | An approved application and agent can be registered through the portal, with a reviewed manifest and successful automated provisioning record. |
| Independent delivery | An agent team can release a new approved version without redeploying unrelated agents or requiring consuming applications to be rebuilt. |
| Controlled reuse | Two authorised applications can consume the same approved agent; an unauthorised consumer is denied at the intended boundary. |
| Effective identity and access controls | Positive and negative tests demonstrate application, agent, tool and downstream data authorisation, including group-based entitlements and revocation where applicable. |
| End-to-end operational visibility | A representative request can be correlated across the application, agent execution and supported tool and downstream integrations without exposing unnecessary sensitive content. |
| Cost accountability | Usage can be associated with the owning or consuming application and cost centre; derived allocations are distinguished from native billing records. |
| Recoverability and lifecycle control | Approved rollback, access revocation, incident containment and retirement procedures are tested and recorded. |

The initial implementation should establish a first supported end-to-end deployment pattern (golden path), proving the developer experience, automated provisioning, identity controls, agent execution, integration and monitoring and audit records before adding more integration patterns. Section 7.2 defines the delivery sequence and acceptance criteria; Section 1.7 defines the detailed requirements and measurable success criteria.

---

### 1.6 High-Level Solution Architecture

The preceding executive summary established why an enterprise needs a common agent platform. This section explains how its major parts fit together. It begins with the business application and agent, then introduces the management and delivery mechanisms that make them available to teams. It introduces the major physical account and Gateway options without prematurely selecting them. Detailed account placement and authentication configurations depend on the requirements and trade-offs covered later.

**Running example.** Network Operations develops a web application that helps staff investigate service outages. A staff member asks a question; the application sends it to an agent; the agent obtains network status from an approved enterprise service and returns a useful response. Another team, such as Customer Service, may later consume the same reporting or incident capability. The platform makes the sharing controlled rather than requiring a duplicate agent or unrestricted access.

#### 1.6.1 Overall enterprise architecture

The following building blocks are sufficient to understand the overall design:

- The **business application** is the user-facing software and its backend, owned by the application team. It may be an existing application receiving a new AI feature.
- The **agent** interprets a business request and coordinates model and tool calls. Its software runs in an AgentCore Runtime, which is the AWS resource that hosts it.
- The **model** provides language interpretation and generation. Enterprise APIs (application programming interfaces) provide access to actual business systems and records; a model is not itself a source of authorised enterprise data.
- The **AgentCore Gateway** exposes an MCP endpoint and configured Gateway targets (for example Lambda, an OpenAPI API or an MCP server). Model Context Protocol (MCP) is a standard way for agents to discover and invoke tools. A Gateway may expose an existing enterprise API as a tool without requiring the application to know how that API is implemented.
- The **developer portal** is the proposed platform interface used by delivery teams to register applications, request agents and request access. The portal is separate from the business application that end users use.

The AWS Agent Registry is the searchable catalogue of reusable capabilities. For example, a Customer Service developer can find a Reporting agent maintained by Network Operations, then request permission to invoke it through the portal. The Registry is not an invocation proxy or a replacement for IAM.

Figure 1-1 introduces these components through separate setup and use paths. Read the developer and approval path as a design-time workflow; read the application, Runtime and integration path as a live business request. The paths have different purposes and do not imply that the portal is involved in each user request.

The platform provides a common control plane for independent delivery teams and a governed execution plane for AI workloads. The logical architecture accommodates existing enterprise applications as well as newly developed AI products. Applications may consume multiple agents; an agent may serve multiple approved applications. Neither relationship implies shared source repositories, shared deployment ownership or unrestricted access.

![Figure 1-1 — Logical overview; no AWS account, VPC or Region placement is implied](diagrams/2-1-overview.svg)

*Figure 1-1. Logical overview; no AWS account, VPC or Region placement is implied.*

Figure 1-2 expands the overview into the shared platform, team-owned applications and independently hosted agents. Entra ID is a shared identity dependency rather than a request-processing proxy. The control plane provisions resources and permissions; the execution path bypasses the portal. The agent software inside Runtime (managed harness or custom code) orchestrates the request. It sends requests to the approved model, receives model output, invokes authorised tools when needed, and passes tool results back to the model until a response is ready or an execution limit is reached. Model calls and Gateway tool calls are separate dependencies originating from the agent, not a sequential network path from Bedrock to Gateway. Results return to the agent; the portal and provisioning pipeline are not involved in live requests.

![Figure 1-2 — Integrated logical architecture](diagrams/2-2-integrated.svg)

*Figure 1-2. Logical architecture for multiple DevOps teams; physical account, Region and network placement remain open.*

Identity is shown as a common dependency because people need to authenticate both when administering the platform and when using business applications. A security group is a governed collection of identities; an application role represents an entitlement defined for an application. For instance, an AI Platform Developers group may allow a developer to submit requests, whereas a Network Operations Users group may allow a staff member to sign into the outage application. These are separate permissions, and the actual group identifiers and mappings are established later.

Microsoft Entra ID is the working enterprise identity-provider assumption. Developer, approver and auditor roles are assigned through governed groups and application roles. Business application users have separate entitlements. Group assignment does not, by itself, grant permission to invoke an agent or access an enterprise tool.

The platform supports independent DevOps teams through a centrally maintained provisioning mechanism rather than a centrally operated application delivery service. A consuming application is optional; where one exists, its hosting technology remains outside the platform contract. The platform registers or recognises the approved calling identity and its accountable owner, not the consumer's compute architecture. The application boxes in the diagrams represent a typical consumer, not required infrastructure.

#### 1.6.2 Control plane and execution plane

The simplest distinction is between changing a service and using it. If a developer requests that the Network Operations agent be allowed to access a new tool, the control plane validates and applies the approved change. If a network engineer asks the agent for current status, the execution plane processes that request using the already configured permissions.

For clarity, the two planes contain several responsibility areas. Developer experience is the interface to the control plane; security and operations apply across all components rather than a separate request-processing hop. Application execution and agent execution belong to different software owners even when the same team performs both roles.

| Plane | Responsibilities | Primary accountability |
|---|---|---|
| Developer experience | Portal, AWS Agent Registry discovery, requests, manifest generation and status | AI Platform team |
| Control plane | IaC templates, GitHub configuration, PR approvals, AWS provisioning, IAM policy updates and deployment logs | AI Platform team |
| Application execution | Frontend, backend, application authentication and business logic | Application DevOps team |
| Agent execution | Runtime-hosted software, prompts, orchestration, skills and domain behaviour | Agent-owning team; platform governs infrastructure |
| Integration | Gateway, registered tools, target credentials and enterprise APIs | Platform and respective integration owners |
| Security and operations | Security baseline, telemetry, evaluation standards, cost allocation and emergency controls | Platform with security, operations and delivery teams |

![Figure 1-3 — Platform and delivery team ownership](diagrams/2-2-ownership.svg)

*Figure 1-3. Platform and delivery team ownership.*

**High-level ownership baseline.** Distinguish ownership of AWS resource configuration from ownership of code and business permissions. One DevOps team can perform both application and agent roles. Section 2.1 will detail approval responsibilities, escalation, incidents and separation of duties.

| Responsibility | Primary owner |
|---|---|
| Developer portal, Registry governance, manifest schemas and templates | Central AI Platform team |
| Central provisioning repository, CI/CD and deployment workflows | Central AI Platform team |
| Runtime infrastructure, execution roles and endpoint resource policies | Central AI Platform team |
| Shared Gateways, target configuration and policy engines | Central AI Platform team with API owners |
| Guardrail baselines, telemetry and evaluation standards | Central AI Platform team with security |
| Application frontend, backend, hosting infrastructure and CI/CD | Application DevOps team |
| Application calling IAM role, trust and identity-based policies | Application DevOps team |
| Agent code, orchestration, prompts, skills and business logic | Agent DevOps team |
| Agent tests, evaluations, artifact builds and release initiation | Agent DevOps team |
| Agent domain behaviour, incident triage and release support | Agent DevOps team |
| Entra groups, app roles and identity lifecycle | Enterprise identity team |
| Security standards and exception approval | Enterprise security team |
| Business operation and record-level authorisation | Enterprise API and data owners |

This allocation is a proposed baseline, not an organisational approval.

The platform control plane applies approved infrastructure and permission changes; it is not a mandatory intermediary on every inference request. Once an approved service is available, callers invoke its published endpoint through the configured authentication and access controls. A portal or provisioning pipeline outage must not inherently prevent existing workloads from serving requests. Dependencies introduced by shared identity, network, policy or integration services are assessed in Section 6.2.

![Figure 1-4 — Control plane configuration flow](diagrams/2-3-control-plane.svg)

*Figure 1-4. Control plane configuration flow.*

![Figure 1-5 — Execution plane request dependencies](diagrams/2-4-execution-plane.svg)

*Figure 1-5. Execution plane request dependencies.*

The deployment boundary also deserves explicit context. A deployment package is the set of software and dependencies released together. Putting three Strands (a Python agent development framework) agent objects in one package does not create three separate AWS resources. They may run together and call one another locally, but the package is released as a unit. Conversely, if a Reporting agent has its own Runtime, another team can be granted access to that Runtime without gaining access to unrelated agent software.

This is why ownership of the Runtime and ownership of an agent's software must be considered together. Independent teams can consume one another's agents without independently deploying packages into the same Runtime.

An independently deployed agent normally has a dedicated Runtime, one accountable delivery team and a controlled release lifecycle. Related agents can share a Runtime if they share ownership, permissions and deployment cadence. In that case, the Runtime remains the AWS deployment boundary and the individual software agents require custom routing and authorisation if exposed separately. Section 3.3 defines the selection criteria.

![Figure 1-6 — Shared and dedicated Runtime deployment boundaries](diagrams/2-5-runtime-patterns.svg)

*Figure 1-6. Shared and dedicated Runtime deployment boundaries.*

#### 1.6.3 Major platform components

The preceding sections introduced the building blocks and their relationships. The table below now maps them to the actual platform capabilities and indicates which are AWS services and which must be implemented by the enterprise. A managed service reduces responsibility for underlying infrastructure; it does not remove responsibility for configuring access, testing application behaviour or supporting the service.

Infrastructure as Code (IaC) means defining infrastructure in version-controlled code or configuration so that changes can be applied consistently. OpenTelemetry is a standard for collecting application logs, metrics and traces; AWS Distro for OpenTelemetry (ADOT) provides instrumentation and export components, while Amazon CloudWatch receives and analyses telemetry. AgentCore Identity supports workload identities and outbound credential management. Policy in Amazon Bedrock AgentCore uses Cedar policies and a policy engine associated with a Gateway to authorise supported tool requests independently of the agent code. Detailed capabilities and constraints are explained in Sections 3.2, 4.1, 4.2 and 6.1.

Memory refers to agent context retained for a session or longer, subject to configuration. A catalogue is the inventory through which teams find approved reusable capabilities, rather than a grant of permission to use them. Skills package instructions and supporting resources for agents; they are not separately hosted intelligent services.

| Component | Architectural function | Delivery responsibility |
|---|---|---|
| Developer portal | Collect approved application, agent and access requirements | Custom platform capability |
| GitHub and manifest repository | Store desired state and approval history | Platform-managed repository and workflow |
| Provisioning pipeline | Validate manifests, apply IaC and IAM policy changes, publish Runtime ARNs and endpoint names | Custom platform automation using AWS APIs and IaC |
| Entra ID | Authenticate humans and manage group and application-role assignments | Enterprise identity service |
| AgentCore Runtime | Host agent software and expose invocation endpoints | AWS managed service; platform governs resources, agent team delivers software or configuration |
| AgentCore harness | Managed, configuration-based orchestration loop backed by Runtime; model, instructions, tools, skills, memory and execution limits | AWS managed capability; proposed configuration-based deployment pattern, subject to validation |
| AgentCore Gateway | Govern supported tool and service integrations | AWS managed service; platform manages approved configuration |
| AgentCore Identity | Workload identity and outbound credentials for supported integrations | AWS managed capability; platform configures approved identity integrations |
| Policy in AgentCore | Cedar policy engine evaluates supported Gateway tool requests; enforcement must be enabled | AWS managed capability; platform configures and tests policies |
| Amazon Bedrock model inference and Bedrock Guardrails | Provide model inference and configurable content-safety checks | Platform approves model access and guardrail configuration; agent code or supported integration applies the controls |
| AgentCore Memory | Store and retrieve agent context where enabled | AWS managed service; agent team integrates and platform configures access |
| AWS Agent Registry | Searchable inventory of agents, MCP servers, skills and supported custom records; integration records may describe tools | AWS managed service; platform governs Registry, publication and metadata; teams own artifacts |
| Application and agent access inventory | Display approved permissions, deployment status and dependencies using manifest and policy data, with Registry metadata where suitable | Custom platform automation; Registry-only implementation subject to validation |
| CloudWatch and OpenTelemetry | Collect service metrics, logs and distributed traces from instrumented code | Shared platform configuration and team instrumentation |
| Enterprise APIs and data | Execute authorised business operations and enforce data entitlements | Downstream service owners |

This is a capability map, not a bill of materials requiring every service for every deployment. Section 3.2 describes native AgentCore capabilities; Sections 3.4, 3.5, 4.1, 4.2 and 4.3 establish supported integrations, identity and security configurations. Availability, preview status, target compatibility and Region constraints are validated before a configuration template is approved.

##### 1.6.3.1 AWS account placement — architecture options

An AWS account is a security, billing and resource administration boundary. A central AI Platform team can operate a single portal and provisioning pipeline without placing every agent in the same AWS account. The account strategy determines where AWS resources run; it does not determine whether application teams can share agents or whether the platform team owns the common standards.

For example, Network Operations and Customer Service may retain their own application accounts while consuming a Reporting agent deployed in an AI workload account. An approved application IAM role and the corresponding AgentCore Runtime and endpoint resource policies establish cross-account access for IAM-authenticated invocations. In a federated deployment, the same pattern can connect approved agents across workload accounts. JWT-based access has different authentication and policy requirements, described in Sections 4.1 and 4.2. The platform pipeline requires explicitly trusted deployment roles in whichever accounts it manages.

The following comparison uses the same three example agents (Network, Finance and Customer), the same central Platform account, and the same two illustrative Gateway authentication configurations (IAM and JWT). Only the placement of Runtimes and Gateways changes. Each diagram uses identical component labels, colours and layout conventions.

![Figure 1-7 — Centralised, federated and hybrid account placement](diagrams/2-6a-account-options.svg)

*Figure 1-7. Three directly comparable account placement options for one environment. Dashed arrows represent platform provisioning, not live agent traffic. Runtime and Gateway boxes show resource placement, not an assertion that every Runtime invokes every Gateway. Application AWS accounts are omitted for clarity.*

**Option A — Centralised.** Network, Finance and Customer Runtimes reside in one central AI workload account, together with shared IAM and JWT Gateways. The central Platform account contains the developer portal and provisioning pipeline. This is the simplest of the three examples to administer, but workload quotas and account-level incident exposure are shared.

**Option B — Federated.** Network, Finance and Customer each have their own AI workload account containing their Runtime and illustrative IAM and JWT Gateways. The same central Platform account provisions these resources through approved cross-account deployment roles. This provides greater account-level separation but increases IAM, networking and operational integration work.

**Option C — Hybrid.** Network and Customer Runtimes share the central AI workload account and its IAM and JWT Gateways. Finance has a separate AWS account containing its Runtime and its own IAM and JWT Gateways. The same central Platform account governs both workload accounts. This demonstrates how a business unit can have a dedicated account when its requirements justify separation, without introducing a different type of AWS account or abandoning shared infrastructure.

| Component (per environment) | A — Centralised | B — Federated | C — Hybrid |
|---|---:|---:|---:|
| Central Platform accounts | 1 | 1 | 1 |
| AI workload accounts | 1 | 3 | 2 |
| AgentCore Runtimes | 3 | 3 | 3 |
| AgentCore Gateways | 2 | 6 | 4 |
| Developer portals | 1 | 1 | 1 |
| Central provisioning pipelines | 1 | 1 | 1 |

The illustrated AWS account totals are two, four and three respectively (one platform account plus one, three or two AI workload accounts). Existing application accounts and other enterprise accounts are excluded. The examples represent one environment.

These are illustrative quantities, not AWS requirements. The portal and pipeline are counted once in each alternative for comparison; they may serve multiple environments. Each example assumes that both IAM and JWT Gateway configurations are needed in every illustrated AI workload account. Actual Gateway counts depend on supported authentication methods, target credentials, trust boundaries, networking and operational requirements. A Runtime's inbound authentication configuration is a separate decision from Gateway authentication. Section 1.6.3.2 explains Gateway sharing in more detail.

| Option | Advantages | Trade-offs |
|---|---|---|
| Centralised | Simpler shared integrations, consistent provisioning, fewer account-level integrations | Greater shared quota and incident exposure; more complex per-team cost allocation and permission boundaries |
| Federated | Account-level isolation, clearer cost ownership, independent account quotas where applicable | More account provisioning, networking, IAM and monitoring integration; cross-account reuse needs explicit design |
| Hybrid | Retains reuse while allowing business-unit isolation where justified | Requires clear placement criteria, cross-account integration standards and consistent operational controls |

A single central account for all production, development and platform administration is not the recommended interpretation of centralisation. Separate production and non-production boundaries, dedicated Runtime roles and least-privilege deployment roles remain necessary design considerations. The architecture does not require an account per agent, nor an account per team. Account boundaries may be driven by business separation, regulatory requirements, network access, data sensitivity, ownership and service quotas. Business restructuring or potential divestment may justify separation even when centralisation appears technically simpler.

**Design lesson — business separation.** An organisation may choose a separate AI workload account for each line of business to facilitate future divestment or restructuring, even if a shared account would be technically simpler. Weigh the additional integration and operational overhead against the ability to separate business units. This is an illustrative trade-off, not a claim about any particular organisation.

**Proposed starting direction (not yet locked):** retain one logically central control plane and evaluate shared AI workload accounts per environment as the simplest initial topology for compatible business units. Permit dedicated business-unit accounts where justified, preserving the hybrid option as the platform grows. Confirm the enterprise landing zone, account vending, identity governance, quotas, network constraints and data requirements before selecting a production topology in Section 3.1. AWS also publishes a federated reference architecture using centrally managed controls and independently owned workstream deployments; this is a valid alternative, not a mandatory AgentCore design. [AWS enterprise AgentCore platform reference architecture](https://aws.amazon.com/blogs/machine-learning/building-an-agentic-ai-platform-on-amazon-bedrock-agentcore/).

##### 1.6.3.2 AgentCore Gateway — sharing and isolation strategy

A Gateway is a managed integration resource, not an agent hosting environment. It exposes supported targets through a configured endpoint; agents may discover and call tools through that endpoint. Several independently deployed Runtimes can consume the same Gateway, and a Gateway can expose multiple compatible targets. There is no requirement for a Gateway per agent, application or DevOps team.

There are two independent identity decisions. Inbound authorisation determines which caller can access the Gateway. Outbound authorisation determines which credentials the Gateway uses for each target, subject to AWS support for that target type. For instance, two agent Runtimes could use IAM to invoke the same Gateway, while one target uses the Gateway service role to invoke Lambda and another uses OAuth to access an enterprise API. Sharing a Gateway must not grant every caller access to every configured tool.

![Figure 1-8 — Shared and dedicated Gateway options](diagrams/2-7a-gateway-options.svg)

*Figure 1-8. Shared Gateways can serve several Runtimes; dedicated Gateways separate permissions, targets and failure exposure. The illustration shows tool-facing Gateways, not a mandatory ingress proxy for all agent traffic.*

| Option | Example | Advantages | Trade-offs |
|---|---|---|---|
| Single shared Gateway per compatible configuration | Several low-risk IAM-authenticated agents consume common read-only tools | Fewer resources, shared integration maintenance and simpler discovery | Shared quotas, wider failure exposure, more complex per-caller policies and potentially broader service-role permissions |
| Shared Gateways by security boundary | IAM-based common tools, JWT-based delegated tools and restricted finance tools use separate Gateways | Limits cross-domain exposure while retaining reuse; simpler credential and policy separation | Additional configuration, monitoring and integration ownership |
| Dedicated Gateway per workload or sensitive domain | Cyber Security uses a separate Gateway with narrowly scoped targets and role | Independent target changes, operational ownership and smaller failure exposure | More resources, duplicate integrations and policy maintenance where tools overlap |

**AWS constraints that influence the design:** a Gateway has one configured inbound authoriser type. IAM (`AWS_IAM`) and JWT (`CUSTOM_JWT`) cannot be configured as two independent authorisers on the same Gateway. The other documented types, `AUTHENTICATE_ONLY` and `NONE`, delegate authorisation and are not approved defaults for this platform. Each Gateway has at most one associated policy engine, although an engine may be shared by several Gateways. A shared engine is a shared policy change boundary and requires appropriate change control. Each target has its supported outbound authentication options; selecting an OAuth target does not mean the Gateway itself must accept OAuth inbound. The selected Gateway protocol and target combination must also be supported. [AWS Gateway inbound authorisation](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-inbound-auth.html); [AWS Gateway outbound authorisation](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-outbound-auth.html); [AWS CreatePolicyEngine API](https://docs.aws.amazon.com/bedrock-agentcore-control/latest/APIReference/API_CreatePolicyEngine.html).

**Proposed starting direction (not yet locked): share by default only within a compatible security and operational boundary.** Begin with a small number of tool-facing Gateways per environment. Where both inbound authentication patterns are required, use separate IAM and JWT Gateways rather than attempting to combine them on one resource. A separate Gateway is justified when tool sensitivity, target credentials, trust boundaries, protocol, networking, operational ownership, capacity or availability requirements differ materially. The initial golden path needs only the Gateway required by its selected authentication pattern; do not provision an unused JWT or IAM Gateway in advance. For the proposed IAM-first golden path, begin with one shared IAM Gateway per environment and compatible boundary. Add a JWT Gateway when required. One or two Gateways is an illustrative starting topology, not a maximum count across the enterprise; see [ADR-19](#adr-19--share-gateways-within-compatible-boundaries-proposed).

For shared Gateways, configure least-privilege execution roles, target-specific credentials and caller-specific tool restrictions using supported controls such as Policy in AgentCore. Verify both allowed and denied tool calls and prevent direct target invocation from bypassing the intended controls. Restrict what tools are discoverable where appropriate. Monitor the number of targets and requests against service quotas; a shared Gateway can be a common dependency during throttling or configuration incidents. Do not assume fewer Gateways necessarily mean lower total costs: compare actual requests, policy evaluations, integration duplication, networking and operations. Section 3.4 will establish the Gateway selection criteria, Section 4.2 the authorisation design, and Sections 6.2 and 6.4 the resilience and cost trade-offs. [AWS AgentCore quotas](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/bedrock-agentcore-limits.html).

##### 1.6.3.3 AWS Agent Registry — discovery, access inventory and dependencies

As the platform grows, teams must answer three different questions: what AI capabilities exist, which applications are approved to use each capability, and which applications actually invoke it. Without a common inventory, teams may duplicate agents or retire a shared agent without identifying its consumers.

AWS Agent Registry provides searchable records for agents, MCP servers, skills and custom resources, with custom metadata, publication approval and search and MCP discovery interfaces. The proposed platform uses this managed service as its primary discovery catalogue rather than building a second catalogue by default. Publication approval and visibility are distinct from invocation permission.

For example, Network Operations publishes its Reporting agent with owner, environment and supported version. Customer Service and Finance discover it and request access. The platform pipeline validates requests, applies resource-side permissions and records the outcome. Each application team owns caller-side permissions. The portal shows approved consumers and distinguishes approved configuration, successfully applied platform permissions, verified end-to-end access and observed usage.

![Figure 1-9 — Registry, configuration and access enforcement](diagrams/2-9-registry.svg)

*Figure 1-9. Registry supports discovery; GitHub records approved configuration; AWS permissions enforce access. The portal presents a combined inventory. Arrows show information and configuration flows rather than live invocation.*

| Information | Proposed authoritative source |
|---|---|
| Published agent, skill and MCP capability metadata | AWS Agent Registry |
| Approved application-to-agent permissions and dependencies | Version-controlled GitHub manifests |
| Applied resource permissions | Deployed IAM policies, JWT authorisation, applicable Gateway and downstream policies |
| Provisioning success or failure | Platform CI/CD records and verification checks |
| Observed invocations and usage | CloudWatch telemetry and applicable CloudTrail audit events |

The platform pipeline updates relevant Registry metadata following successful provisioning, change or revocation. Custom application records or metadata may support queries such as “Which approved applications depend on the Reporting agent?” Native reverse dependency tracking, complete effective-permission calculation and invocation grants must not be assumed. GitHub remains authoritative for desired state. The portal may derive reverse dependencies from manifests and compare with deployed policies; a separate index is justified only if Registry search and manifest-derived views cannot meet requirements.

For centralised, federated and hybrid accounts, prefer a logically central catalogue with approved cross-account discovery. Section 3.1 establishes physical Registry placement, environments and cross-account access. Section 3.4 specifies record schemas, publication, versioning, search, dependency tracking and retirement impact. Section 4.2 defines enforcement and verification; Sections 5.1, 5.2 and 5.3 define portal, manifests and automation; Sections 6.1 and 6.3 define observed usage and retirement. Verify visibility, service limits and supported Regions. Do not store credentials or unnecessary personal data in catalogue records.

**Native automatic discovery.** AWS Registry supports auto-detection of supported AWS resources within an account or across an AWS Organization. Organisation scope requires trusted access and management account or registered delegated administrator ownership; prefer a delegated administrator. Auto-detection is regional, and only one organisation-scoped registry may have active auto-detection per Region. Design environment separation and publication approval accordingly. Investigate native detection before developing custom discovery automation. Auto-detected records are not proof of approved publication or invocation permissions. Use the current agent-registry API namespace, not the retired preview namespace. See [AWS Registry auto-detection](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/registry-auto-detection.html) and [Registry concepts](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/registry-concepts.html).

**Architecture direction:** use Registry as the central logical discovery and inventory catalogue for agents, MCP servers, tools and skills; GitHub for approved configuration; and AWS/application policies for enforcement. Registry discovery supports IAM or JWT depending on its authorisation configuration. Publication and visibility do not grant permission to call an underlying resource. Registry availability is not required for every invocation when applications already have approved endpoint configuration.

#### 1.6.4 High-level provisioning workflow

Provisioning means creating or configuring the resources and access needed for an approved capability. It should be distinguished from delivering the software that executes within those resources. A Network Operations team may need to request a Runtime for a new diagnostic agent only once, but release improved diagnostic code many times afterwards. A Customer Service team may request permission to consume the existing agent without deploying a new Runtime at all.

The portal searches AWS Agent Registry for reusable capabilities before generating YAML configuration manifests. GitHub stores the approved configuration, and the central provisioning pipeline validates it and applies the required AWS infrastructure and permission changes. Application-to-agent access is a request to allow an identified application to invoke an approved agent. It is not a separate AWS resource. For IAM-based invocation, the actual controls are IAM identity-based policies and, where required, Runtime and Runtime endpoint resource-based policies. The pipeline uses Infrastructure as Code and supported AWS APIs to update the deployed configuration and detect drift. This is separate from the team's normal software release pipeline.

**Example portal requests (illustrative, not final schemas).** A developer selects the relevant request type. The application form registers a consumer, not a new hosting environment; the agent form registers a capability that the platform will host.

| Field | Register application / request access | Register new agent |
|---|---|---|
| Team and environment | Customer Service / non-production | Network Operations / non-production |
| Application or agent name | Customer Service Assistant | Reporting Agent |
| Authentication | Existing approved IAM caller role or supported JWT configuration | Approved Runtime inbound authentication |
| Capability | Select Reporting Agent from Registry | Select Runtime template, model and approved tools |
| Delivery | Existing application repository and CI/CD | Create or link team-owned GitHub repository; managed configuration or approved software packaging |
| Outputs | Approved endpoint reference and access status after verification | Repository link, Runtime/harness reference, endpoint, release configuration and ownership metadata as provisioning progresses |

An agent registration is independent of a consumer registration. The portal must allow a team to create an agent without specifying an application and must support a separate access request for a script, automation job, service, another agent or application. Where an approved developer role or group is used for non-production testing, the access process need not treat every individual script as a separately deployed application. The actual form, dropdown values and validation rules belong in Sections 5.1 and 5.2. If a workload calling identity does not yet exist, the request may be registered as pending; invocation access must not be shown as active until that identity and its required permissions are verified.

The platform supports three coordinated but distinct workflows: platform infrastructure and access provisioning, agent software delivery, and application software delivery. Figure 1-10 shows their relationship. A change to a frontend does not inherently require a platform infrastructure change; a request for an additional tool does require review of the relevant platform permissions.

![Figure 1-10 — Independent platform provisioning and software delivery lifecycles](diagrams/2-6-delivery.svg)

*Figure 1-10. Independent platform provisioning and software delivery lifecycles.*

1. A developer authenticates to the portal using Entra ID. The portal verifies the developer's team membership and allowed provisioning actions.
2. The developer registers an application, defines a new agent or requests access to an existing agent. The portal generates the relevant application or agent manifest and, where required, a separately reviewable application-to-agent access request.
3. A pull request is created in the central configuration repository. Automated checks validate the schema, ownership, approved configuration templates, AWS resource identifiers and requested permissions. The applicable owners approve the change; high-risk requests require additional review.
4. The approved merge triggers the platform provisioning pipeline. It creates prerequisites and updates affected AWS resources and permissions. For a new code-based Runtime, an approved initial software artifact must be available before Runtime creation. A managed AgentCore harness instead starts from approved harness configuration, using the supported create-harness workflow. Record deployment results and report waiting or failed steps without marking incomplete provisioning as successful.
5. The platform publishes approved Runtime ARNs (Amazon Resource Names), endpoint names, configuration references and deployment status through a controlled interface such as AWS Systems Manager Parameter Store. Secrets are not stored in manifests or exposed as ordinary configuration outputs.
6. The platform updates applicable Registry records and access inventory after successful provisioning; failed or pending changes remain distinguishable from verified access.
7. For subsequent agent releases, the agent team releases its versioned software or managed-harness configuration through its approved CI/CD mechanism; the application team independently releases its frontend, backend and integration code. Mandatory checks apply to agent software delivery even when no platform infrastructure changes are needed.

##### 1.6.4.1 Configuration-based and custom agent deployment patterns

Many agents only need a model, system prompt, approved tools and a loop that alternates model calls and tool execution until a response is ready. Teams should not have to implement that loop independently. Evaluate AWS **AgentCore harness** first: it provides a managed Strands-based orchestration loop backed by AgentCore Runtime, configured with a model, instructions, tools, skills, memory and execution limits. It is not the same as a customer-maintained Python template.

| Deployment pattern | Team supplies | Orchestration owner |
|---|---|---|
| AWS managed harness (preferred for suitable cases, subject to validation) | Approved model, instructions, tool references, skills, memory and limits | AWS |
| Platform standard agent template (fallback where justified) | Approved configuration and optional extensions, based on a platform-maintained Strands starter | AI Platform team maintains reusable template; DevOps team owns its agent repository and selected release |
| Custom agent code | Framework, code, tests and approved dependencies | Agent DevOps team |

The portal offers these options when registering an agent. It presents only approved models and tool integrations; neither the prompt nor discovery grants authority to call tools. Enforce least privilege through the relevant IAM, Gateway policy, identity and downstream business permissions. Configure bounded iterations, timeouts, token budgets and approved model paths. Validate native harness feature availability, inbound and outbound authentication, policy enforcement, limits, observability, evaluation and private networking before enabling it in production. Harness APIs have their own invocation and control-plane permissions; validate access to the harness and its underlying Runtime rather than assuming the custom Runtime invocation contract is identical. Native harness supports per-invocation overrides of model, tools, prompt and limits; do not expose an unrestricted override path to business callers. If mandatory controls cannot be enforced on native invocation, use a controlled invocation intermediary or the platform-maintained template.

See [AWS AgentCore harness versus Runtime](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/harness-vs-runtime.html), [models and instructions](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/harness-models.html) and [harness security and access controls](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/harness-security.html).

**A team-owned GitHub repository from day one.** For a new agent, the portal should create or link an approved repository through platform automation, initialise it from the selected pattern's template and assign the agent-owning team access. The agent team's repository is the source for versioned agent behaviour, configuration, prompts, skills, tests and any later custom code. The central platform repository remains authoritative for approved infrastructure, security controls and access grants. Repository ownership does not grant unrestricted AWS change permissions.

Example logical repository layout (illustrative, not the final native AWS schema):

```text
network-diagnostic-agent/
├── README.md
├── agent.yaml
├── prompts/
│   └── system-prompt.md
├── skills/
├── tests/
├── evaluations/
└── .github/workflows/
```

For a managed harness, the initial repository need not contain Python code; the platform maps approved configuration to the native harness fields. For a standard Strands template, the repository includes the reusable implementation or consumes a versioned platform-maintained dependency. Changes to prompts, skills and approved behaviour follow the team's protected release pathway; changes to tools, IAM, models or security-sensitive limits must go through the relevant central approval workflow. No credentials are stored in Git.

**Graduating to custom software.** Teams may add their own Python code and request a move to the custom Runtime pattern when the configuration-based agent no longer meets requirements. A managed harness does not provide editable AWS-owned orchestration source code. However, AWS documents an export capability (`agentcore export harness`) that generates editable Strands Python code using the CodeZip build pattern. The platform should offer this as an approved migration workflow, generating a branch or pull request in the agent team's existing repository for review. Export is a starting point, not feature parity: Gateway, Browser and Code Interpreter integrations and some memory and skill configurations require manual work; review `EXPORT_NOTES.md` and verify equivalence. Exported code must pass the same security, evaluation and deployment checks as any other custom agent; the export command must not bypass platform deployment controls. See [AWS — Export harness to code](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/harness-export.html). This is a controlled migration, not an assumed in-place conversion: retain the stable logical agent identifier and owned repository, assess whether a new Runtime or invocation endpoint is needed, validate new permissions and memory/session compatibility, test consumers and update Registry records and approved application configuration. Release and cut over only after verification; plan rollback. Section 3.3 specifies selection and migration criteria, Sections 5.1, 5.2 and 5.3 specify repository bootstrap and approval/release workflows.

##### 1.6.4.2 Initial provisioning and controlled agent software delivery

**The first deployment is different from later updates.** For the code-based pattern, AWS `CreateAgentRuntime` requires an agent artifact; the platform cannot create an empty Runtime and then expect the agent team to independently upload code into it. The proposed sequence is to approve the agent manifest, provision prerequisites such as the approved execution role and artifact storage, build and verify the first artifact through the agent team's pipeline, then create the Runtime and endpoint through the platform-controlled deployment workflow. Publish and enable consumer access only after successful verification and approval. A pre-approved starter artifact could be used in an explicitly isolated non-production template, but is not required or assumed. Section 5.3 will detail coordination between the provisioning and release workflows, including pending status, retries and first release approval. See [CreateAgentRuntime](https://docs.aws.amazon.com/bedrock-agentcore-control/latest/APIReference/API_CreateAgentRuntime.html). For the AWS managed harness, approve and deploy harness configuration instead of building a customer-supplied initial artifact. The managed-harness release pathway is configuration-driven and must preserve the same approvals, verification, ownership and endpoint access controls.

An agent team should release prompt or code changes without requesting a new infrastructure deployment. That does not mean its CI/CD role should have broad permission to change Runtime settings. AWS UpdateAgentRuntime accepts artifact and configuration details, including the execution role; an unconstrained pipeline could change security settings while releasing software.

The proposed design gives the team ownership of repository, build, tests, evaluations and release initiation. An approved platform-controlled workflow validates the immutable artifact, loads approved configuration, invokes the update with a restricted deployment role, verifies the deployment and promotes a named production endpoint. Section 5.3 will decide whether a protected reusable GitHub workflow with constrained OIDC trust or a platform-owned deployment service best provides this boundary. Merely referencing a reusable workflow is not sufficient if the requesting repository can obtain privileged credentials directly.

![Figure 1-11 — Controlled agent software deployment](diagrams/2-11-release.svg)

*Figure 1-11. Team-owned build and release initiation; platform-controlled privileged deployment and promotion.*

| Packaging option | How software reaches Runtime |
|---|---|
| Container | Build and scan an image, publish to Amazon ECR, deploy the approved immutable image reference. |
| Direct Python code | Package Python source and compatible dependencies into ZIP, upload to Amazon S3, deploy the approved immutable object reference. |

ECR is not mandatory for Python agents. Select packaging according to framework, dependencies, CPU architecture and approved deployment patterns. Neither option permits a team to independently alter approved Runtime execution roles, authentication, networking or resource permissions. Restrict deployment credentials and iam:PassRole; compare approved configuration, audit changes and test denials. Define IaC state ownership so agent artifact releases and platform provisioning cannot accidentally overwrite each other. Promote only after checks; rollback and revocation must account for the target version's configuration.

See [UpdateAgentRuntime API](https://docs.aws.amazon.com/bedrock-agentcore-control/latest/APIReference/API_UpdateAgentRuntime.html), [direct Python deployment](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-get-started-code-deploy-python.html) and [Runtime versioning](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agent-runtime-versioning.html).

##### 1.6.4.3 Application-to-agent access

For IAM-based access, an IAM role is an AWS identity with permissions that a workload can use. A trust policy defines who or what may assume the role; an identity-based policy defines what that role may do. A resource-based policy is attached to the target resource and describes which principals are permitted to access it. In our design, the application team manages its existing workload role, while the platform manages the resource-side agent access for supported configurations.

For example, a Customer Service application may already run on AWS with its own role. The team requests access to the Reporting agent and supplies its approved caller identity. Once the request is approved, platform automation applies the relevant Runtime and endpoint resource-based policies where required, and the application team applies its own caller-side permissions. Neither team needs to redeploy the reporting software solely to grant access. A new application can establish its own identity through its normal delivery process before invocation permissions are granted. The portal need not know whether the application uses Lambda, containers or another hosting technology.

The application team owns its workload IAM role, trust policy and identity-based permissions. For example, it grants `bedrock-agentcore:InvokeAgentRuntime` on both the approved Runtime and endpoint resources. Same-account access must also be restricted at the resource boundary where required; an unconfigured resource policy is not an independent allow-list. The platform validates the caller role ARN and, for cross-account IAM access, adds the corresponding resource-based policies to both the Runtime and Runtime endpoint. Explicit denies and other applicable IAM controls still take precedence. Granting access does not require deploying new agent code. [AWS resource-based policies](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/resource-based-policies.html). For a supported cross-account IAM invocation, platform automation manages the required Runtime and Runtime endpoint resource-based policies; the consuming team manages its IAM identity-based policy on its application role. OAuth/JWT-based access uses the configured Runtime JWT authoriser, trusted issuer and applicable audience, client or claim restrictions. Resource-based policies can also constrain JWT requests; AWS requires a wildcard Principal for OAuth policies, with token validation and supported conditions providing the restrictions. This is not a grant to an OAuth client as an IAM role. The platform does not create the application's execution role or infer its hosting technology.

![Figure 1-12 — Applications consuming approved shared and dedicated agents](diagrams/2-7-agent-reuse.svg)

*Figure 1-12. Applications consuming approved shared and dedicated agents.*

A second access example concerns a person joining Network Operations. The new employee may need membership in an approved Entra group, but that is not a new application or agent. The identity-management process handles the membership request, approval and subsequent removal; the platform policies consume the resulting trusted entitlement where supported. This avoids changing infrastructure for routine staff changes.

Individual user access follows a separate identity-governance lifecycle. Routine group or app-role assignments should not require Runtime redeployment. Exceptional access changes require explicit approval, expiry and revocation controls. Sections 4.1 and 4.2 define these mechanisms, including group membership and token/session expiry; revocation is not assumed to invalidate every issued token immediately.

**Agent handover and direct invocation.** On successful provisioning, the portal presents an integration guide and machine-readable configuration for the agent owner and approved consumers. Publishing these non-secret details does not grant access. The consumer grant is separately recorded and verified. In particular, a non-production developer may use an approved federated AWS session or authorised JWT identity from a workstation; a production scheduled job or external service uses its approved workload identity. Private endpoints require the appropriate private network path. Do not issue permanent access keys or disclose secret credentials as part of handover.

| Handover information | Purpose |
|---|---|
| Logical agent ID, owner and environment | Identify the capability and support contact. |
| Region, Runtime or harness ARN and named endpoint | Locate and invoke the approved deployed version, using the relevant API. |
| Invocation API and authentication configuration | IAM/SigV4 with approved caller permissions, or supported JWT issuer, audience/client requirements and HTTPS invocation. |
| Input/output contract and session behaviour | Explain request schema, response/streaming format and applicable session identifiers, limits and errors. |
| Network requirements | Identify whether the consumer requires an approved private connectivity path or can use the service's public endpoint. |
| Example call and access status | Supply an SDK or HTTPS example appropriate to the pattern; distinguish provisioned from verified consumer access. |

For example, a code-based Reporting agent can be invoked from a Python script with the AWS SDK and an appropriately authorised temporary IAM session. The request identifies the Runtime ARN and endpoint qualifier and supplies the agent's documented payload. For a JWT-authenticated Runtime, use the supported HTTPS bearer-token invocation path instead. Managed harnesses use their applicable harness API, request format and permissions. See [AWS SDK InvokeAgentRuntime](https://docs.aws.amazon.com/boto3/latest/reference/services/bedrock-agentcore/client/invoke_agent_runtime.html) and [harness security and access controls](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/harness-security.html).

The consumer may not have a user interface, but the policy must still identify who or what is allowed to invoke the service. Use accountable consumer registrations and least privilege, with governed developer access where appropriate; validate network reachability, allowed and denied requests, and trace/cost attribution before marking access verified. There is no additional business application, portal proxy or API Gateway required solely because the caller is a script.

##### 1.6.4.4 Access policy lifecycle

Routine employee membership changes use enterprise identity governance rather than redeploying a Runtime or adding a Cedar policy for each employee. Exceptional user-specific access, such as temporary access to a restricted incident, may require an explicit entitlement. Use a verified stable subject identifier with issuer/tenant context as appropriate, not a username supplied in a prompt. Enforce expiry, review and removal at the relevant authorisation boundary.

| Request | Approved change |
|---|---|
| Application needs an agent | Platform updates Runtime/endpoint controls; application team updates calling role or approved client configuration. |
| Agent needs a tool | Agent/API owners request and approve; platform updates Gateway target and Cedar policies and tests denied calls. |
| Employee joins or changes department | Identity team changes approved Entra group or app role; existing policy consumes trusted claims where supported. |
| Exceptional individual access | Business/data owner approves scope and expiry; identity/platform workflow applies and revokes at the actual enforcement boundary. |
| Application or agent retires | Remove obsolete resource and caller permissions, credentials and configuration; reconcile inventory. |

Cedar is a policy language, not a provisioning process. Validate policies against the actual Gateway tool schema, review via PR, test permitted and denied actions and promote after verification. The Gateway policy engine must be in ENFORCE mode and applicable individual policies ACTIVE. LOG_ONLY does not block a request. Test revocation against existing tokens and sessions. Section 4.2 will define policy templates, identity claims, approval, deployment, rollback and audit.

#### 1.6.5 High-level application invocation flow

Once the resources have been provisioned and the software released, the platform is ready to process business requests. Invocation means calling the published service endpoint to execute the deployed software. An AgentCore Runtime endpoint selects a deployed Runtime version. The AWS-managed `DEFAULT` endpoint follows the latest version; named production endpoints should be explicitly promoted to tested versions and invocation permissions should exclude unintended endpoints. Agent CI/CD must not be able to alter platform-managed security settings outside approved changes. [AWS Runtime versioning and endpoints](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agent-runtime-versioning.html). An application invokes the Runtime using its ARN and, where applicable, an endpoint qualifier. An endpoint is not a separate agent implementation.

In the running example, a network engineer opens the application and asks whether a site is experiencing an outage. The application authenticates the engineer and determines whether they may use the application. Its backend invokes the approved agent. The agent uses a model to interpret the question, calls the authorised network-status tool through the configured integration and returns the result. The network API, not the model, determines what data may be returned.

Figure 1-13 shows the security boundaries along this request. Each arrow may represent a distinct authentication and authorisation decision. The diagram is not intended to imply that a single token or IAM identity automatically survives every hop.

![Figure 1-13 — Representative governed execution path, not a mandated token-exchange sequence; alternatives are developed in Section 7.1](diagrams/2-8-security.svg)

*Figure 1-13. Representative governed execution path, not a mandated token-exchange sequence; alternatives are developed in Section 7.1.*

##### 1.6.5.1 Authentication compatibility for reusable agents

A Runtime's inbound authentication mode determines how a caller proves its identity when invoking the agent. A Gateway's inbound authentication mode determines how a caller proves its identity when invoking the Gateway. These are separate decisions, and both AWS resource types require an explicit, compatible configuration.

| Component | Native inbound authentication | Outbound authentication |
|---|---|---|
| AgentCore Runtime / harness | IAM/SigV4 **or** OAuth/JWT; one mode per deployed configuration | Agent software or approved harness integrations use appropriate execution identities and credentials for each dependency. |
| AgentCore Gateway | One configured authoriser per Gateway; IAM or JWT are the proposed approved defaults | Credentials selected per target; different targets may use IAM, OAuth or API keys where supported. |

**One mode does not mean one caller.** For example, the Customer Service and Finance applications can share one IAM-authenticated Reporting agent if both workload roles are separately authorised and have compatible network access. There is no need to deploy another Runtime merely because another IAM role or AWS account is involved. A compatible JWT-configured service may also serve multiple authorised consumers, subject to issuer, audience, client, scope and claim restrictions. However, a JWT-only consumer cannot directly invoke the same IAM-configured endpoint using its bearer token as native inbound authentication.

AWS documents that different Runtime versions can use different inbound authentication configurations. A version-specific named endpoint may therefore be an alternative to a separate Runtime deployment, but validate actual endpoint routing, policy evaluation, version promotion, caller isolation, operational ownership and harness-specific compatibility before approving this pattern. Do not assume a single endpoint accepts both modes. Separate deployments or a controlled authentication intermediary remain alternatives where distinct trust or release boundaries are needed.

Gateway inbound and target authentication are separate choices. A JWT-facing Gateway does not automatically send a delegated user token to a Runtime or tool. A consumer may discover an agent but be incompatible with its invocation configuration. See [AWS Runtime inbound and outbound authentication](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-oauth.html).

| Consumer / requirement | Proposed approach |
|---|---|
| AWS backend with workload role | IAM/SigV4 is the proposed first service-to-service golden path. |
| OAuth-native backend or delegated user context | Validate JWT issuer, audience, trusted claims and supported authoriser configuration. |
| Both modes required for one capability | Evaluate independently configured Runtime versions and named endpoints, separate deployments, or an approved intermediary with explicit authorisation and trusted identity propagation. Validate compatibility before granting access. |
| Consumers with same authentication configuration | Share approved Runtime endpoint, limiting each consumer to required access. |

The agent and Gateway provisioning forms must use a single-select inbound authentication setting, not a multi-select list. The access workflow must validate compatibility with the published endpoint before approving a grant. Gateway target configuration selects outbound authentication independently for each target. Record these fields in manifests and Registry metadata without storing credentials. An intermediary adds a hop, identity and failure boundary; separate deployment adds resource and release overhead; version-specific configurations require careful endpoint management. Validate the identity chain in Sections 4.1, 4.2 and 7.1. This is a proposed direction, not a locked enterprise authentication decision. See [AWS resource policies and authentication](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/resource-based-policies.html).

##### 1.6.5.2 Identity and authorisation at each boundary

A human user signs into the AI application using the enterprise identity provider, or a workload authenticates using an approved machine identity. The application verifies entitlement before invoking an approved Runtime endpoint. The Runtime executes the deployed agent code, which invokes approved models and tools as required. Gateway authentication and tool-level policy are independently applied where that integration path is used. A Gateway is not mandatory for every agent or model call: direct integrations may be approved where equivalent least-privilege, monitoring and business authorisation controls are maintained. Where Cedar enforcement is required, the policy engine must be associated in ENFORCE mode with applicable active policies; LOG_ONLY does not block a request. Direct access to the target must not bypass mandatory Gateway controls. The protected API remains authoritative for the requested business operation and data access.

| Boundary | Security question |
|---|---|
| User or workload → application | Is the caller authenticated and entitled to use the application? |
| Application → Runtime | May this caller invoke this Runtime endpoint? |
| Agent → Gateway or another Runtime | Is this agent or propagated principal allowed to invoke the target? |
| Gateway → tool or adapter | Is this specific operation permitted, and which outbound identity is used? |
| Tool → enterprise API and data | May the effective principal access the requested records or perform the operation? |

Consider two people, James and Sarah, who use the same Network Operations application. James may have permission to view a wider set of network records than Sarah. If both requests are signed by the same application workload role, that role alone cannot prove which person initiated the request. A delegated token or another explicitly trusted identity-propagation mechanism is necessary where the downstream authorisation decision depends on the human identity.

This is also the reason to distinguish AWS IAM from Cedar: IAM can control access to the AWS Runtime or Gateway resource, while Cedar can evaluate supported conditions on tool invocations at the Gateway. Neither automatically supplies missing user identity or replaces the network API's record-level controls.

IAM workload authentication does not automatically preserve the original human user. Where user-level permissions are required, the selected authentication configuration must provide a trusted identity propagation or delegated-token mechanism; arbitrary user names in prompts or payloads are not authoritative. Cedar may enforce supported tool-level conditions, but cannot substitute for authentication or downstream business authorisation. The exact token audiences, claims, IAM policies and trust relationships are defined in Sections 4.1 and 4.2.

##### 1.6.5.3 Emerging identity capabilities

**New AWS identity capability to evaluate.** IAM for Agents agent and workload identity (preview) can associate a workload identity template with newly created AgentCore Runtimes and Gateways, carrying workload identity into AWS role sessions. AWS documents additional IAM policy conditions and CloudTrail attribution. This is distinct from the initiating human identity. During preview the capability must be enabled when creating the resource and is not a mandatory production dependency. Sections 4.1 and 4.2 will evaluate it alongside conventional execution roles and delegated user context. See [IAM for Agents on AgentCore](https://docs.aws.amazon.com/IAM/latest/UserGuide/workload-identity-agentcore.html).

##### 1.6.5.4 Guardrails, observability and cost attribution

**Guardrail enforcement across independent teams.** The platform sets mandatory model and tool safety controls, restricts approved model invocation paths where supported, and validates integration through release checks and negative tests. A guardrail identifier in a manifest is not enforcement. Agent code must integrate the approved guardrail through supported model or application paths; verify that alternate models, direct target calls and fallback paths do not bypass required controls. Bedrock Guardrails protect model interactions; IAM, Gateway policies and business APIs independently protect operations and records. Evaluations complement preventive controls. Section 4.3 specifies enforcement and exceptions; Sections 5.3 and 6.3 specify release gates and quality evaluation.

When a user reports a slow response, operators need to determine whether the delay occurred in the model, the agent code or the downstream network API. A correlation identifier connects related events from the same request, while a distributed trace describes the timing of individual operations. The platform therefore needs consistent monitoring conventions across delivery teams. Similarly, if two departments consume the same reporting agent, usage should be attributed to the consuming application where the required trusted context and telemetry are available, rather than simply to the team that owns the Runtime.

Logs, metrics and traces are correlated across supported request boundaries. The platform establishes application, agent, environment and cost-centre attribution; teams instrument their code and propagate trusted correlation context. Content capture is subject to classification and redaction controls. Section 6.1 defines the telemetry contract and Section 6.4 defines reconciliation with AWS billing records.

#### 1.6.6 Representative enterprise use cases

The architecture is intended to be reused across business domains, not replicated as a separate platform for every application. The following scenarios illustrate why a consistent set of controls must accommodate different consumers, data sensitivities and ownership arrangements. A shared agent may be suitable for multiple applications, while an agent with highly restricted tools or a separate release lifecycle may require a dedicated Runtime. These choices are developed in the foundation and security chapters.

The Network Operations application is the running example for subsequent chapters. The additional examples demonstrate that the same platform supports different teams, permissions and execution patterns without requiring a bespoke control plane for each use case.

| Application | Agent consumption | Representative integration | Architectural consideration |
|---|---|---|---|
| Network Operations | Diagnostic and Incident agents; shared Reporting agent | Network status and incident APIs | User entitlements and controlled tool access |
| Customer Service | Customer Service agent; shared Incident and Reporting agents | Customer and service-status APIs | Customer data isolation and approved reuse |
| Cyber Security | Security Investigation agent | Security event and asset APIs | Restricted tools, sensitive telemetry and independent ownership |
| Finance | Reconciliation agent; shared Reporting agent | Invoice and finance APIs | Record-level permissions, audit and cost attribution |
| Engineering | Release assistant with internal specialist agents | CI/CD and engineering APIs | Shared Runtime only within one team and coordinated release boundary |

These are illustrative enterprise use cases, not claims about deployed systems at any particular organisation. The first delivery increment should prove a read-only Network Operations request, including onboarding, permitted invocation, denied access, tool execution, telemetry and controlled rollback. Subsequent increments expand reuse, delegated access and additional integrations once the relevant configurations have been validated.

**Technical references for this chapter**

- [AWS — Managed harness and Runtime comparison](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/harness-vs-runtime.html)
- [AWS — Export harness to code](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/harness-export.html)
- [AWS — Harness security and access controls](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/harness-security.html)
- [AWS — CreateAgentRuntime API](https://docs.aws.amazon.com/bedrock-agentcore-control/latest/APIReference/API_CreateAgentRuntime.html)
- [AWS — Runtime versioning and endpoints](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agent-runtime-versioning.html)
- [AWS — AWS Agent Registry](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/registry.html)
- [AWS — Registry metadata schema](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/registry-custom-metadata-schema.html)
- [AWS — Search Registry records](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/registry-search-records.html)
- [AWS — Registry record visibility](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/registry-record-visibility.html)
- [AWS — Registry review and visibility](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/registry-reviewing-records.html)
- [AWS — Registry auto-detection](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/registry-auto-detection.html)
- [AWS — Registry concepts and current namespace](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/registry-concepts.html)
- [AWS — AgentCore supported Regions](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agentcore-regions.html)
- [AWS — UpdateAgentRuntime API](https://docs.aws.amazon.com/bedrock-agentcore-control/latest/APIReference/API_UpdateAgentRuntime.html)
- [AWS — Direct Python deployment](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-get-started-code-deploy-python.html)
- [AWS — Agent and workload identity (preview)](https://docs.aws.amazon.com/IAM/latest/UserGuide/workload-identity-agentcore.html)
- [AWS — Cedar principal conditions](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy-conditions.html)

- [AWS — Policy enforcement versus LOG_ONLY](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy-test-a-policy.html)
- [AWS — Enterprise AgentCore platform architecture](https://aws.amazon.com/blogs/machine-learning/building-an-agentic-ai-platform-on-amazon-bedrock-agentcore/)
- [AWS — Service quotas](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/bedrock-agentcore-limits.html)

- [AWS — Runtime security best practices](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-security-best-practices.html)
- [AWS — Gateway inbound authorisation](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-inbound-auth.html)
- [AWS — Gateway target authorisation](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-building-adding-targets-authorization.html)
- [AWS — Policy in AgentCore authorisation flow](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy-authorization-flow.html)

- [AWS — AgentCore Runtime authentication and authorisation](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-oauth.html)
- [AWS — AgentCore resource-based policies](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/resource-based-policies.html)
- [AWS — AgentCore Gateway core concepts](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-core-concepts.html)
- [Microsoft — Configure group claims and app roles](https://learn.microsoft.com/security/zero-trust/develop/configure-tokens-group-claims-app-roles)

---

### 1.7 Scope, Requirements and Architecture Principles

*Reserved for chapter development.*

**Planned coverage:** Functional/non-functional requirements, assumptions, constraints and acceptance criteria; validate actual enterprise requirements.

## 2. Operating Model and Ownership

### 2.1 Operating Model and Ownership

*Reserved for chapter development.*

**Planned coverage:** Expand ownership table into approval matrix, RACI, incident response and separation of duties.

## 3. AWS Platform Architecture

### 3.1 AWS Account and Deployment Architecture

*Reserved for chapter development.*

**Planned coverage:** Registry delegated administration, environment separation, Region and cross-account discovery; account placement and divestment; IaC tool selection and reusable modules.

### 3.2 AgentCore Component Architecture

*Reserved for chapter development.*

**Planned coverage:** Native Registry capabilities, record types, service constraints, IAM for Agents preview and authentication compatibility. Evaluate managed AgentCore harness capabilities, API and security boundaries relative to code-based Runtime.

### 3.3 Agent and Runtime Architecture

*Reserved for chapter development.*

**Planned coverage:** Dedicated/shared Runtime selection, independent delivery, agent-to-agent calls and implications. Define managed harness, standard template and custom Runtime selection, native harness-to-Strands export compatibility and controlled migration; distinguish repository ownership from Runtime ownership.

### 3.4 Enterprise Integration and Reusability

*Reserved for chapter development.*

**Planned coverage:** Registry and dependency inventory: schemas, agent, MCP server, tool and skill publication, custom application records, search, metadata filters, approvals, owners, versions, reverse dependencies, discovery, visibility, drift, retirement and supplementary index criteria. Evaluate native auto-detection.

**Proposed catalogue direction.** Use AWS Agent Registry as the central logical inventory and publication/curation point for approved tools, MCP servers, agents and skills. AWS supports search, catalogue browsing and a Registry MCP interface, with IAM or JWT discovery authentication. Evaluate whether environment or business boundaries justify multiple physical registries, and whether supported record visibility controls meet requirements. Registry records describe capabilities; they are not the execution endpoint or an invocation grant. The portal and GitHub will govern requests, ownership and approved access; Gateway and downstream policies enforce actual invocation. Validate target compatibility, publication review, provenance and metadata rather than trusting registered endpoints or packages automatically. [AWS Agent Registry](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/registry.html).

### 3.5 Network Architecture

*Reserved for chapter development.*

**Planned coverage — network design placeholder:** Evaluate private application-to-Runtime invocation using AWS PrivateLink interface VPC endpoints; private agent-to-Gateway and AgentCore control-plane access; outbound Runtime VPC connectivity to private enterprise APIs; cross-account/VPC and on-premises connectivity; private DNS, security groups, route tables, endpoint policy restrictions, and network cost/availability trade-offs. The inbound invocation path and Runtime outbound VPC access are distinct design choices.

AWS documents separate PrivateLink endpoint services for AgentCore data plane (`com.amazonaws.region.bedrock-agentcore`, including Runtime invocation), control plane (`com.amazonaws.region.bedrock-agentcore-control`), and Gateway (`com.amazonaws.region.bedrock-agentcore.gateway`). Validate Region, feature and Registry connectivity support, endpoint placement, policy enforcement and DNS/routing before deciding topology. Endpoint policies and IAM/JWT authorisation serve different purposes; OAuth callers require appropriate endpoint-policy configuration and separate JWT enforcement. Determine how to restrict public-path invocation where the enterprise requires private-only access. No topology, endpoint count or production connectivity pattern is selected yet. [AWS AgentCore PrivateLink](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/vpc-interface-endpoints.html).

## 4. Identity, Security and Governance

### 4.1 Enterprise Identity and Authentication

*Reserved for chapter development.*

**Planned coverage:** Entra groups/app roles, trusted delegated identity, IAM versus JWT and IAM for Agents preview.

**Required design direction — end-user attribution:** see [ADR-20](#adr-20--mandatory-end-user-attribution-and-chargeback-context-proposed). Human-initiated requests require originating user identity even when service calls use IAM. Separate caller-asserted audit attribution from verified end-user authorisation; define validation, correlation and approved workload-only exceptions.

### 4.2 Authorisation Architecture

*Reserved for chapter development.*

**Planned coverage:** Distinguish Registry discovery from invocation; verify deployed policies and effective access; Cedar policy lifecycle and individual entitlement provisioning.

### 4.3 Security Architecture and Guardrails

*Reserved for chapter development.*

**Planned coverage:** Mandatory guardrail enforcement, bypass prevention, approved model paths, release checks and exceptions.

## 5. Developer Experience and Provisioning

### 5.1 Enterprise Developer Portal

*Reserved for chapter development.*

**Planned coverage:** Registry-backed portal, approved consumer lists, application dependencies and access status. Include deployment-pattern selection and automated creation or linking of a team-owned GitHub repository, standalone agent provisioning, optional consumer registration and invocation handover details.

### 5.2 Declarative Configuration and Manifest Design

*Reserved for chapter development.*

**Planned coverage:** Registry metadata, stable identifiers and manifest-derived dependency references. Define configuration-based agent settings, prompt and skill references, execution limits and authoritative central versus team configuration; model approved consumer identities independently of application hosting or existence. Develop versioned schemas and reference manifests without live credentials or production secrets.

### 5.3 CI/CD and Automated Provisioning

*Reserved for chapter development.*

**Planned coverage:** Publish and reconcile Registry records, revoke access, prevent stale metadata, protect deployment credentials, promote endpoints and manage IaC drift. Define repository bootstrap, template versioning, harness configuration releases, code-based artifact releases, harness export/review in the agent-owned repository and migration approvals.

## 6. Operations and Cost Management

### 6.1 Observability and Monitoring

*Reserved for chapter development.*

**Planned coverage:** Correlate observed requests with registered applications and agents; distinguish observed usage from approved access; define telemetry, distributed tracing, audit, service monitoring, dashboards and instrumentation examples.

### 6.2 Resilience and Disaster Recovery

*Reserved for chapter development.*

**Planned coverage:** Failure modes for Runtime, Gateway, shared dependencies and Region outages; recovery objectives, retries, failover, restoration and testing.

### 6.3 Agent Quality and Lifecycle Management

*Reserved for chapter development.*

**Planned coverage:** Registry publication lifecycle, consumer impact, deprecation and retirement; evaluations.

### 6.4 FinOps and Cost Management

*Reserved for chapter development.*

**Planned coverage:** Cost attribution for shared agents and departments, including network and integration trade-offs.

## 7. Reference Patterns and Implementation Roadmap

### 7.1 Enterprise Reference Architecture Patterns

*Reserved for chapter development.*

**Planned coverage:** Reference patterns for compatible IAM/JWT reuse and delegated authorisation.

### 7.2 Implementation Roadmap

*Reserved for chapter development.*

**Planned coverage:** Sequence the platform increments, first reference deployment, security validation, pilot, production readiness and onboarding expansion; identify dependencies and acceptance gates.

## 8. Architecture Decision Records

This chapter records the 21 architecture decisions developed so far. An ADR explains the problem, the selected direction, why alternatives were not chosen, the consequences and what must be verified. ADR-01 to ADR-14 are working design baselines; ADR-15 to ADR-21 remain explicitly proposed and require further validation. Neither status implies enterprise or production approval. Update decisions when the detailed chapters or implementation evidence change the rationale.

Read each ADR as: **problem → practical example → scope and interpretation → decision → rationale → consequences → validation.** Examples use the same fictional Network Operations, Service Desk and Finance teams. They illustrate the design rather than prescribe actual account layouts, policies or naming. ADR-20 adds mandatory attribution and ADR-21 proposes direct agent invocation by default.

### Architecture decision summary (baseline index)

The following index summarises the current design baseline. Select a decision to read the rationale, alternatives, consequences and validation requirements below. These are reference design decisions, not assertions about an existing enterprise environment.

| ID | Baseline decision |
|---|---|
| [ADR-01](#adr-01--central-governance-independent-delivery) | Centralised platform governance and decentralised application and agent delivery. |
| [ADR-02](#adr-02--portal-driven-declarative-provisioning) | Portal-driven, declarative provisioning. |
| [ADR-03](#adr-03--github-pull-requests-control-platform-changes) | Approved GitHub pull requests trigger central platform provisioning. |
| [ADR-04](#adr-04--separate-agent-and-consumer-desired-state) | Separate application and agent manifests, with explicit application-to-agent permissions. |
| [ADR-05](#adr-05--many-to-many-agent-reuse) | Applications may consume multiple approved reusable agents. |
| [ADR-06](#adr-06--dedicated-runtime-for-independent-agents) | Dedicated Runtime by default for independently deployed and secured agents. |
| [ADR-07](#adr-07--shared-runtime-for-cohesive-multi-agent-software) | Multi-agent Runtimes are permitted within a common ownership, security and release boundary. |
| [ADR-08](#adr-08--one-coordinated-release-owner-per-runtime) | Independent teams must not independently deploy separate packages into a shared Runtime. |
| [ADR-09](#adr-09--consumer-teams-own-workload-identities) | Application teams retain ownership of their workload identities and IAM identity-based permissions. |
| [ADR-10](#adr-10--platform-governs-runtime-and-endpoint-access) | The platform governs Runtime and endpoint access policies. |
| [ADR-11](#adr-11--separate-provisioning-and-software-delivery-lifecycles) | Platform provisioning, agent delivery and application delivery have distinct lifecycles. |
| [ADR-12](#adr-12--skills-are-reusable-agent-instructions) | Skills are reusable instructions and supporting resources consumed by agents. |
| [ADR-13](#adr-13--separate-user-entitlements-from-infrastructure) | Infrastructure provisioning and individual user-access provisioning have separate lifecycles. |
| [ADR-14](#adr-14--aws-agent-registry-for-discovery) | AWS Agent Registry is the preferred enterprise discovery catalogue; approved GitHub manifests remain the source of desired access configuration. Registry-based dependency tracking is subject to validation. |
| [ADR-15 (proposed)](#adr-15--controlled-privileged-agent-releases-proposed) | Team-owned agent pipelines use platform-controlled privileged deployment workflows that preserve approved Runtime security configuration. |
| [ADR-16 (proposed)](#adr-16--single-native-inbound-authentication-mode-proposed) | Select one approved native inbound authentication mode per deployed Runtime configuration and one authoriser per Gateway; compatible authorised consumers may share either resource. Gateway outbound credentials are configured per target. Validate distinct Runtime versions/endpoints or other approved patterns if both modes are required for a logical agent. |
| [ADR-17 (proposed)](#adr-17--enforced-model-tool-and-data-controls-proposed) | Mandatory model, tool and data controls require enforced configuration and positive and negative tests. |
| [ADR-18 (proposed)](#adr-18--configuration-first-agents-with-team-owned-repositories-proposed) | Evaluate AWS managed harness for configuration-based agents; offer platform standard code and custom agent alternatives when required. Provide each independently owned agent with a team-owned GitHub repository or approved repository binding and a controlled migration path. |
| [ADR-19 (proposed)](#adr-19--share-gateways-within-compatible-boundaries-proposed) | Share tool-facing AgentCore Gateways within compatible authentication, security, networking and operational boundaries. Start with the minimum necessary Gateways; justify additional instances by requirements rather than team or agent count. |

| [ADR-20 (proposed)](#adr-20--mandatory-end-user-attribution-and-chargeback-context-proposed) | Require human-initiated requests to retain originating user identity and approved cost attribution even with IAM-only service calls; use stronger verified identity where individual authorisation is required. |
| [ADR-21 (proposed)](#adr-21--direct-agent-invocation-by-default-proposed) | Direct Runtime invocation by default; Gateway-mediated invocation requires a justified exception. |

Physical account placement, authentication compatibility, Gateway topology, network configurations and operational targets remain subject to detailed design and validation.

### ADR-01 — Central governance, independent delivery

**Status:** Working baseline; no production approval implied.

**Context:** Many teams need the same hosting, security and integration foundations but have different business requirements and software release schedules.

**Example (in plain English):** Imagine Network Operations and Finance both want AI agents. Each team understands its own business process, but neither should have to invent its own identity integration, deployment standards or audit logging. The platform provides those common capabilities; Network Operations still owns its diagnostic agent and Finance still owns its reporting agent.

**How to interpret this decision:** Central governance is about who sets and enforces the rules, not which AWS account hosts the resources. A central platform can provision into centrally owned or business-unit accounts. Account placement remains open.

**Decision:** Centralise the portal, standards, provisioning and shared platform controls. Application and agent teams remain accountable for their own software, releases and operational support. A central control plane does not require all workloads to run in one AWS account.

**Why / alternatives:** A fully centralised software delivery team would become a bottleneck; independently built platforms would duplicate controls and increase inconsistency. The selected arrangement combines common governance with team autonomy.

**Consequences:** The platform team operates shared services and automation; delivery teams own domain behaviour and support. Account topology remains a separate decision.

**Validation:** Demonstrate two teams independently onboarding and releasing agents through the same governed platform without a shared software release. See Sections 2.1, 3.1 and 5.3.

### ADR-02 — Portal-driven declarative provisioning

**Status:** Working baseline; no production approval implied.

**Context:** Developers need a repeatable and understandable way to request approved agent infrastructure, integrations and access without becoming experts in every AgentCore API.

**Example (in plain English):** A Network Operations developer selects 'new agent', a model, IAM authentication and an approved network-status tool. The portal generates a YAML file describing these requirements. YAML is a request for the desired AWS configuration, not Python agent code and not a set of credentials. The developer does not have to write CloudFormation.

**How to interpret this decision:** The portal improves usability; manifests make the configuration repeatable. ADR-03 separately defines the approval mechanism. A portal submission alone changes nothing in AWS.

**Decision:** Provide a developer portal with supported options. It generates version-controlled YAML manifests describing the requested state; automation validates and applies the approved state. Registering an agent does not require creating a business application.

**Why / alternatives:** Direct AWS console changes are fast for a proof of concept but difficult to govern consistently; asking every team to hand-write IaC adds friction. A portal over declarative configuration provides a common entry point without making the UI itself the source of truth.

**Consequences:** The platform must maintain schemas, templates, validation and deployment status. A portal submission is not a deployment or access grant.

**Validation:** Show a new agent and a consumer access request generated from portal choices; reject invalid combinations and expose pending prerequisites. See Sections 5.1 and 5.2.

### ADR-03 — GitHub pull requests control platform changes

**Status:** Working baseline; no production approval implied.

**Context:** Changes to infrastructure, permissions and integrations may affect several teams. They need review, an audit trail and repeatable deployment.

**Example (in plain English):** The developer's YAML requests the network-status tool. GitHub shows the proposed change to the platform and, where necessary, the tool owner. Automated checks reject unsupported options. After the required approvals and merge, the platform pipeline applies the change and reports whether verification succeeded.

**How to interpret this decision:** A PR records what was requested, reviewed and approved. The actual deployment result is separate. An approved PR does not guarantee successful provisioning, and a failed deployment must not be reported as an active access grant.

**Decision:** The portal creates a pull request in the platform-owned configuration repository. Required checks and authorised approvals precede the merge; the merge triggers central provisioning. The portal does not perform privileged production writes directly.

**Why / alternatives:** Direct portal-to-AWS provisioning would need a separate approval and audit system; manual tickets and console changes are slower to reconcile. Pull requests provide a reviewable change record and support automated policy checks.

**Consequences:** Use protected branches, appropriate approval rules and restricted deployment identities. A successful merge is not proof AWS provisioning succeeded; record actual deployment and verification outcomes.

**Validation:** Show approved and rejected PRs, failed provisioning recovery, drift detection and a reviewed rollback. See Sections 5.1, 5.2 and 5.3.

### ADR-04 — Separate agent and consumer desired state

**Status:** Working baseline; no production approval implied.

**Context:** An agent is a reusable service. Applications, scripts, jobs and other agents can consume it; a consumer may not exist when the agent is first deployed.

**Example (in plain English):** The Diagnostic Agent is deployed before any application exists. Its agent manifest describes the model, Runtime, tool permissions and owner. Later, a Network Operations Lambda and an engineer's approved script request access. The consumer records contain their caller identities and intended access; they do not duplicate the agent settings. If an application's IAM role does not exist yet, the request can remain pending until that role is created and verified.

**How to interpret this decision:** The separation is between the agent's configuration and who is allowed to call it. A consumer is not necessarily an application. A portal may generate one logical request that updates several related records; the precise file layout and schema remain to be designed.

**Decision:** Maintain separate agent and application/consumer configuration records, with explicit requested invocation grants between accountable identities and agent endpoints. A new agent can be published without consumers; access is approved separately.

**Why / alternatives:** Embedding all consumers in an agent's software configuration couples access changes to software delivery. One giant application manifest obscures ownership. Separate records make reuse, revocation and impact analysis easier.

**Consequences:** The platform must validate references and caller identity, track pending grants and reconcile centrally approved state. The exact YAML schema and logical consumer registration remain implementation decisions.

**Validation:** Create an agent without a business application, grant access to a script and a second application, then revoke one without redeploying the agent. See Sections 3.4, 4.2, 5.1 and 5.2.

### ADR-05 — Many-to-many agent reuse

**Status:** Working baseline; no production approval implied.

**Context:** Business capabilities such as reporting or diagnostics may be useful to multiple teams, while a single business application may need several distinct agents.

**Example (in plain English):** A Network Operations application invokes Diagnostic and Incident Summary agents. A Service Desk application invokes the same Diagnostic agent plus its own Ticket Classification agent. Diagnostic is maintained once, with independently approved access for each caller. If the Service Desk loses access, Network Operations can continue using it.

**How to interpret this decision:** ADR-04 is about recording configuration and permissions independently; ADR-05 is about the service reuse relationship that this enables. Reuse depends on compatible access and data scope, not simply discovering the agent in Registry.

**Decision:** Publish independently reusable agents and permit multiple authorised consumers. A consuming application or automation can invoke several approved agents. Registry discovery and invocation permission are distinct.

**Why / alternatives:** Cloning an agent for every consumer duplicates logic, releases and operations; presenting a single shared agent with unrestricted access violates least privilege. Reuse a service only across compatible security, authentication, network and lifecycle boundaries.

**Consequences:** Agent owners must define invocation contracts, versioning, service support and usage attribution. Consumers must request permissions and remain compatible with approved endpoints.

**Validation:** Demonstrate two authorised consumers invoking one agent and one consumer invoking two agents; reject an unapproved consumer. See Sections 3.3, 3.4 and 7.1.

### ADR-06 — Dedicated Runtime for independent agents

**Status:** Working baseline; no production approval implied.

**Context:** An independently released agent needs a deployment boundary, execution identity, endpoint access controls and an accountable owner.

**Example (in plain English):** Network Operations releases Diagnostic every week and Finance releases Reporting monthly. In separate Runtimes, a release of Reporting need not replace Diagnostic's package, change its execution identity or alter its endpoint. Each Runtime has its own AWS deployment configuration; a named endpoint refers to a version of that configuration.

**How to interpret this decision:** A Runtime is the hosting boundary for a deployed software package, not an individual Python class. A dedicated Runtime is our default for separately owned services, not a rule that every internal agent object gets one. Shared Gateways and shared code libraries remain possible.

**Decision:** Prefer one dedicated Runtime per independently managed, released and secured agent. Distinguish the logical agent identifier from the underlying AWS Runtime and endpoint.

**Why / alternatives:** Combining unrelated agents in one Runtime may reduce resource count but couples releases, role permissions and incident exposure. A dedicated Runtime improves independent lifecycle and isolation. It is not a claim that a dedicated Runtime is always cheaper.

**Consequences:** Additional Runtime resources require monitoring, quotas, release automation and cost management. Shared libraries, skills and Gateways can still be reused. Actual cost and scaling characteristics require validation.

**Validation:** Deploy two independent agents, update or roll back one and verify the other's service and permissions remain unchanged. See Sections 3.3, 5.3, 6.2 and 6.4.

### ADR-07 — Shared Runtime for cohesive multi-agent software

**Status:** Working baseline; no production approval implied.

**Context:** A single business workflow may contain several specialist agent objects that cooperate closely and are maintained by the same team.

**Example (in plain English):** Diagnostic may internally use three Strands agent objects: a coordinator, a network-analysis specialist and a summary specialist. They can be modules or objects in one Python project, deployed together by one pipeline into one Runtime. A call to the Runtime is handled by that software; its code decides which specialists to invoke.

**How to interpret this decision:** This is the exception to ADR-06. An internal specialist is not automatically an independently addressable AWS service with its own IAM boundary. If another team needs to reuse it independently, consider exposing a governed operation or promoting it to its own Runtime; assess permissions and lifecycle first.

**Decision:** Allow multiple cooperating agents within one Runtime when they share ownership, a compatible execution identity and trust boundary, and a coordinated release lifecycle. Treat the software package as the deployment unit.

**Why / alternatives:** Dedicated Runtimes for every internal specialist can create unnecessary remote calls and release coordination. Shared Runtime deployment is appropriate for tightly coupled software, not unrelated independently governed services.

**Consequences:** A shared Runtime does not automatically create separately securable AWS endpoints for each internal agent. Implement and test any application-level routing or authorisation needed, and monitor the common failure and permissions boundary.

**Validation:** Show a coordinated multi-agent release and validate routing, isolation requirements and access controls for any exposed operations. See Section 3.3.

### ADR-08 — One coordinated release owner per Runtime

**Status:** Working baseline; no production approval implied.

**Context:** If unrelated teams independently replace software in the same Runtime, changes may overwrite or break another team's agent and have unclear security ownership.

**Example (in plain English):** Suppose Finance and Network Operations both attempt deployments to the same Runtime. Finance publishes its Reporting package while Network Operations publishes a Diagnostic package. These are competing changes to one deployment resource, not two independent installations that AWS automatically merges. Neither team has a reliable independent release boundary.

**How to interpret this decision:** This is the ownership rule supporting ADR-06 and ADR-07. Several people or teams can collaborate on a common package with one accountable release owner and coordinated workflow. Separate release ownership requires separate deployment boundaries.

**Decision:** Do not permit independent teams to deploy unrelated packages independently into the same Runtime. Assign a single accountable release owner and coordinated package. Use separate Runtimes for independently released services.

**Why / alternatives:** Sharing a physical Runtime as if it were a general-purpose multi-tenant code deployment platform creates conflicting ownership and deployment sequencing. Service-level reuse across Runtimes preserves independence.

**Consequences:** Collaboration within one repository and coordinated release is allowed. Cross-team calls require an approved endpoint, contract, compatible identity and permissions. Account for network and latency implications.

**Validation:** Confirm that team A cannot update team B's agent package or Runtime configuration and that approved cross-team invocation works. See Sections 2.1, 3.3 and 5.3.

### ADR-09 — Consumer teams own workload identities

**Status:** Working baseline; no production approval implied.

**Context:** The central platform should not assume each consuming team uses Lambda, ECS or a particular application framework. The owner of the workload knows how its credentials and trust must be established.

**Example (in plain English):** A Network Operations Lambda already has an IAM execution role. An ECS task might instead use a task role; an external script might use approved temporary AWS credentials or an approved JWT client. The team knows the workload and owns its role or client configuration. It submits that identity to the platform and configures the caller's permitted invocation actions.

**How to interpret this decision:** The platform does not invent an execution role for every possible application hosting technology. The caller's IAM role, the agent Runtime execution role and the privileged deployment role serve different purposes. ADR-10 covers the receiving side of access, which the consumer must not administer.

**Decision:** Application or automation teams retain their existing workload IAM roles, trust relationships and identity-based permissions. They supply an approved calling identity or client configuration when requesting access. The platform validates identity and compatibility.

**Why / alternatives:** Creating a new application execution role centrally for every request would couple the platform to consumer hosting and duplicate ownership. Unrestricted caller-side IAM, however, would defeat least privilege.

**Consequences:** The consuming team must configure its identity and permitted invocation actions; the platform governs the target-side controls. Access remains pending until required identities and permissions exist and are verified.

**Validation:** Test a consumer's scoped IAM permissions and denied unrelated actions, including cross-account use where supported. See Sections 4.1 and 4.2.

### ADR-10 — Platform governs Runtime and endpoint access

**Status:** Working baseline; no production approval implied.

**Context:** An application team may be able to change its own IAM policy; the agent owner must still control who can invoke its published service.

**Example (in plain English):** Assume Network Operations is in account A and Diagnostic is hosted in account B. The application owner grants its role permission to invoke the required Runtime and endpoint. The platform controls resource policies on both receiving resources. AWS requires both resource-side grants for cross-account access, as well as the caller's permission. In the same account, IAM evaluation differs; design and test the explicit restrictions rather than assuming a resource-policy allow list behaves the same everywhere.

**How to interpret this decision:** The boundary must be enforceable even when the consuming team can change its own IAM identity policy. Determine the applicable resource policies, explicit denies, organisational IAM controls and JWT constraints for the chosen account topology. For example, test that an unrelated role with broad identity permissions cannot invoke Diagnostic. See [AWS resource-based policy guidance](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/resource-based-policies.html).

**Decision:** Platform automation manages approved Runtime and endpoint resource-side access policies where applicable, and approved JWT authoriser configuration. Record the granting consumer, owner, endpoint, environment and access status. Coordinate caller-side permissions with the consumer team.

**Why / alternatives:** Relying solely on consumer-managed IAM can fail to provide the intended resource-side restriction. Giving every team broad target-policy administration weakens central governance.

**Consequences:** For IAM cross-account access, validate both Runtime and endpoint resource policies and caller identity permissions; evaluate same-account IAM policy semantics and applicable denies. JWT rules and resource-policy conditions require separate validation. A resource policy is not automatically a complete allow-list in every scenario.

**Validation:** Prove approved invocation and denied unapproved principals, wrong endpoints and revoked access. See Sections 4.1 and 4.2.

### ADR-11 — Separate provisioning and software delivery lifecycles

**Status:** Working baseline; no production approval implied.

**Context:** Applications and agents evolve at different rates from infrastructure, access policies and one another.

**Example (in plain English):** Three separate changes occur: the platform grants Service Desk access to Diagnostic; the agent team improves Diagnostic's prompt; and the application team adds a new button to its UI. The first runs the central provisioning workflow, the second the agent delivery workflow, and the third the application pipeline. None inherently requires the other two software releases.

**How to interpret this decision:** The workflows may share reusable GitHub Actions and deployment services. This is a separation of triggers, permissions and lifecycle, not necessarily three new physical pipeline products per agent. ADR-15 explains who may perform privileged AWS deployment operations.

**Decision:** Maintain three coordinated workflows: platform provisioning and access changes; agent configuration/code builds and approved release; application or consumer software release where applicable. Each has clear ownership and triggers.

**Why / alternatives:** A single pipeline for every application and agent would create release dependencies. Fully independent privileged pipelines could bypass platform policy. Separating workflows while controlling privileged deployment gives teams independence without losing governance.

**Consequences:** Coordinate prerequisites and immutable artifact/configuration references for first deployment. Subsequent code and prompt changes need approved release checks; material changes to security or infrastructure also need central review.

**Validation:** Release an application without redeploying the agent; release an agent without unrelated infrastructure changes; change access without rebuilding either. See Sections 5.2 and 5.3.

### ADR-12 — Skills are reusable agent instructions

**Status:** Working baseline; no production approval implied.

**Context:** Teams may want to reuse procedures and domain knowledge without operating an additional intelligent service for every task.

**Example (in plain English):** A skill might describe the approved procedure for diagnosing a network fault: what evidence to inspect, what checks to perform and how to summarise findings. A tool might be a Lambda or MCP operation that actually retrieves a router's status. An agent reads the skill and uses authorised tools to perform the task.

**How to interpret this decision:** A skill need not be separately hosted or independently callable. It may include instructions and supporting files, not just one prompt. Reusing it in two agents does not transfer either agent's IAM or Cedar permissions. Review skill content and any executable supporting resources under the appropriate supply-chain controls.

**Decision:** Treat skills as versioned instructions and optional supporting resources consumed by an agent. Publish approved skills for discovery and reuse. Treat tools as callable operations; treat agents as executable software capable of orchestration.

**Why / alternatives:** Making every procedure a separately hosted agent adds deployment and invocation overhead. Embedding all instructions in one prompt reduces reuse and maintainability.

**Consequences:** Skills need ownership, provenance, review, versioning and tests. Loading a skill must not confer new tool or data permissions; execution remains constrained by approved identities and policies.

**Validation:** Reuse a reviewed skill in two agents and verify it cannot introduce unauthorised tool access. See Sections 3.3, 3.4 and 6.3.

### ADR-13 — Separate user entitlements from infrastructure

**Status:** Working baseline; no production approval implied.

**Context:** People join, move and leave teams more frequently than agents are deployed. Some use cases need individual business permissions even where the application has an IAM workload role.

**Example (in plain English):** An employee moves from Service Desk to Network Operations and needs read-only diagnostic access. Routine changes should update the governed Entra group membership, rather than editing Python or provisioning a new Runtime. A temporary exception for one employee may use a reviewed, expiring entitlement keyed by a stable verified identity. If Cedar must enforce the exception, the policy or supported identity attributes must be updated through the approved mechanism and the necessary trusted identity must reach the enforcement point.

**How to interpret this decision:** A group is a source of entitlement, not a credential passed blindly in the request body. When a middleware application uses IAM/SigV4, the downstream service initially knows the workload identity, not the employee. Per-person rules are possible only with verified identity or delegation and tested policy integration. Group changes may take time to affect existing tokens or sessions.

**Decision:** Use governed Entra groups/app roles for routine human entitlements and reviewed, time-limited exceptions where individual access is needed. Manage Cedar and other business policies through version-controlled provisioning when required; do not redeploy a Runtime for routine membership changes.

**Why / alternatives:** Hard-coding user names in agent code or adding infrastructure per user is difficult to maintain and audit. Blindly trusting names in prompts or payloads is not authentication.

**Consequences:** The identity team owns group lifecycle, data owners approve record and operation permissions, and the platform manages applicable policy enforcement. User-specific decisions require trusted identity propagation and stable identifiers. Test token/session revocation behaviour.

**Validation:** Demonstrate group-based access, an individual exception with expiry and revocation, and denial of spoofed identity context. See Sections 4.1, 4.2 and 4.3.

### ADR-14 — AWS Agent Registry for discovery

**Status:** Working baseline; no production approval implied.

**Context:** As agents, skills and MCP integrations grow, teams need one discoverable inventory with ownership, versions and reuse information.

**Example (in plain English):** A new developer searches for network diagnostics and finds Diagnostic, its published invocation contract, owner and available tools in Registry. They request access through the portal. GitHub records the approved grant; deployment verification confirms whether the AWS policy was actually applied; telemetry shows whether the grant has been used.

**How to interpret this decision:** These are different questions: what exists (Registry), who should have access (approved manifests), what access is configured (reconciliation), and what has been used (telemetry). Do not assume Registry provides a complete reverse-dependency or IAM entitlement database. See [AWS Agent Registry](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/registry.html).

**Decision:** Prefer AWS Agent Registry for native discovery and publication. Keep approved desired access configuration in GitHub; use deployment verification and telemetry separately to distinguish approved, applied and observed access. Derive dependency views from manifests and Registry metadata where supported.

**Why / alternatives:** Building a second catalogue immediately duplicates managed functionality. Treating catalogue visibility as an invocation grant is insecure; assuming complete native reverse-dependency tracking may create gaps.

**Consequences:** Validate cross-account/Region discovery, record publication controls, metadata, auto-detection and dependency queries. Add a supplemental index only if required; do not put secrets in Registry records.

**Validation:** Discover an agent, request access, verify the grant, show consumers before retirement and distinguish unused permission from observed usage. See Sections 3.1, 3.4 and 6.1.

### ADR-15 — Controlled privileged agent releases (proposed)

**Status:** Proposed, requires validation; no production approval implied.

**Context:** Agent teams need to release rapidly, but deployment APIs can modify security-sensitive Runtime settings as well as software.

**Example (in plain English):** Network Operations commits a new Diagnostic prompt or Python implementation to its own GitHub repo. Its CI builds and tests an immutable release artifact. The protected deployment mechanism validates the artifact and approved settings, deploys a version and promotes the intended endpoint. The agent team is not automatically allowed to pass a new IAM role, change inbound authentication or remove network restrictions.

**How to interpret this decision:** ADR-11 separates workflows; ADR-15 restricts the credentials that can execute privileged changes. This protects platform-managed infrastructure configuration, not arbitrary agent behaviour by itself. A code change can still misuse an existing permission, so least privilege, review and tool-policy tests remain necessary.

**Decision:** Allow team-owned CI/CD to build, test and initiate releases. Use a protected platform-controlled deployment workflow or service to apply approved immutable artifacts or configuration, verify security settings and promote named endpoints. Restrict privileged credentials and role passing.

**Why / alternatives:** Broad team-owned deployment permissions are convenient but risk changing roles, auth or networking outside the approved manifest. Central manual release would undermine autonomy. A controlled automated release boundary balances the two.

**Consequences:** Define the authority split between IaC and release tooling; enforce artifact immutability, role trust, drift checks, testing and rollback. A reusable workflow alone does not guarantee isolation if its caller can acquire privileged credentials.

**Validation:** Attempt unauthorised changes to roles, configuration and endpoints and verify denial; show normal approved promotion and rollback. See Sections 4.3, 5.3 and 6.3.

### ADR-16 — Single native inbound authentication mode (proposed)

**Status:** Proposed, requires validation; no production approval implied.

**Context:** An agent or Gateway may be shared by many consumers, but those consumers must use a compatible authentication configuration. Inbound and outbound authentication are independent.

**Example (in plain English):** An AWS Lambda signs a Diagnostic invocation using its IAM role and SigV4. An authorised external client may instead have a JWT from an approved identity provider. A deployed Runtime configuration using IAM cannot simply also accept that JWT as an alternative native mode. Likewise, an IAM-facing Gateway can serve many IAM-authenticated callers and use its service role to invoke a Lambda while using OAuth for a compatible external MCP target.

**How to interpret this decision:** Inbound means who calls the component. Outbound means how the component calls its dependency. The single inbound-mode constraint does not require an instance per caller or matching inbound/outbound authentication. If both Runtime modes are required, validate the named-version endpoint approach or an intermediary before approving a design. See [Gateway outbound authentication](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-outbound-auth.html).

**Decision:** Select IAM/SigV4 or OAuth/JWT as one native inbound mode per deployed Runtime configuration; select one inbound authoriser per Gateway. Allow many separately authorised compatible callers. Configure Gateway outbound credentials per target. Expose a single-select portal field and check compatibility before approval.

**Why / alternatives:** Assuming IAM and JWT both work on one native endpoint leads to failed calls or unintended access. Creating a separate resource per caller is unnecessary. For mixed-mode consumers, evaluate separately versioned configurations/named endpoints, separate deployments or an approved authentication intermediary.

**Consequences:** IAM-first is a proposed starting pattern, not a universal mandate. Validate version-specific endpoint routing and resource policies, JWT restrictions, harness API differences, and trusted identity propagation. Additional authentication modes and offloaded Gateway authorisation are not default production configurations.

**Validation:** Prove multiple compatible callers succeed and incompatible or unauthorised callers fail; validate any mixed-mode pattern before approving it. See Sections 3.1, 4.1, 4.2 and 7.1.

### ADR-17 — Enforced model, tool and data controls (proposed)

**Status:** Proposed, requires validation; no production approval implied.

**Context:** An approved model or agent can still make an inappropriate tool request or disclose information. A prompt or provisioned guardrail is insufficient as a security boundary.

**Example (in plain English):** A Service Desk caller is allowed to invoke Diagnostic. That does not mean Diagnostic may change network devices. Its model guardrail handles supported content risks; its execution identity scopes AWS actions; Gateway policy permits a status lookup and denies a network-change tool; the downstream system enforces record-level access. A misleading prompt asking the agent to reboot a router must not override those permissions.

**How to interpret this decision:** Model guardrails, tool permissions and business-data permissions address different risks. A Gateway policy cannot protect an alternate direct path to the same backend; either prevent that path or enforce equivalent restrictions there. Test the identity actually available at each point and verify the guardrail is invoked, not merely created.

**Decision:** Require least-privilege identities, enforced model guardrails where applicable, independent tool authorisation, downstream business/data permissions, controlled integrations and positive and negative release tests. Where Cedar is required, enforce active policy at the Gateway and prevent bypass.

**Why / alternatives:** Relying on prompts or model behaviour is not deterministic access control. Relying on content guardrails alone cannot enforce business permissions. A layered design protects different boundaries independently.

**Consequences:** Platform and security teams define mandatory standards; agent teams integrate and test controls; API/data owners enforce their authoritative entitlements. Evaluations and telemetry help detect issues but do not replace preventive controls.

**Validation:** Test denied tool requests, restricted records, unsafe content where applicable, bypass paths and failure behaviour; retain evidence of the deployed configuration. See Sections 4.2, 4.3 and 6.3.

### ADR-18 — Configuration-first agents with team-owned repositories (proposed)

**Status:** Proposed, requires validation; no production approval implied.

**Context:** Many agents need a model, prompt, skills and approved tools rather than custom orchestration code. Teams still need ownership and a path to greater customisation.

**Example (in plain English):** A team wants a reporting agent that reads approved tools and responds using a system prompt. It may not need custom Python initially. The platform may provision the managed harness from configuration and create a team-owned repository for the approved settings, skills and tests. If the team later needs custom retry logic or orchestration, they can assess migration to editable Strands code.

**How to interpret this decision:** This is a proposed golden path rather than mandatory framework standardisation. AWS harness export does not automatically wire every integration (including Gateway tools and some memory configurations); inspect export notes and rebuild and test missing integrations. The repository also remains useful for agents that never migrate. See [AWS harness export](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/harness-export.html).

**Decision:** Evaluate the AWS managed harness as the default for suitable use cases, with standard Strands templates and custom code as alternatives. Create or link a team-owned GitHub repository from day one, including versioned behaviour/configuration, prompts, skills, tests and protected delivery workflows. Support controlled export or migration to editable code when required.

**Why / alternatives:** Requiring custom code for every agent duplicates orchestration. A configuration-only service with no repository or migration path constrains future development. Providing all three patterns preserves choice and governance.

**Consequences:** Validate managed harness security, feature/Region availability, invocation contract and limits. Native export can generate Strands Python, but unsupported features may require manual migration. Review generated code and migration notes; retain logical ownership and validate consumers, permissions and endpoint changes before cutover.

**Validation:** Onboard a configuration-based agent, release an approved prompt change, and demonstrate an assessed migration to custom code without bypassing deployment controls. See Sections 3.2, 3.3, 5.1 and 5.3; see also ADR-15.

### ADR-19 — Share Gateways within compatible boundaries (proposed)

**Status:** Proposed architecture direction; production topology and compatibility remain subject to validation.

**Context:** Many DevOps teams need to connect independently deployed agents to the same enterprise tools. A Gateway per agent or team unnecessarily duplicates target configurations, policies and operational responsibilities. Conversely, a single Gateway for the entire enterprise can concentrate quota, credential, policy-change and availability risks. A Gateway has one configured inbound authoriser; outbound authentication is selected per compatible target.

**Example (in plain English):** Diagnostic and Incident Summary have separate Runtimes but both need a network-status API. They can use one IAM Gateway in the same approved environment and trust boundary. Each agent has its own calling identity and permitted tools. If Finance later needs restricted financial targets with different credentials or isolation requirements, a separate Gateway may be justified; a JWT-only incoming use case may also require its own compatible Gateway.

**How to interpret this decision:** Sharing a Gateway is sharing the integration endpoint, not sharing every tool permission or the agent Runtime. Initially choose the minimum compatible Gateway deployment per environment and boundary. Physical account/network placement, blast radius, quotas, failover and private connectivity remain design work. A Gateway per team and one enterprise-wide Gateway are neither mandatory nor assumed.

**Decision:** Prefer shared, platform-managed tool-facing Gateways within compatible trust, authentication, environment and operational boundaries. For an IAM-first golden path, initially deploy one IAM Gateway per applicable environment and boundary. Add a JWT Gateway only when an approved use case requires it. Do not set a hard maximum of two. Do not create a new Gateway merely because an agent, tool or team is onboarded. Create additional Gateways when inbound authentication, sensitive target access, credentials, account/network isolation, ownership, capacity or recovery requirements justify separation. Permit direct integrations only where approved equivalent controls are enforced.

**Alternatives:** One Gateway per agent or team (rejected as a default due to duplication); one Gateway across all workloads (rejected as a universal default due to differing authentication and security boundaries); shared Gateways by compatible boundary (preferred).

**Consequences:** Central integration maintenance and reuse improve, but shared Gateways require carefully scoped roles, target credentials and per-caller tool authorisation. Changes and throttling can affect multiple teams. Evaluate actual quotas, network reachability, costs and recovery requirements. Gateway sharing does not automatically grant access to all tools.

**Validation:** Demonstrate multiple authorised agents sharing a Gateway, denied access to unapproved tools, appropriate target authentication, separation of environment and restricted domains, capacity monitoring and prevention of direct bypass when mandated. Validate the IAM and JWT configurations before production approval. Sections 3.1, 3.4, 4.2, 6.2 and 6.4 develop the detailed placement, security, resilience and cost criteria.

### ADR-20 — Mandatory end-user attribution and chargeback context (proposed)

**Status:** Proposed platform requirement; precise implementation and validation pending.

**Context:** An employee signs into an application using Microsoft Entra ID, but the application may invoke an IAM-authenticated Runtime and the agent may use IAM credentials for its Gateway and tools. AWS authenticates the immediate workload at each hop; the originating employee is not automatically known. The platform needs to trace activity to its initiator and allocate usage to the appropriate business cost centre.

**Example (in plain English):** An employee from Network Operations asks the Diagnostic Agent for a report. The application backend has authenticated the employee and supplies their stable Entra user ID, tenant ID, a request ID and an approved cost-centre reference. The backend invokes the Runtime using its service IAM role. The agent records the originating user and keeps the request correlated with subsequent tool calls. An auditor can identify the application role, agent role and originating employee. A scheduled job instead identifies its registered workload and cost centre, not a fabricated employee.

**Decision:** Require a platform-standard identity and attribution context for all invocations. For human-initiated work, a stable originating user identifier and issuer/tenant are mandatory, regardless of whether IAM or OAuth is used between components. The authenticated application backend must derive the ID from its established user session, not directly from an editable client field. For autonomous workloads, require a registered workload identifier and approved cost allocation. Human-triggered asynchronous or agent-to-agent work retains the original attribution and correlation trail; it must not silently become anonymous automation. The platform must validate the permitted actor type for the caller and reject missing or malformed required context.

An illustrative contract, not a final schema:

```json
{
  "requestId": "req-12345",
  "actor": {
    "type": "human",
    "userId": "<Entra object ID>",
    "tenantId": "<Entra tenant ID>"
  },
  "costCentre": "NET-OPS",
  "prompt": "Summarise open network incidents"
}
```

**What the user ID proves:** The IAM signature establishes the immediate AWS caller. A plain user ID in a JSON body is an assertion by that caller, not independent proof that the employee made the request. Trust that assertion for audit attribution only from an approved backend that derives it from an authenticated session; record its provenance and assurance level. Do not use it alone for individual data access or privileged tool authorisation. Where those decisions depend on the person, require appropriately validated, audience-scoped delegated tokens or signed identity assertions from an approved issuer, or independent authoritative entitlement verification bound to a verified identity. Deny the operation if its required assurance is unavailable. Full OAuth across every hop is not a platform requirement.

**Chargeback:** Retain an approved department/cost-centre reference with each request, resolved or verified against enterprise finance/identity mappings and the registered consumer's allocation rules. User department is not necessarily the cost owner. Do not accept a user-editable department field as the basis for billing. Define allocation of shared services, retries and asynchronous calls in Section 6.4; correlate measured usage and avoid double counting.

**Enforcement and ownership:** The platform team defines the request contract, approved entry-point validation, correlation, redaction, retention and audit requirements; application teams derive user context from their authenticated sessions; agent teams preserve it outside model-generated content and propagate it only to authorised recipients; security/identity and finance teams govern identity assurance and cost allocation respectively. An approved standard Runtime wrapper, intermediary or equivalent managed-harness integration must enforce the contract before model/tool execution. Where a managed harness cannot meet it, use the approved wrapper or custom Runtime pattern. Restrict bypass paths. Runtime allowlisted headers or a structured payload are transport options, not identity verification. An IAM Gateway ordinarily evaluates the authenticated IAM identity, not an arbitrary user field as an authenticated principal. JWT claims or supported trusted identity mechanisms can support stronger policy decisions. AWS IAM origin identity is preview and must not be assumed to carry the original person automatically.

**Audit:** Record a minimal stable user/workload identifier, provenance, immediate caller, logical agent, relevant tool/target and outcome, correlation ID and approved cost attribution as applicable. Maintain an end-to-end causal audit trail, using correlated platform/target records if a downstream service cannot accept user metadata. Do not require disclosure of personal data to every target or model; never log access tokens, credentials or unnecessary prompt content. For individual authorisation, correlation alone is not sufficient.

**Why / alternatives:** IAM-only authentication is useful for service-to-service security but does not by itself identify the employee. Requiring full delegated OAuth for every operation is unnecessary for many service-level decisions and may not be supported by all targets. Mandating a standard attribution contract plus stronger identity assurance where needed provides accountability without confusing a caller assertion with proof.

**Validation:** Demonstrate two employees using the same application IAM role with distinct attributable requests; reject missing IDs and disallowed actor types; prevent frontend/model spoofing; reject unauthorised per-user operations when only a plain ID is supplied; verify token validation and correlation where required. Test autonomous jobs, human-triggered async work, cross-agent correlation, cost-centre mapping, shared usage allocation, redaction and retention. See Sections 4.1, 4.2, 5.1, 6.1 and 6.4.

**References:** [Runtime custom headers](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-header-allowlist.html) · [Gateway policy conditions](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy-conditions.html) · [Microsoft Entra access tokens](https://learn.microsoft.com/en-us/entra/identity-platform/access-tokens).

These records document the reasoning behind the design baseline. Detailed implementation choices, approval records and test evidence remain to be completed in the relevant chapters. Account topology, exact Gateway count, Region selection and production security configuration are not yet locked decisions.

### ADR-21 — Direct agent invocation by default (proposed)

**Context and problem.** An enterprise with many independently deployed agents must choose whether consumers invoke each agent directly or through a shared invocation intermediary. This is distinct from the downstream agent-to-tool Gateway sharing decision in ADR-19.

**Example.** Network Operations and Service Desk discover the Diagnostic Agent through Registry and request access through the portal. Platform CI/CD configures approved Runtime access. Each consumer invokes the published endpoint with its approved identity. Alternatively, an orchestrator could discover a specialist agent exposed as an MCP-compatible capability through a Gateway integration, subject to protocol and target compatibility.

**Decision.** Prefer direct invocation of approved Runtime or harness endpoints using their configured IAM or JWT authentication. Use Gateway primarily for downstream tool connectivity. Permit Gateway-mediated agent invocation as a reviewed exception, not a mandatory hop. Evaluate direct A2A communication where appropriate.

**Rationale.** Runtime already provides native authentication and access controls; Registry provides discovery; central CI/CD governs configuration. Direct invocation avoids an unnecessary network hop, cost, latency, shared failure domain and additional identity propagation complexity. It preserves independent agent deployment and scaling.

| Alternative | Assessment |
|---|---|
| Direct Runtime invocation | Default; consumers discover endpoints and use approved identities. |
| Shared Gateway-mediated invocation | Exception; may centralise compatible invocation policies, discovery and endpoint abstraction, but adds operational dependencies. |
| Direct A2A | Evaluate for agent-to-agent interoperability; validate protocol, identity and endpoint support. |

**Exception criteria.** Consider an intermediary when a single enterprise invocation endpoint is required, central invocation policies cannot adequately be implemented at Runtime boundaries, specialist agents must be exposed as MCP-compatible tools, or endpoint abstraction has a demonstrated benefit. Document the requirement, alternatives and cost before approval.

**Consequences.** Consumers need endpoint discovery and compatible authentication. Platform owns receiving-side access controls, while consumer teams own caller identities. Registry publication never grants invocation access. Gateway-mediated invocation does not automatically propagate end-user identity or replace downstream authorisation.

**Validation.** Verify native or adapter-based Gateway-to-Runtime target compatibility, MCP/A2A contracts, IAM/JWT modes, Cedar principal and policy enforcement, end-user attribution and delegated identity, streaming and asynchronous semantics, latency, quotas, failure recovery, cost and prevention of direct invocation bypass. Record positive and negative access tests. Do not approve a template until these checks pass. See ADR-10, ADR-14, ADR-16, ADR-19 and ADR-20.

# Appendices

## Appendix A. Terminology and abbreviations

*Reserved for development.*

**Planned coverage:** Consistent AWS and enterprise architecture terminology, acronyms and definitions.

## Appendix B. AWS capability compatibility matrix

*Initial design checklist; full validation reserved for development.*

| Capability | Documented constraint / validation |
|---|---|
| Runtime inbound authentication | IAM/SigV4 or OAuth/JWT, one native inbound mode per deployed configuration; many compatible callers possible. Validate version-specific endpoints, policies and harness invocation before approving mixed-mode reuse. |
| Gateway inbound and outbound | One inbound authoriser per Gateway; target-specific outbound authentication can differ across targets. Validate target protocols and credential combinations separately. |
| Cedar | Validate principal type, schema, engine and policy enforcement state; test denied calls. |
| Runtime packaging | ECR image or direct Python ZIP in S3; validate dependencies, architecture and immutable references. |
| Registry | Current agent-registry namespace; regional auto-detection scope, visibility and publication controls. |
| IAM for Agents | Preview; validate maturity, Region and creation-time setup prior to adoption. |
| Region selection | Assess Sydney (ap-southeast-2) against current service/feature and model availability, compliance and quotas. |
| Network and observability | Validate PrivateLink, VPC integration, audit coverage and correlation. |

Record current AWS documentation, configuration evidence and dated positive and negative test results before approving a template.

## Appendix C. Sample IAM and Cedar policies

*Reserved for development.*

**Planned coverage:** Validated illustrative policies, trust relationships, least-privilege examples, authorisation tests and policy lifecycle examples.

## Appendix D. Complete manifest examples

*Reserved for development.*

**Planned coverage:** Illustrative application, agent and access requests, schema validation and generated provisioning outcomes.

## Appendix E. Requirements traceability matrix

*Reserved for development.*

**Planned coverage:** Map requirements to architectural decisions, components, verification and acceptance evidence.

## Appendix F. Official technical references

*Reserved for development.*

**Planned coverage:** Consolidated AWS and other authoritative documentation with version and applicability notes.

---

### Version history

| Version | Change |
|---|---|
| 0.1 | Established agreed document structure and completed executive summary for review. |
| 0.2 | Completed high-level solution architecture and three graphical architecture views. |
| 0.3 | Expanded Chapters 1–2 and front matter with context-first explanations, terminology and connected examples; retained original technical content and diagrams. |
| 0.4 | Replaced three architecture diagrams with eight focused views; preserved technical text and decisions. |
| 0.5 | Reviewed Chapters 1–2, ADR summary and diagram labels for AWS-native terminology, concrete implementation context and consistent ownership. |
| 0.6 | Reviewed Chapters 1–2 against AWS documentation; added account placement and Gateway strategy comparisons, clarified IAM/JWT enforcement and release controls. |
| 0.7 | Standardised the three AWS account topology diagrams and added a like-for-like resource count comparison. |
| 0.8 | Elevated AWS Agent Registry to a core capability; added high-level discovery and access inventory design, chapter placeholders and topology counts. |
| 0.9 | Strengthened Registry, authentication compatibility, agent release controls, ownership, Cedar lifecycle and guardrail enforcement. |
| 0.9.1 | Editorial review: linked navigation, context-first explanations, first Runtime creation and onboarding prerequisites. No new architecture decision is approved. |
| 0.9.2 | Added proposed configuration-driven agent patterns, team-owned repository bootstrap and controlled migration to custom agent code. |
| 0.9.3 | Expanded the executive summary and README with a complete platform lifecycle and ownership overview; clarified default managed-agent pattern, team repository handover and native harness export to editable Strands Python, including migration limitations. |
| 0.9.4 | Clarified that agents are independently provisioned callable services, application deployment is optional, and authorised scripts, jobs, agents and external workloads can consume them through a documented invocation contract. |
| 0.9.5 | Clarified authentication configuration limits, many-caller reuse, independent inbound/outbound settings, Runtime version alternatives and portal compatibility checks; consolidated recent README security and orchestration improvements. |
| 0.9.6 | Recorded Gateway sharing as proposed ADR-19 and added the initial sharing strategy, selection criteria and decision-register navigation to the README. |
| 0.9.7 | Expanded all 19 ADRs with clear context, decisions, rationale, alternatives, consequences and validation requirements; added a linked ADR index. |
| 0.9.8 | Established the README as primary reading material with a grouped decision/rationale summary; retained the SAD as the single detailed architecture reference, including all full ADRs. |
| 0.9.9 | Consolidated 22 planned chapters into eight without losing existing architecture content; updated cross-references, diagram numbering, the Registry catalogue direction and the network/PrivateLink design placeholder. |
| 0.9.10 | Explained all 19 ADRs using connected enterprise examples and explicit interpretation of each decision; clarified overlapping decisions, AWS constraints and ownership. Expanded the README decision guide and linked each ADR. Added proposed ADR-20 for mandatory end-user attribution and chargeback context, including IAM-only flows. Existing decision status and planned topology unchanged. |
| 0.9.11 | Repository housekeeping: removed eight implementation-only placeholder directories; retained their planned scope in the SAD. No change to architecture decisions or diagrams. |

**Working revision:** proposed ADR-21 added ahead of the v0.9.12 consolidation review.
