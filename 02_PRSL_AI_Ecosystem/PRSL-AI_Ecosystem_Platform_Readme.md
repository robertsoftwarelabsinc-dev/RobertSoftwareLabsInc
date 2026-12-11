# PRSL-AI Ecosystem Platform

**Foundational platform and architectural overview**

<p align="center">
  <img src="../assets/branding/prsl-ai-official-emblem.jpg" alt="Official PRSL-AI Ecosystem emblem" width="240" />
</p>

<p align="center">
  <img src="../assets/branding/prsl-ai-ecosystem-banner.svg" alt="PRSL-AI Ecosystem supporting banner" width="100%" />
</p>

## 1. Overview

The PRSL-AI Ecosystem Platform is the technological foundation intended to connect intelligent capabilities, services, applications, and device experiences across the ecosystem.

The platform is documented as an evolving architecture. This overview records public architectural direction without exposing private source code, credentials, deployment details, or confidential implementation specifications.

## 2. Brand and presentation

The official PRSL-AI emblem is the master identity artwork stored at [assets/branding/prsl-ai-official-emblem.jpg](../assets/branding/prsl-ai-official-emblem.jpg). Its monogram and shield must not be approximated or replaced. The horizontal SVG is a supporting typographic banner and intentionally contains no substitute monogram.

PRSL-AI follows the Robert Software Labs institutional visual foundation: Obsidian black, forest green, emerald accents, and silver/soft-white typography. Its ecosystem materials may use more prominent emerald accents and restrained geometric network motifs.

The visual identity does not imply implementation status, certification, or technical guarantees. See [Brand Guidelines](../BRAND_GUIDELINES.md).

## 3. Architectural objectives

- Provide shared foundations for intelligent services and connected experiences.
- Support modular components with explicit responsibilities and interfaces.
- Enable continuity across supported applications and devices.
- Prefer local processing for personal or sensitive workloads when appropriate.
- Allow remote capabilities where required, with clear privacy and security boundaries.
- Support accessibility, resilience, maintainability, and responsible evolution.

## 4. Ecosystem components

### iRiel AI — Orchestrator

iRiel AI is the primary personal intelligence environment within the ecosystem. Its architectural role is **Orchestrator**: coordinating user intent, context, tools, and participating capabilities to deliver a coherent experience.

Orchestration does not imply unrestricted access to every service or data source. Each integration must operate within explicit permissions and boundaries.

### Maestro Resonance — transversal Router

Maestro Resonance is a transversal Router concept of the PRSL-AI Ecosystem. It is responsible, at the architectural level, for directing requests, events, or capability calls toward appropriate destinations.

The Router and Orchestrator are complementary, not interchangeable:
- The Orchestrator coordinates the overall task and experience.
- The Router handles the routing decision or delivery across eligible components.

### Functional domains

The platform's shared capabilities are organized into five cooperating domains: **Identity, Security, Context, Memory, and Feedback**. They are architectural responsibilities, not separate products by default.

At a high level, a request is associated with an identity, evaluated against security policy, enriched with task-relevant context, and supplied with authorized memory when appropriate. The Orchestrator coordinates the work; the Router directs eligible calls to participating capabilities. Permitted feedback may then support governed evaluation, while memory is updated only through authorized retention flows.

Security remains active across relevant boundaries rather than acting as a single preliminary check. Context is scoped to the current task; Memory handles deliberate persistence; Feedback does not automatically authorize model training or unrelated reuse.

See [PRSL-AI Functional Domains — public specification](PRSL-AI_Domains_Architecture.md) for the detailed domain responsibilities, execution lifecycle, privacy boundaries, and status qualifications.

### Entity model

The canonical entity identifier confirmed for this architecture is:

`iriel.ai.entity`

This identifier must be preserved exactly. It is a canonical entity identifier, not an email address. Other identifiers must not be renamed or expanded without an explicit architecture decision.

The iRiel continuity namespace `@iriel` is documented separately in the [Functional Domains specification](PRSL-AI_Domains_Architecture.md#the-iriel-canonical-continuity-identifier). It is not an email address and must not be conflated with `iriel.ai.entity`.

## 5. Presence Mode and model execution

Presence Mode is designed around local/on-device language models. Its intended direction is to make local intelligence a first-class part of the personal experience.

Where web search is needed, the intended flow is to retrieve external information and use a local model for synthesis where technically appropriate. Retrieval and synthesis are separate operations: external content is untrusted input and must not override system policy, user permissions, or application security boundaries.

Actual model availability, fallback behavior, supported devices, and execution guarantees must be documented against verified implementations before being presented as released capabilities.

## 6. Experience and interface direction

The public experience direction emphasizes a minimal interface connecting **iRiel** and **iSpace**. The interface should prioritize clarity, continuity, and low interaction overhead.

### Orb Glass

Orb Glass is a visual concept with static outer geometry. Motion is limited to the internal luminous band; the outer geometry is not intended to deform or animate. This is a design constraint, not a statement that a production implementation already exists.

## 7. Trust boundaries and security

The platform should use explicit trust boundaries between:
- User and device.
- Local processing and remote services.
- First-party components and third-party integrations.
- Retrieved external content and trusted instructions.
- Identity, authentication, authorization, and application data.

Security-sensitive operations require authentication, authorization, least privilege, secure transport, appropriate storage protection, and auditable behavior. Public documentation intentionally omits secrets, private endpoints, keys, and exploitable operational details.

## 8. Privacy and data handling

The architectural direction favors data minimization, local processing where practical, purpose limitation, transparent permissions, and user control. Each product must document its own data flows, retention, synchronization, and deletion behavior before release.

## 9. Lifecycle and implementation status

Architecture documents describe intended behavior. They do not establish that a capability is implemented, tested, deployed, or generally available.

Use these labels consistently:
- **Concept:** an idea or experience direction.
- **Proposed:** a candidate design awaiting approval.
- **Specified:** requirements and behavior have been documented.
- **In development:** implementation work is underway.
- **Implemented:** code exists for the stated scope.
- **Verified:** the implementation has passed defined tests.
- **Released:** available to its intended users.

## 10. Change control

Changes to canonical identifiers, component responsibilities, trust boundaries, or cross-product contracts require explicit review and documentation. Existing confirmed identifiers and decisions must be preserved unless formally superseded.

## 11. Scope of this document

This document is a public foundation. Detailed protocols, source code, internal diagrams, deployment topology, threat models, credentials, and unreleased specifications belong in their appropriate controlled repositories.
