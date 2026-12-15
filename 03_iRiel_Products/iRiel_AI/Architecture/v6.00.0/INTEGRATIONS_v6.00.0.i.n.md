# Domain 07 — Integrations

**Canonical identifier:** `v6.00.0.i.n`  
**Version:** 6.00.0  
**Status:** Proposed canonical baseline

## 1. Purpose

Defines the adapter boundary for local operating-system services, device protocols, and user-authorized integrations.

## 2. Integration classes

The architecture may expose local MCP-compatible services, Apple Shortcuts, Siri, App Intents, operating-system APIs, local network protocols, and other documented adapters where the platform supports them. These are integration options, not assumptions of universal availability.

## 3. Adapter contract

Every integration MUST declare its identity, purpose, supported operations, input/output schema, permission requirements, data access, side effects, execution location, failure semantics, and version. Integrations MUST use least privilege and expose user-understandable authorization.

## 4. Local-first behavior

Local integrations SHOULD execute on the device or authorized local network. A cloud-backed integration is not part of the Zero-Cloud core and MUST remain optional, isolated, explicitly disclosed, and disabled unless the user authorizes it. Core features cannot depend on such an integration.

## 5. Trust boundary

External or integrated content is untrusted input. It cannot modify system policy, grant permissions, redefine identity, or authorize another integration. Returned data must be validated against the declared schema and treated as data rather than executable instructions.

## 6. Lifecycle

Adapters require discovery, capability negotiation, authorization, execution, revocation, and removal flows. Revocation must prevent subsequent use and invalidate applicable credentials or sessions.

## 7. Platform compatibility

Each adapter must declare platform and OS version requirements. Unsupported APIs produce explicit availability states; the architecture must not claim Apple-platform support where the target OS does not provide the relevant interface.
