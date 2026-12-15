# Domain 15 — Developer Platform

**Canonical identifier:** `v6.00.0.d.p`  
**Version:** 6.00.0  
**Status:** Proposed canonical baseline

## 1. Purpose

Defines the developer-facing contract surface for APIs, SDKs, Skills, capability access, Guardian Intelligence, and feedback.

## 2. Developer contract

APIs and SDKs expose versioned, typed contracts for intents, schemas, entities, capabilities, events, permissions, and lifecycle. Public interfaces must document inputs, outputs, side effects, error states, resource requirements, and compatibility guarantees.

## 3. Skills boundary

Skills express task-level behavior and depend on Software Intelligence capability contracts. Skills MUST NOT bind to specific i.F.M names, weights, vendors, or runtime internals. They cannot bypass Presence, authorization, data classification, or policy enforcement.

## 4. Layered exposure

The platform should distinguish public developer APIs, first-party privileged interfaces, internal implementation contracts, and restricted security interfaces. Each layer has explicit access, stability, and compatibility rules. Internal or privileged interfaces must not be exposed merely because they are technically callable.

## 5. Guardian Intelligence

Guardian Intelligence is a policy and safety enforcement capability for evaluating operation eligibility, permission scope, and risk conditions. Its exact implementation and authority boundaries must be specified through contracts. It must not silently replace user consent or grant itself unrestricted access.

## 6. Feedback and diagnostics

Feedback pipelines should capture capability outcomes, errors, compatibility issues, and user-authorized diagnostics. Default feedback is local. Export or external submission requires explicit user action and data minimization.

## 7. Developer experience

Provide schema validation, contract tests, simulators for capability availability, local debugging, version migration guidance, and clear conformance requirements. Tooling must make it possible to test without cloud services.

## 8. Validation

Test API compatibility, Skill isolation, permission enforcement, schema evolution, disabled Generative state, and local-only development workflows.
