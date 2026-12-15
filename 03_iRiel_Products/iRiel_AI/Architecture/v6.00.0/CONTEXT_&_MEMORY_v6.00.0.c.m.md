# Domain 04 — Context and Memory

**Canonical identifier:** `v6.00.0.c.m`  
**Version:** 6.00.0  
**Status:** Proposed canonical baseline

## 1. Purpose

Defines context and memory lifecycles, storage boundaries, retrieval expectations, and deterministic continuity behavior.

## 2. Context and memory classes

- **Session Context:** ephemeral state for the current interaction; expires according to session policy.
- **Working Context:** temporary information required to complete an active task.
- **Focus Context:** user-relevant, bounded context selected for the current activity or workspace.
- **Long-Term Memory:** persistent user-authorized information with provenance, lifecycle, and deletion semantics.

These classes are logical lifecycles and need not map one-to-one to physical databases.

## 3. Lifecycle requirements

Every memory item MUST have an origin, timestamp or lifecycle marker, data classification, purpose, retention rule, and authorization basis. Memory creation, update, retrieval, projection, synchronization, and deletion are separately governed operations. The system MUST distinguish user-provided facts from system-derived associations and uncertain inferences.

## 4. Deterministic snapshots and minimal projection

Snapshots MUST be reproducible from an explicitly identified source state and schema version. A context projection MUST include only the minimum information required for the declared task. Summaries or derived representations do not replace the underlying source record and must retain provenance.

## 5. Retrieval and association

Retrieval SHOULD support exact, semantic, temporal, and relationship-based queries through authorized local indexes. A relationship is not proof of causation. Confidence, ambiguity, and missing data must be represented rather than silently resolved.

## 6. User control and continuity

Users must be able to inspect, correct, export, retain, and delete eligible memory. Cross-device continuity uses Domain 12 synchronization rules and never implies permission to disclose data to an external service.

## 7. Validation

Tests must cover retention, deletion propagation, stale snapshots, conflicting edits, provenance, minimal projection, offline operation, and recovery after interruption.
