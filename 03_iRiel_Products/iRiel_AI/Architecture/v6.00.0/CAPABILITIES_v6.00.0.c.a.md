# Domain 06 — Capabilities

**Canonical identifier:** `v6.00.0.c.a`  
**Version:** 6.00.0  
**Status:** Proposed canonical baseline

## 1. Purpose

Defines Software Intelligence as the contract layer for native cognitive, perceptual, memory, and communication capabilities. It separates what the system can do from the model or algorithm used to do it.

## 2. Capability domains

The initial capability taxonomy includes Language, Reasoning, Memory, Perception, Multimodal, and Communication. Generative Capabilities are a separate optional domain governed by Domain 05. Presence Mode is the operational foundation and is specified in Domain 14; it is not merely another model capability.

## 3. Contract requirements

Every capability contract MUST define:
- Stable identifier and semantic version.
- Inputs, outputs, schemas, and supported modalities.
- Preconditions, permissions, and data classifications.
- Availability and resource requirements.
- Determinism, uncertainty, and provenance behavior.
- Error, timeout, cancellation, and degradation semantics.
- Whether execution is non-generative or generative.
- Conformance tests and compatibility requirements.

## 4. Implementation independence

A contract may have multiple local implementations: deterministic algorithms, specialist models, operating-system services, or combinations. Implementations are replaceable only when they satisfy the same contract and policy requirements. A Skill MUST NOT select a model by name or bypass Software Intelligence.

## 5. Availability model

Capability states should distinguish at least: available, unavailable, unsupported, disabled by user, denied by policy, resource-constrained, and temporarily degraded. Installed does not mean authorized; authorized does not mean supported by the current device.

## 6. Generative boundary

With Generative disabled, the system may retrieve, classify, calculate, transform under fixed rules, and render approved templates. It must not perform open-ended generative synthesis or disguise generative execution as a non-generative fallback.

## 7. Validation

Capability conformance must be tested independently from any specific i.F.M, operating system, or device model.
