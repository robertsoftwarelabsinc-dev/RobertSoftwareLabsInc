# PRSL-AI Functional Domains

**Public architectural specification · Domain responsibilities and execution model**

## 1. Purpose and scope

The PRSL-AI Ecosystem is designed as a modular platform for shared intelligent capabilities. Its functional domains define clear responsibilities and boundaries so that products can coordinate work without becoming tightly coupled to one another.

This document describes the intended public architecture and a representative execution model. It does not claim that every capability is implemented or released. Implementation status must be established independently through verified engineering evidence.

The five domains covered here are:

- **PRSL-AI Identity**
- **PRSL-AI Security**
- **PRSL-AI Context**
- **PRSL-AI Memory**
- **PRSL-AI Feedback**

They are platform capabilities, not separate products or automatically separate repositories.

## 2. Domain architecture at a glance

| Domain | Primary responsibility | Typical output |
|---|---|---|
| Identity | Establish which user, device, application, or service is making a request and which identity is in scope. | Verified identity context and identity references |
| Security | Enforce authentication, authorization, policy, trust boundaries, and protection requirements. | Allow, deny, constrain, or require additional approval |
| Context | Assemble the relevant, time-bounded situation for the current interaction or task. | A scoped context package |
| Memory | Store and retrieve information deliberately retained across interactions, subject to user controls and applicable policy. | Relevant memory records or a controlled memory update |
| Feedback | Capture user and system feedback, evaluate outcomes, and support governed improvement. | Feedback records, evaluation signals, and improvement proposals |

The domains cooperate through explicit interfaces. No domain should silently assume another domain's responsibilities.

## 3. How execution works

A representative request follows this logical lifecycle. The exact implementation, ordering of internal calls, and deployment topology may vary by product and must be documented against verified implementations.

1. **Request intake:** A participating product or device submits a user request or system event with the minimum necessary metadata.
2. **Identity resolution:** Identity establishes the requesting principal and the relevant user, device, application, or service identity. An identity reference alone does not grant access.
3. **Security evaluation:** Security checks authentication state, permissions, policy, scope, and trust boundaries. Requests may be denied, limited, or paused for user approval.
4. **Context assembly:** Context gathers only the information relevant to the task, such as the current interaction, permitted device state, active application, and authorized references to memory or services.
5. **Memory retrieval, when justified:** Memory may provide retained information relevant to the task, but only within the requesting user's permissions, the task's purpose, and applicable retention and privacy rules.
6. **Orchestration:** The product-level Orchestrator coordinates the task, selects eligible capabilities, and determines what work is needed. iRiel AI has this Orchestrator role in the iRiel environment.
7. **Routing:** The transversal Router directs eligible requests or events to the appropriate destination. Maestro Resonance is the Router concept within the PRSL-AI Ecosystem; routing is distinct from orchestration.
8. **Execution and response:** Approved capabilities perform their assigned work. Results are checked against applicable policy and returned to the requesting experience.
9. **Feedback, when appropriate:** The system may record explicit user feedback or permitted operational evaluation signals. Feedback collection must follow transparency, minimization, and consent or other applicable lawful basis; it does not automatically authorize model training or unrestricted reuse.
10. **Memory update, when authorized:** If the user or product flow explicitly permits retention and the information meets the applicable rules, Memory may create, update, or expire a retained record. A task result is not automatically persistent memory.

Security is not a one-time step. It applies at relevant boundaries throughout the lifecycle, including access to memory, tools, remote services, and sensitive actions.

## 4. Domain specifications

### 4.1 PRSL-AI Identity

**Mission:** Provide a consistent way to identify the user, device, application, and service participating in an interaction.

Identity is responsible for identity resolution and identity references. It distinguishes identity from authentication and authorization:

- **Identification** answers which principal or entity is being referenced.
- **Authentication** establishes that a principal controls or is entitled to use an identity.
- **Authorization** determines what that authenticated principal may do in a particular context.

**Execution responsibilities:**
- Resolve identity references within their defined namespace and scope.
- Associate requests with the appropriate user, device, application, or service identity.
- Provide identity claims or references to Security for policy evaluation.
- Support identity lifecycle events, such as enrollment, revocation, and recovery, through controlled product-specific flows.
- Avoid exposing unnecessary identity attributes to downstream components.

**Boundary:** Identity does not independently grant permissions, bypass Security, or imply that every device or service is trusted.

#### The iRiel canonical continuity identifier

`@iriel` is the canonical identity and continuity namespace/identifier for the iRiel ecosystem. It is not an email address and must never be treated or documented as one.

The existing platform architecture also records `iriel.ai.entity` as a canonical entity identifier. These identifiers must be preserved exactly and must not be conflated: `@iriel` denotes the iRiel identity/continuity namespace, while `iriel.ai.entity` remains the canonical entity identifier recorded in the platform overview. Any change to either identifier or their formal relationship requires an explicit architecture decision.

### 4.2 PRSL-AI Security

**Mission:** Protect users, devices, data, and services by enforcing trust boundaries and access policy.

Security provides cross-cutting controls. It is involved whenever a component accesses protected data, invokes a capability, communicates with a remote service, or performs a sensitive action.

**Execution responsibilities:**
- Enforce authentication and authorization requirements.
- Apply least privilege and purpose-appropriate access.
- Evaluate permissions at service and data boundaries, not only at initial sign-in.
- Protect data in transit and at rest using mechanisms appropriate to the implementation.
- Treat external content, retrieved documents, and third-party responses as untrusted input.
- Support secure failure behavior, revocation, and auditable security-relevant events.
- Require additional confirmation for actions designated as sensitive by the product.

