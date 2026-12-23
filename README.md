# Enterprise AgentCore Platform

An enterprise reference architecture for building, deploying and governing agentic AI solutions on AWS using Amazon Bedrock AgentCore.

## Purpose

The platform is designed to support multiple independent application and agent development teams through consistent infrastructure provisioning, security controls, deployment workflows and operational standards.

This is an independently developed reference design, not an implementation or description of any particular organisation's internal systems.

## High-level architecture

```mermaid
flowchart TD
    ID[Enterprise identity provider]
    DEV[Development teams] --> PORTAL[Developer portal]
    ID --> PORTAL
    PORTAL --> PR[GitHub configuration and pull requests]
    PR --> CI[Platform provisioning pipeline]
    CI -. Approved resource configuration .-> RT[AgentCore Runtime endpoints]
    ID --> APPS[Business applications]
    APPS --> RT
    RT --> MODEL[Amazon Bedrock models]
    RT --> GW[AgentCore Gateway]
    GW --> API[Authorised enterprise APIs and tools]
    REG[AWS Agent Registry] --> PORTAL
```

The platform team governs common capabilities and controls; delivery teams own their application and agent software. The control plane provisions approved resources, while business applications invoke authorised agent endpoints independently.

## Documentation

The Solution Architecture Document is the detailed design baseline. It covers:

- High-level architecture, scope and operating model
- AWS accounts, AgentCore components and networking
- Enterprise identity, authorisation and security
- Developer portal, declarative manifests and CI/CD
- Observability, resilience, agent lifecycle and FinOps
- Reference architecture patterns, roadmap and architecture decisions

The full architecture baseline and editable diagrams will be added after repository visibility has been confirmed.

## Project status

Architecture design in progress. The reference implementation and infrastructure automation are not yet deployed.

## AWS references

- [Amazon Bedrock AgentCore documentation](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/)
- [AWS Agent Registry](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/registry.html)
