# Domain 16 — Governance and Evolution

**Canonical identifier:** `v6.00.0.g.e`  
**Version:** 6.00.0  
**Status:** Proposed canonical baseline

## 1. Purpose

Defines documentation authority, canonical versioning, architecture decision records (ADRs), review, and migration from v5 to v6.00.0.

## 2. Document authority

The 17-domain registry is the canonical public architecture structure for v6.00.0. Each document has one owning domain, stable identifier, version, status, scope, dependencies, and change history. Public documents must distinguish proposed, approved, specified, in-development, implemented, verified, and released states.

## 3. Versioning

The `v6.00.0` release identifies the architecture generation. The trailing identifier segments identify the document's domain/type classification and must remain stable unless a governed change approves a new identifier. File names and links must be updated together when a canonical identifier changes.

## 4. Architecture Decision Records

Material changes require an ADR recording context, problem, decision, alternatives, consequences, security/privacy impact, affected domains, migration plan, status, and approval. Decisions must not be inferred from implementation behavior or silently changed in documentation.

## 5. Change control

Changes to constitutional principles, authority boundaries, contract invariants, identity, data movement, Zero-Cloud commitments, Smart Synchronization, or Generative independence require cross-domain impact review. Security-sensitive details remain in private implementation documentation.

## 6. v5 to v6.00.0 migration

Migration must inventory existing v5 documents, map each to a v6 domain, preserve historical identifiers and lineage, identify conflicts and superseded rules, and record unresolved decisions. No v5 content is automatically authoritative in v6 without review.

## 7. Public documentation safety

This repository is public. Publish architecture intent and non-sensitive contracts only. Do not publish credentials, private user data, exploit details, secret key material, confidential implementation, or unverified security and performance claims.

## 8. Release gate

A domain is ready for approval only when its terminology, dependencies, contracts, invariants, security/privacy implications, validation plan, and cross-domain consistency have been reviewed.
