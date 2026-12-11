# PRSL-AI Build Intelligence
## Foundational Architecture & Technical Specification

**Institution:** Robert Software Labs, Inc.  
**Ecosystem:** PRSL-AI Ecosystem  
**Product:** PRSL-AI Build Intelligence  
**Document ID:** PRSL-AI-BI-FAS  
**Document Version:** 0.1.0  
**Status:** Foundational specification — proposed architecture, not an implementation claim  
**Owner:** Robert Software Labs, Inc.  
**Product tagline:** Imagine. Architect. Build. Create.

---

## 1. Executive decision

PRSL-AI Build Intelligence is both:

1. An independent creative software engineering product and working environment.
2. A shared engineering-capability provider within the PRSL-AI Ecosystem.

It transforms human intent into digital products and software outcomes through AI-assisted engineering, reusable tools, agents, automation, and multimodal workflows.

The product is not defined as a code generator or as a ChatGPT-only plugin. The plugin is one integration surface. The engineering engines, capability contracts, governance, and execution services constitute the product's reusable technical foundation.

**Architectural principle: Build Once. Expose Capabilities. Integrate Everywhere.**

## 2. Institutional and ecosystem position

Robert Software Labs, Inc. owns the product direction and its institutional identity.

The PRSL-AI Ecosystem supplies shared foundations and governance. Participating products retain their own identities, user experiences, responsibilities, and authorization boundaries.

| Entity | Primary role | Relationship to Build Intelligence |
|---|---|---|
| PRSL-AI Ecosystem | Shared technology foundation | Defines common principles, domains, and interoperability boundaries |
| iRiel AI (`iriel.ai`) | Personal Intelligence Environment and product-level Orchestrator | Consumes authorized engineering capabilities to turn personal intent into digital outcomes |
| PRSL-AI Agent (`agent.prsl.ai`) | Agent experience and task execution | Consumes authorized engineering capabilities for delegated engineering tasks |
| PRSL-AI Build Intelligence | Creative Software Engineering Environment and capability provider | Owns reusable engineering capabilities and its independent product experience |
| Maestro Resonance | Transversal Router concept | Routes eligible capability requests between authorized ecosystem components; does not replace product orchestration |

The roles above are architectural responsibilities. They do not assert that every named entity, endpoint, or integration is currently deployed.

### 2.1 Separation of responsibilities

- iRiel owns its personal interaction, user context, and product-level orchestration.
- PRSL-AI Agent owns its agent interaction and task lifecycle.
- Build Intelligence owns engineering-domain planning and execution capabilities exposed through explicit contracts.
- Maestro Resonance may route eligible requests; it does not independently grant authorization or assume the consumer's orchestration responsibility.
- PRSL-AI shared domains provide identity, security, context, memory, and feedback responsibilities according to their governing specifications.

No consumer must embed or duplicate Build Intelligence's internal engines. No consumer receives unrestricted access merely because it belongs to the same ecosystem.

## 3. Product scope

### 3.1 Included capabilities

- Software and application development.
- Website, interface, and digital-experience creation.
- Code generation, editing, analysis, refactoring, debugging, and documentation.
- System architecture, API design, and technical specifications.
- Agent, tool, and workflow construction.
- MCP server, tool, and resource development.
- Reusable Skills and capability packages.
- Multimodal creation and integration.
- Testing, build, deployment, and maintenance workflows.

### 3.2 Explicit non-goals

- Replacing iRiel AI as the Personal Intelligence Environment.
- Replacing PRSL-AI Agent as an independent agent experience.
- Requiring a single model, AI vendor, cloud, or user interface.
- Giving agents unrestricted access to files, credentials, networks, or deployment targets.
- Claiming production readiness, compliance, or security certification without evidence.
- Splitting every Studio into a separate microservice before scale or isolation requirements justify it.

## 4. Product surfaces and capability consumers

Build Intelligence has an independent product surface and exposes reusable capabilities to authorized consumers.

### 4.1 Independent product surface

The product experience provides project creation, workspace and artifact navigation, engineering sessions, approvals, execution visibility, and delivery results. Its interface should keep complexity understandable and preserve user control.

### 4.2 Ecosystem capability surface

Consumers integrate through versioned APIs and/or MCP interfaces. The contract must describe:

- Capability discovery and identifiers.
- Input and output schemas.
- Authentication and authorization context.
- Execution mode and resource limits.
- Progress, cancellation, and timeout behavior.
- Approval requirements.
- Error taxonomy and retry semantics.
- Artifact references and provenance.
- Audit and trace correlation.

### 4.3 Consumer-specific behavior

**agent.prsl.ai** may request scoped capabilities such as code analysis, project scaffolding, implementation, testing, or MCP development. The Agent remains responsible for its own task lifecycle and user-facing orchestration.

**iriel.ai** may request capabilities to create personal applications, websites, tools, and workflows. iRiel remains responsible for personal interaction, context, continuity, and user-facing orchestration.

Other ecosystem entities may become consumers only through explicit registration, compatible contracts, and authorization.

## 5. Logical system architecture

The system is organized into six logical layers. These are architectural boundaries, not a mandatory one-to-one mapping to deployable services.

### Layer 1 — Experience

- Independent Build Intelligence workspace.
- Project and artifact views.
- Conversational and multimodal interaction.
- Approval and execution visibility.
- Consumer integration surfaces.

### Layer 2 — Intelligence and orchestration

- Intent interpretation.
- Engineering task planning and decomposition.
- Capability selection.
- Workflow coordination.
- Agent coordination within the Build Intelligence domain.
- Progress and result management.

The Build Intelligence orchestrator coordinates engineering work. It does not replace iRiel's or the Agent's product-level orchestrator.

### Layer 3 — Creative Engineering Engines

- Web Engine.
- Code Engine.
- Agent Engine.
- MCP and Tools Engine.
- Skills Engine.
- Architecture Engine.
- Multimodal Engine.
- DevOps Engine.

### Layer 4 — PRSL-AI Core Services adapters

- Identity integration.
- Security and policy integration.
- Context integration.
- Memory integration where explicitly authorized.
- Feedback and evaluation integration.
- Storage and artifact references.
- AI provider adapters.
- Observability and audit interfaces.

Build Intelligence consumes shared services through documented contracts; it must not silently redefine their ownership.

### Layer 5 — Execution and integration

- Local execution environments.
- Isolated containers or sandboxes.
- Git and GitHub integrations.
- MCP clients and servers.
- Remote execution workers where justified.
- Cloud and deployment adapters.

### Layer 6 — Governance and continuity

- Policy enforcement.
- Human approval gates.
- Audit events and traceability.
- Project and artifact versioning.
- Reproducibility metadata.
- Retention and deletion rules.
- Operational evaluation.

## 6. Eight Engineering Studios

Studios are functional product domains. They may initially be implemented as modules in a modular monolith or a small number of services. Service extraction must be justified by independent scaling, security isolation, release cadence, or operational ownership.

| Studio | Responsibility | Representative outputs |
|---|---|---|
| Web Studio | Websites, landing pages, web applications, responsive interfaces | Web projects, UI components, prototypes |
| Code Studio | Software engineering and code lifecycle | Source changes, tests, documentation, patches |
| Agent Studio | Agent design and workflow automation | Agent definitions, workflows, tool plans |
| MCP Studio | MCP servers, tools, resources, and integrations | MCP packages, schemas, integration adapters |
| Skills Studio | Reusable Skills and specialized workflows | Skill packages, instructions, workflow definitions |
| Architecture Studio | System and solution architecture | Architecture decisions, diagrams, API and data specifications |
| Multimodal Studio | Text, image, audio, video, and modality integration | Media assets, multimodal workflows, adapters |
| DevOps Studio | Build, test, delivery, deployment, and operations | Build artifacts, test reports, deployment plans |

## 7. Technology direction

The following is the recommended baseline, subject to validation against the actual repositories, deployment constraints, and team capabilities.

| Area | Recommended direction | Rationale |
|---|---|---|
| Core services and MCP | TypeScript + Node.js | Shared contracts, integrations, tools, and orchestration |
| Product interfaces | React + TypeScript | Reusable web interfaces and typed UI components |
| Specialized AI/data workloads | Python | Model tooling, data processing, and specialized pipelines |
| Interoperability | MCP + versioned HTTP APIs | Tool and capability access across compatible clients |
| Version control and collaboration | Git + GitHub | Source of truth, review, traceability, CI |
| Execution isolation | Docker/OCI containers and sandboxing | Reproducible and bounded project execution |
| Runtime placement | Local-first with optional cloud workers | User control with remote capacity when needed |
| Persistence | Adapter-based storage interfaces | Avoid premature dependence on one storage vendor |
| AI providers | Provider adapters and model registry | Provider independence and controlled model selection |

