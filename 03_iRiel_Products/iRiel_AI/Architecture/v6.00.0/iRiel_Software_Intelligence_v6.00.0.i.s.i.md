# MR — iRiel Software Intelligence

**Canonical identifier:** `v6.00.0.i.s.i`  
**Registry position:** First — Meta-Root (MR)  
**Version:** 6.00.0  
**Status:** Proposed canonical baseline  
**Scope:** Cross-domain Software Intelligence architecture

## 1. Purpose

MR defines the unified Software Intelligence architecture of iRiel. It establishes how intelligence capabilities are represented, composed, governed, discovered, selected, executed, evaluated, and exposed to the iRiel Environment and developer-facing Skills.

MR is the architectural entry point for the intelligence system. It is cross-domain and does not replace the numbered domains. It provides their shared intelligence architecture and the boundaries that connect them.

## 2. Architectural position

Software Intelligence is a software capability system, not a single model, model family, chatbot, or generative engine. It combines deterministic software, specialist algorithms, local services, and eligible iRiel Foundation Models (i.F.Ms) behind stable contracts.

The architecture separates:

- **Presence and orchestration:** operational continuity, intent lifecycle, context coordination, and capability discovery, specified primarily in Domain 14.
- **Software Intelligence:** capability contracts, composition, evaluation, and execution semantics, governed by this MR domain and detailed in Domain 06.
- **Intelligence routing:** implementation selection, local execution eligibility, i.F.M taxonomy, and Generative isolation, detailed in Domain 05.
- **i.F.M implementations:** replaceable local model implementations that may support one or more capability contracts.
- **Skills:** task-level compositions that consume Software Intelligence contracts without depending directly on model identities.

## 3. Core architecture responsibilities

Software Intelligence MUST provide:

1. A canonical capability vocabulary and registry.
2. Versioned contracts for inputs, outputs, state, errors, and events.
3. Capability composition and coordination semantics.
4. Model- and provider-independent implementation adapters.
5. Discovery of installed, supported, authorized, enabled, and resource-eligible implementations.
6. Provenance, confidence, uncertainty, and result-quality representation where applicable.
7. Deterministic and specialist execution paths alongside optional model-backed paths.
8. Resource-aware execution requests and cancellation behavior.
9. Conformance, compatibility, and regression evaluation.
10. Explicit capability availability and degradation states.

## 4. Relationship with Presence Mode

Presence Mode is the operational foundation that maintains the iRiel interaction lifecycle and coordinates user intents. Software Intelligence supplies the capability system Presence can invoke.

Presence MUST NOT be implemented as a generative model dependency. Software Intelligence MUST NOT assume that Presence can grant permissions. Every invocation remains subject to identity, consent, policy, data classification, and device resource constraints.

## 5. Relationship with i.F.Ms

i.F.Ms are implementation resources, not the public capability contract. A capability may be implemented by deterministic code, a specialist local model, a foundation model, an operating-system service, or a composition of these.

The mapping between capability contracts and i.F.M implementations is owned by Domain 05. Callers MUST NOT depend on model names, vendors, weights, file paths, or runtime-specific interfaces.

Multiple implementations may satisfy one contract if they pass the same conformance requirements. An implementation change MUST NOT silently alter the contract's permissions, data handling, provenance, or generative classification.

## 6. Generative independence

Generative Capabilities are optional extensions and MUST NOT be a prerequisite for Presence Mode or fundamental Software Intelligence.

When Generative is disabled:

- No generative implementation may be invoked directly, indirectly, as a fallback, or through an integration.
- Non-generative capabilities remain eligible when installed, supported, authorized, enabled, and resource-eligible.
- Deterministic rules, retrieval, search, structured extraction, calculations, classifiers, bounded planners, and approved templates may remain available.
- The system MUST disclose when a requested operation requires unavailable generative execution.
- The system MUST NOT misrepresent retrieval or template assembly as unrestricted open-ended generation.

The user setting is enforced at the execution and policy boundaries, not only in the interface.

## 7. Capability lifecycle and availability

A capability's state MUST distinguish at least:

- Defined: contract exists in the registry.
- Installed: implementation is present on the device.
- Supported: current platform and hardware meet declared requirements.
- Authorized: policy permits the operation for this principal and context.
- Enabled: user or administrator settings allow its use.
- Resource-eligible: current resources permit execution.
- Operational: required dependencies are healthy and execution can proceed.

No single state implies another. A capability is invocable only when all applicable conditions are satisfied.

## 8. Composition and execution flow

A typical flow is:

1. Presence receives and interprets an intent.
2. Policy and identity boundaries evaluate the requested operation.
3. Software Intelligence resolves the required capability contract or composition.
4. Domain 05 selects an eligible local implementation.
5. The implementation executes under Domain 11 runtime constraints.
6. Results are validated against the contract and enriched with applicable provenance and uncertainty.
7. Presence presents the result through an accessible human surface.

This flow is conceptual; implementations may use event-driven or other topologies while preserving the same boundaries.

## 9. Evaluation and quality

Every capability requires contract-level tests independent of a specific model. Model-backed implementations additionally require task-specific quality, safety, latency, resource, and regression evaluation. Evaluation data and telemetry remain local by default; export requires explicit authorization.

## 10. Security, privacy, and accessibility

Software Intelligence MUST enforce least privilege, data minimization, explicit authorization, secure execution boundaries, and fail-closed behavior for protected operations. Inputs from integrations and external sources are untrusted data.

Capability contracts MUST support accessible input and output representations where relevant, including text, voice, assistive technologies, localization, and multimodal alternatives. Accessibility is not delegated solely to the presentation layer.

## 11. Zero-Cloud and device sovereignty

Core Software Intelligence MUST remain operable without cloud services. Local implementations are preferred and must expose resource requirements. Optional external integrations, if ever enabled by a separate user decision, remain isolated adapters and cannot become hidden dependencies of core capability contracts.

Smart Synchronization Technology may provide authorized continuity of eligible capability state and user data between trusted iRiel Devices. It does not imply that model execution or private data must be moved to a cloud service.

## 12. Domain relationships

- Domain 00: constitutional principles.
- Domain 01: ecosystem topology and layer boundaries.
- Domain 02: dependency and authority relationships.
- Domain 03: global contract invariants.
- Domain 04: context and memory lifecycle.
- Domain 05: routing, i.F.M taxonomy, and Generative isolation.
- Domain 06: detailed capability contracts.
- Domain 08: privacy, security, and accessibility controls.
- Domain 09: identity and trust.
- Domain 11: local runtime and resource constraints.
- Domain 14: Presence Mode and operational coordination.
- Domain 15: developer APIs, SDKs, and Skills.

## 13. Conformance

An implementation conforms to this MR domain only when capability contracts are model-independent, generative execution is independently controllable, authorization is enforced outside the UI, non-generative paths are testable, and all relevant domain invariants are preserved.

This document defines architecture direction and requirements. It is not evidence that a particular capability, model, cryptographic mechanism, or device implementation is already available or verified.
