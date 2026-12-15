# Domain 03 — Contract Invariants

**Canonical identifier:** `v6.00.0.c.i`  
**Version:** 6.00.0  
**Status:** Proposed canonical baseline

## 1. Purpose

Defines rules that every domain, API, Skill, capability, model adapter, integration, device, and user experience MUST preserve.

## 2. Global invariants

1. **User authority:** no component may infer consent from availability, prior use, or technical access.
2. **Least privilege:** each operation receives only the permissions and data required for its declared purpose.
3. **Fail-closed:** uncertainty about authorization, identity, integrity, or trust denies the protected operation.
4. **Generative independence:** disabling Generative Capabilities prevents generative execution and does not disable non-generative Presence or fundamental capabilities.
5. **No silent substitution:** a disabled or unavailable capability cannot be replaced by an unauthorized model, provider, cloud service, or execution path.
6. **Model abstraction:** callers depend on stable capability contracts, not model names, weights, vendors, or runtime internals.
7. **Local-first / Zero-Cloud core:** core personal intelligence and continuity do not require cloud availability.
8. **Provenance:** retrieved, inferred, transformed, and user-provided information must remain distinguishable where the distinction affects trust or decisions.
9. **Explicit degradation:** missing models, unsupported modalities, resource limits, and synchronization failures produce explicit capability states.
10. **No unauthorized data movement:** storage, export, synchronization, and integration flows enforce classification and authorization.
11. **Accessibility:** every core interaction exposes an accessible path and meaningful state.
12. **Versioned contracts:** incompatible contract changes require migration strategy and governance review.

## 3. Enforcement

Invariants MUST be enforced at the boundary where an operation is authorized or data is accessed. UI-only controls are insufficient. Each invariant should have a corresponding automated or auditable conformance test.

## 4. Failure semantics

Protected operations fail closed. Non-sensitive functions may degrade gracefully when a dependency is unavailable, provided the system does not misrepresent success or capability.

## 5. Change control

No implementation-specific optimization may weaken an invariant. Any proposed amendment requires an ADR, impact analysis across all dependent domains, and explicit approval under Domain 16.