A technology becomes an implementation fact only after it appears in the repository, passes relevant checks, and is recorded as implemented or verified.

## 8. Capability contract model

Every exposed capability should follow a common envelope. The following is a conceptual contract, not a published API schema:

- `contract_version`: version of the capability contract.
- `request_id`: unique request identifier.
- `trace_id`: correlation identifier across components.
- `consumer`: registered requesting entity.
- `principal_context`: authenticated identity reference and scoped claims.
- `capability`: stable capability identifier and requested version.
- `input`: schema-validated task input.
- `execution_constraints`: allowed environment, time, resource, and network constraints.
- `approval_context`: required approval state for consequential actions.
- `result`: typed output or artifact references.
- `status`: accepted, running, awaiting_approval, succeeded, failed, or cancelled.
- `error`: structured, non-secret error information.

### 8.1 Contract requirements

1. Validate consumer identity and authorization at the capability boundary.
2. Validate inputs against a versioned schema.
3. Apply least privilege and task-scoped resource access.
4. Make long-running work observable and cancellable.
5. Return artifact references rather than leaking unrestricted filesystem paths.
6. Support idempotency or explicit duplicate-request behavior for retryable operations.
7. Emit traceable audit events for security-relevant actions.
8. Never treat a consumer identity or routing decision as authorization by itself.
9. Keep secrets out of prompts, logs, artifacts, and ordinary result payloads.
10. Version contracts independently from internal implementation.

### 8.2 Capability naming

Use stable, namespaced identifiers with explicit versions. A proposed product/entity identifier such as `build.prsl.ai.intelligence` is a candidate naming convention, not a registered canonical identifier. Registration must follow the ecosystem's identifier governance and must not collide with existing canonical identifiers.

## 9. Execution lifecycle

A representative engineering request follows this lifecycle:

1. A user expresses an intent through Build Intelligence, iRiel, or PRSL-AI Agent.
2. The consumer's own orchestrator clarifies intent and defines the task boundary.
3. The consumer requests a capability using a versioned contract.
4. Identity resolves the principal and consumer; Security evaluates authorization and policy.
5. Build Intelligence plans the engineering work and selects eligible engines and tools.
6. The execution planner determines the required workspace, data access, network access, model/provider, resource limits, and approval gates.
7. Sensitive or consequential actions pause for explicit approval.
8. Work executes in an appropriately isolated environment.
9. Outputs are validated and returned as typed results and controlled artifact references.
10. The consumer presents the result and manages its own user-facing continuity.
11. Permitted feedback and audit events are recorded under their respective governance rules.

Security applies at every relevant boundary, not only at request intake.

## 10. Security, privacy, and governance

Mandatory design requirements:

- Privacy by Default and data minimization.
- Local-first processing where appropriate and feasible.
- Least-privilege identity and authorization.
- Tenant, project, and workspace isolation.
- Sandboxed execution for generated or untrusted code.
- Explicit filesystem, process, and network permissions.
- Secret isolation and managed credential references.
- External content and tool output treated as untrusted input.
- Human approval for publishing, deployment, destructive changes, external communication, and other policy-designated consequential actions.
- Auditable actions without logging secrets or unnecessary personal data.
- Defined retention, export, correction, and deletion behavior.
- Secure cancellation, timeout, and failure behavior.

No public claim of certification, complete security, or regulatory compliance may be made without a verified assessment.

## 11. Project continuity and artifact management

A project should have a stable project identifier, owner/tenant scope, repository association where applicable, artifact references, version history, execution history, and policy context.

Continuity must distinguish:

- Transient task context.
- Durable project metadata.
- Source-controlled artifacts.
- Generated build outputs.
- User-approved retained information.
- Operational audit records.

A task transcript is not automatically durable memory. A project artifact must not become accessible to another consumer merely because both belong to the same ecosystem.

## 12. Integration strategy

### ChatGPT and Codex