**Boundary:** Public documentation describes security principles, not secret keys, private endpoints, exploitable threat details, or operational configurations. Security controls and compliance claims must be substantiated by implementation and review.

### 4.3 PRSL-AI Context

**Mission:** Build a scoped representation of what matters to the current interaction or task.

Context is concerned with the present situation. It may combine the current request, conversation state, active application, permitted device signals, task state, and references returned by other authorized domains.

**Execution responsibilities:**
- Collect only context relevant to the current task.
- Track source, scope, freshness, and applicable permissions for contextual information.
- Distinguish current-session information from information intentionally retained by Memory.
- Resolve ambiguity where possible and request clarification when necessary.
- Provide downstream components with a bounded context package rather than unrestricted access to all available data.
- Discard or expire transient context according to product policy.

**Boundary:** Context is not a general-purpose permanent store. It does not convert every observation or conversation detail into long-term memory.

### 4.4 PRSL-AI Memory

**Mission:** Manage information intentionally retained for continuity across interactions.

Memory supports controlled persistence and retrieval. It is distinct from Context: Context describes what is relevant now; Memory manages what has been retained for possible future relevance.

**Execution responsibilities:**
- Accept memory writes only through authorized flows and defined retention rules.
- Associate retained information with the appropriate identity, purpose, and access scope.
- Retrieve only records relevant to an authorized task.
- Respect user controls and product rules for review, correction, expiration, and deletion.
- Apply data minimization and avoid retaining sensitive or unnecessary information.
- Preserve provenance and lifecycle metadata where required by the implementation.
- Keep transient working data separate from durable memory.

**Boundary:** Memory is not an unrestricted transcript archive, a substitute for a database owned by another product, or permission to reuse personal information for unrelated purposes. Retention, synchronization, backup, and deletion guarantees must be described only when verified for the relevant implementation.

### 4.5 PRSL-AI Feedback

**Mission:** Capture feedback and evaluate outcomes to support accountable product and platform improvement.

Feedback may include explicit user ratings, corrections, reports, task outcomes, and approved quality signals. Feedback is a governed input to evaluation, not an automatic instruction to change production behavior.

**Execution responsibilities:**
- Capture feedback through clear and appropriate product experiences.
- Record only the information necessary for the stated evaluation purpose.
- Distinguish explicit user feedback from inferred operational signals.
- Support categorization, aggregation, review, and evaluation under defined access controls.
- Route safety, privacy, security, or reliability reports to appropriate review processes.
- Convert validated findings into documented improvement proposals and controlled engineering changes.
- Track whether a proposed change is evaluated, approved, implemented, and verified.

**Boundary:** Feedback does not by itself authorize model training, profiling, disclosure, or reuse outside its stated purpose. Any use of feedback for training or other secondary purposes requires separate governance, transparency, and applicable permissions.

## 5. How the domains work together

The domains form a coordinated control and information flow:

- Identity establishes the principal and identity scope.
- Security decides whether the requested access or action is permitted.
- Context assembles the minimum relevant information for the task.
- Memory supplies or retains information only through authorized, purpose-bound operations.
- Feedback captures permitted evaluation signals and channels them into governed improvement.

The domains are complementary. For example, Memory may return a relevant record, but Security determines whether it may be accessed; Context determines whether it is relevant now; Identity establishes whose data and permissions apply.

## 6. Relationship to iRiel AI and Maestro Resonance

iRiel AI is the personal intelligence environment and Orchestrator within the iRiel ecosystem. It coordinates user intent, context, and participating capabilities while respecting domain boundaries and permissions.

Maestro Resonance is the transversal Router concept within PRSL-AI. It directs eligible requests or events to appropriate destinations. The Router does not replace the Orchestrator, and neither role overrides Identity or Security controls.

The iRiel product family may consume these platform capabilities through documented interfaces. Product-specific behavior and on-device execution must be described separately and verified for each supported implementation.

## 7. Privacy, trust, and operational principles

The public architecture is guided by the following principles:

- **Privacy by default:** minimize collection, exposure, and retention.
- **On-device first:** prefer local processing for personal workloads when appropriate and feasible.
- **Explicit boundaries:** define ownership, permissions, and interfaces between components.
- **Least privilege:** grant only the access required for the task.
- **User agency:** provide understandable controls for sensitive actions and retained information.
- **Untrusted input handling:** external content must not override trusted policy or instructions.
- **Accountability:** security-relevant actions and improvement decisions should be reviewable where appropriate.
- **Lifecycle clarity:** transient context, durable memory, feedback, and identity records have distinct purposes and lifecycle rules.

## 8. Implementation status and public disclosure

This document specifies architectural intent. It does not establish that a domain, interface, control, or workflow is implemented, tested, deployed, certified, or generally available.

Use the repository's status vocabulary consistently: **Concept**, **Proposed**, **Specified**, **In development**, **Implemented**, **Verified**, and **Released**.

Detailed schemas, protocols, internal algorithms, source code, deployment topology, credentials, private endpoints, and confidential threat models belong in controlled repositories. Public documentation should explain responsibilities and observable architectural behavior without exposing sensitive implementation details.

## 9. Change control

Changes to domain responsibilities, canonical identifiers, trust boundaries, retention principles, or cross-domain interfaces require explicit architecture review and corresponding documentation updates. Existing canonical identifiers must be preserved unless formally superseded.
