# Domain 01 — Architecture Map

**Canonical identifier:** `v6.00.0.a.m`  
**Version:** 6.00.0  
**Status:** Proposed canonical baseline

## 1. Purpose

Defines the logical topology of iRiel and the boundaries between human surfaces, orchestration, Software Intelligence, model implementations, data, device runtime, and integrations. The cross-domain MR document, iRiel Software Intelligence, is the first registry entry and defines the unified intelligence architecture.

## 2. Logical layers

1. **Human surfaces:** iRiel AppWeb, Workspace, iApps, accessibility interfaces, and device interaction surfaces.
2. **iRiel Environment:** Presence Mode, lifecycle, identity context, intent intake, capability discovery, and coordination.
3. **Control and policy:** authorization, consent, capability state, trust evaluation, and execution governance.
4. **Software Intelligence architecture (MR):** cross-domain capability architecture, composition, evaluation, contract governance, and model-independent execution semantics.
5. **Capability contracts (Domain 06):** stable interfaces for language, reasoning, memory, perception, multimodal interpretation, and communication.
6. **i.F.M implementations:** local foundation and specialist models selected behind capability contracts. Model identity is not exposed as a Skill dependency.
7. **Data and continuity:** encrypted internal storage, public/user-designated storage, context and memory lifecycle, and Smart Synchronization.
8. **Runtime and device substrate:** operating-system APIs, CPU/GPU/NPU, memory, storage, sandboxing, and local network interfaces.
9. **Adapters and integrations:** local protocols and explicitly authorized external integrations.

## 3. Authority boundaries

The user is the authority for consent and personal-data sharing. Identity and trust services establish authenticated principals; policy enforcement determines whether an operation is permitted. Presence coordinates but does not grant permissions. Maestro Resonance routes eligible work but does not become a policy authority. MR defines Software Intelligence architecture; Domain 06 specifies capability contracts; Domain 05 governs implementation routing and i.F.M selection.

## 4. Data-flow rule

A request enters through a human surface, is interpreted by Presence, checked against policy, mapped through the Software Intelligence contract architecture, and executed by an eligible local implementation. Results return through contract validation and controlled presentation. Each boundary MUST preserve provenance, authorization context, and failure state.

## 5. Non-goals

This map does not prescribe a single process topology, programming language, operating-system implementation, or hardware configuration. Those choices belong to implementation specifications and must preserve the logical boundaries above.