The plugin is an integration and access surface. Depending on host support, it may combine Skills, MCP tools, and MCP Apps. It must not contain the only copy of core engineering logic.

### iRiel AI

iRiel accesses the same governed capabilities through its own integration adapter. It retains its minimal, intent-first interaction model and personal orchestration responsibilities.

### PRSL-AI Agent

The Agent accesses engineering capabilities through a separate consumer identity and authorization scope. Its task orchestration remains independent.

### Maestro Resonance

Maestro may route eligible requests to Build Intelligence or other destinations. Routing must preserve identity, authorization, trace context, and consumer boundaries. Maestro is not a substitute for the consumer orchestrator or the Security domain.

### External consumers

External integrations require explicit registration, scoped credentials, contract compatibility, rate limits, and revocation support.

## 13. Delivery roadmap

| Release milestone | Scope | Exit evidence |
|---|---|---|
| Foundation v1.0 | Product specification, repository structure, capability contracts, security model, Skills and MCP foundation | Reviewed architecture, schemas, runnable minimal service, tests and documentation |
| Creative Engineering v1.1 | Web Studio, Code Studio, Architecture Studio | Demonstrable project workflow with tests and controlled artifacts |
| Intelligence v1.2 | Agent Studio, Skills Studio, MCP Studio; initial Agent and iRiel integrations | Contract tests, consumer authorization tests, end-to-end demonstrations |
| Multimodal v1.3 | Multimodal Studio and provider adapters | Supported modality tests, provenance and permission handling |
| Production v2.0 | DevOps Studio, isolated execution, deployment and operational governance | Security review, reproducible builds, CI/CD evidence, operational runbooks |

Milestones are targets, not claims of completion. Release approval requires evidence.

## 14. Verification and acceptance criteria

The Foundation milestone is not complete until all of the following are demonstrated:

- Architecture and domain ownership are documented and reviewed.
- Capability schemas are versioned and validated.
- Consumer identity and authorization are enforced.
- Unauthorized consumers and cross-project access are denied.
- Tool execution is bounded by explicit resource and network policy.
- Consequential operations require the applicable approval.
- Long-running operations expose status and cancellation.
- Results include typed outputs and controlled artifact references.
- Audit and trace correlation work without exposing secrets.
- Automated tests, type checks, lint, and build pass.
- Documentation distinguishes proposed, implemented, verified, and released status.

## 15. Status vocabulary and change control

Use these statuses consistently:

- **Concept:** idea or exploratory direction.
- **Proposed:** candidate design awaiting approval.
- **Specified:** requirements and behavior documented.
- **In development:** implementation underway.
- **Implemented:** code exists for the stated scope.
- **Verified:** defined checks have passed.
- **Released:** available to its intended users.

Changes to entity responsibilities, canonical identifiers, security boundaries, capability contracts, or retention behavior require architecture review and corresponding documentation updates.

The product owner and authorized maintainers approve changes according to institutional governance. Proposed identifiers in this document must not be treated as canonical until formally registered.

## 16. Branding direction

Build Intelligence has a distinct product identity within the Robert Software Labs and PRSL-AI family.

The approved creative direction for the product icon is restrained lilac and violet, using lavender and deep indigo derivatives. The icon should remain simple and legible at small sizes, favoring a minimal monogram/symbol over a platform-style composition.

Proposed palette:

- Lavender: `#D8C4FF`
- Lilac: `#B58AFF`
- Violet: `#874BFF`
- Deep purple: `#32105F`
- Dark indigo: `#140A2B`

This is a product-level visual direction. It does not replace the institutional PRSL-AI master emblem or the corporate brand guidelines.

## 17. Final product definition

**PRSL-AI Build Intelligence is a multimodal AI-powered creative software engineering product and shared capability provider within the PRSL-AI Ecosystem.** It transforms human ideas into functional digital products, applications, interfaces, developer tools, Skills, MCP agents, and connected software experiences.

It serves as an independent engineering environment and exposes reusable, governed capabilities to authorized ecosystem consumers, including `agent.prsl.ai` and `iriel.ai`, without merging their identities or duplicating the underlying engineering engines.

**Imagine. Architect. Build. Create.**

---

**Robert Software Labs, Inc.**  
**PRSL-AI Ecosystem**  
**PRSL-AI Build Intelligence**

*Document version 0.1.0 — Foundational specification.*
