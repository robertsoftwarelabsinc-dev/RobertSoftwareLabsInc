# Domain 02 — Contract Relationship Map

**Canonical identifier:** `v6.00.0.r.m`  
**Version:** 6.00.0  
**Status:** Proposed canonical baseline

## 1. Purpose

Defines canonical dependencies, authority order, and coupling rules between iRiel domains and software contracts. This map is the reference for resolving architectural conflicts and preventing circular dependencies.

## 2. Authority order

1. Domain 00 constitutional principles.
2. Domain 03 contract invariants and applicable security/privacy policies.
3. Domain 09 identity and trust decisions for authenticated principals.
4. Domain 08 privacy, security, accessibility, and authorization enforcement.
5. Domain 14 Presence coordination and lifecycle.
6. Domain 05 routing and intelligence selection.
7. Domain 06 capability contracts and their implementations.
8. Domain-specific data, runtime, integration, device, and experience contracts.
9. Skills and user-facing workflows consuming the above contracts.

This is an authority hierarchy, not a runtime call sequence. A lower layer cannot override a higher-level constraint.

## 3. Dependency rules

- Skills depend on capability contracts, never directly on model identifiers.
- Capability implementations may depend on runtime abstractions and eligible i.F.M adapters.
- Presence coordinates capabilities but MUST NOT bypass authorization.
- Maestro Resonance routes requests and events; it MUST NOT create permissions or alter policy.
- Integrations are replaceable adapters and MUST NOT become sources of identity authority.
- Synchronization transports data only under explicit data-classification and trust rules.
- Human surfaces request operations through documented contracts; they do not access protected storage directly.

## 4. Coupling constraints

No circular dependency between Presence, routing, capabilities, memory, identity, or storage is permitted. Cross-domain communication MUST use versioned contracts with explicit ownership, error semantics, and authorization context.

## 5. Conflict resolution

When documents conflict, apply the authority order above, preserve the stricter privacy/security requirement, and open an ADR under Domain 16. Do not silently reconcile incompatible contracts in implementation.

## 6. Required follow-up

The next revision should add a machine-readable dependency graph and contract registry after owners, interfaces, and identifiers have been reviewed.
