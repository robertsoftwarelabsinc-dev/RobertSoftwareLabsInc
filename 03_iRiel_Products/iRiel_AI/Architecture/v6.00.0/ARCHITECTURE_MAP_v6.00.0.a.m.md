# Domain 01 — Architecture Map

**Canonical identifier:** `v6.00.0.a.m`  
**Version:** 6.00.0  
**Status:** Proposed canonical baseline

## 1. Purpose

Defines the logical topology of iRiel and the boundaries between human surfaces, orchestration, software intelligence, model implementations, data, device runtime, and integrations.

## 2. Logical layers

1. **Human surfaces:** iRiel AppWeb, Workspace, iApps, accessibility interfaces, and device interaction surfaces.
2. **iRiel Environment:** Presence Mode, lifecycle, identity context, intent intake, capability discovery, and coordination.
3. **Control and policy:** authorization, consent, capability state, trust evaluation, and execution governance.
4. **Software Intelligence:** stable capability contracts for language, reasoning, memory, perception, multimodal interpretation, and communication.
5. **i.F.M implementations:** local foundation and specialist models selected behind capability contracts. Model identity is not exposed as a Skill dependency.
6. **Data and continuity:** encrypted internal storage, public/user-designated storage, context and memory lifecycle, and Smart Synchronization.
7. **Runtime and device substrate:** operating-system APIs, CPU/GPU/NPU, memory, storage, sandboxing, and local network interfaces.
8. **Adapters and integrations:** local protocols and explicitly authorized external integrations.

## 3. Authority boundaries

The user is the authority for consent and personal-data sharing. Identity and trust services establish authenticated principals; policy enforcement determines whether an operation is permitted. Presence coordinates but does not grant permissions. Maestro Resonance routes eligible work but does not become a policy authority. Software Intelligence defines capability behavior without binding callers to a model vendor.

## 4. Data-flow rule

A request enters through a human surface, is interpreted by Presence, checked against policy, mapped to a capability contract, and executed by an eligible local implementation. Results return through controlled presentation. Each boundary MUST preserve provenance, authorization context, and failure state.

## 5. Non-goals

This map does not prescribe a single process topology, programming language, operating-system implementation, or hardware configuration. Those choices belong to implementation specifications and must preserve the logical boundaries above.
