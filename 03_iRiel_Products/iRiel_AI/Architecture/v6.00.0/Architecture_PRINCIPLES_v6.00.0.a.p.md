# Domain 00 — Architecture Principles

**Canonical identifier:** `v6.00.0.a.p`  
**Version:** 6.00.0  
**Status:** Proposed canonical baseline  
**Scope:** Constitutional principles for the iRiel architecture

## 1. Purpose

This document defines the principles that govern every iRiel domain, capability, device, integration, data flow, and human-facing surface. Domain specifications and implementations MUST remain consistent with these principles.

## 2. Constitutional principles

1. **Human First.** Human agency, dignity, comprehension, accessibility, and control take precedence over automation or technical convenience.
2. **Privacy by Default.** Personal information remains local by default. Collection, processing, disclosure, and synchronization require a defined purpose and enforceable authorization.
3. **Technology’s Adapter.** Technology adapts to people, contexts, languages, devices, and accessibility needs; people should not be forced to adapt to arbitrary system limitations.
4. **Zero-Cloud core.** Core Presence, personal context, memory, identity, and local intelligence MUST operate without a cloud service dependency.
5. **Generative independence.** Generative AI is optional. Disabling it MUST NOT disable Presence Mode or fundamental non-generative intelligence.
6. **Local-first execution.** Eligible processing SHOULD execute on the user's authorized devices, subject to capability, resource, and permission constraints.
7. **Sovereign continuity.** Synchronization MUST remain user-controlled, authenticated, encrypted, and independent of mandatory cloud storage.
8. **Accessible by architecture.** Accessibility and neuroinclusion MUST be addressed in contracts, interaction flows, data representation, and testing.

## 3. Mandatory design consequences

No capability may assume network availability, generative execution, a specific model vendor, or a single device. Degraded operation MUST be explicit and understandable. External integrations are adapters, not authorities over identity, policy, or user consent.

## 4. Conformance

A design conforms only when its dependencies, data flows, failure behavior, permissions, and user experience can be traced to these principles. Exceptions require a documented decision under Domain 16; they cannot silently override privacy, security, or user-control invariants.

## 5. Open validation

Platform-specific feasibility, cryptographic profiles, accessibility criteria, and device resource budgets are refined by their owning domains and validated before implementation claims are made.
