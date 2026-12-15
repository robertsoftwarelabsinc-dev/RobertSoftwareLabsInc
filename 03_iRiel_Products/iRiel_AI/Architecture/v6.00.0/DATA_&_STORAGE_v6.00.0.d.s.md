# Domain 10 — Data and Storage

**Canonical identifier:** `v6.00.0.d.s`  
**Version:** 6.00.0  
**Status:** Proposed canonical baseline

## 1. Purpose

Defines local-first persistence, data classification, storage boundaries, commit behavior, and synchronization eligibility.

## 2. Storage zones

- **Internal Storage:** private application and system state, credentials, indexes, operational metadata, and protected memory. Access is mediated by explicit contracts.
- **Public Storage:** user-designated content intentionally exposed or shared through an authorized surface. “Public” describes the exposure policy, not an automatic network publication.

Data MUST have an owner, classification, schema version, retention rule, and access policy. Internal data must never become public merely because it is exported, synchronized, or copied.

## 3. Local-first persistence

Core data is persisted locally with encryption at rest and platform-appropriate key protection. The system must remain useful offline and must not require cloud storage for core personal records, memory, identity, or device continuity.

## 4. Commit protocol

A write follows a controlled protocol: validate schema and authorization; prepare a transaction; write atomically where supported; verify integrity; commit; then publish a success event. Failed or interrupted commits must leave a recoverable, unambiguous state. Consumers must not observe partially committed records as complete.

## 5. Synchronization

Only eligible, authorized data classes may enter Domain 12 synchronization. Conflict resolution must preserve provenance and avoid silent destructive overwrites. Deletion, revocation, and schema migration require explicit propagation semantics.

## 6. Data lifecycle

Retention, export, backup, migration, correction, and deletion must be defined per data class. Derived indexes and snapshots must be rebuildable or have documented recovery behavior.

## 7. Validation

Test offline writes, interrupted commits, corruption detection, key loss, migrations, concurrent edits, deletion propagation, and separation between Internal and Public Storage.
