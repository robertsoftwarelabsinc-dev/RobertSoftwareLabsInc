# Domain 12 — Devices and Network

**Canonical identifier:** `v6.00.0.d.n`  
**Version:** 6.00.0  
**Status:** Proposed canonical baseline

## 1. Purpose

Defines the iRiel Devices family and the sovereign synchronization architecture connecting authorized devices without mandatory cloud infrastructure.

## 2. Device family

The product direction includes iRiel Phone, Tablet, Laptop, and Workstation classes. Each device exposes a declared hardware and capability profile. No particular model, storage capacity, or feature set is implied until separately specified and verified.

## 3. Smart Synchronization Technology

Smart Synchronization Technology is the user-controlled, device-to-device continuity system. It is designed to synchronize eligible data between enrolled devices over authenticated local or direct network paths without requiring a cloud storage account, cloud relay, or cloud orchestration service as a core dependency.

## 4. Enrollment and trust

Only explicitly enrolled and authenticated devices may participate. Each device has a distinct identity, scoped keys, revocation state, and supported capability profile. Pairing requires mutual authentication and secure key establishment.

## 5. Hub Intelligence and Security Server

Hub Intelligence coordinates eligible local device capabilities and synchronization tasks. Security Server responsibilities include peer authentication, policy enforcement, key lifecycle coordination, integrity checks, and revocation handling. These are logical responsibilities; deployment may be distributed or hosted by an authorized local device. Neither component may become a hidden cloud dependency or bypass user consent.

## 6. Synchronization behavior

Synchronization must be encrypted, resumable, integrity-checked, conflict-aware, and auditable. Users control participating devices and eligible data classes. Conflict handling preserves source provenance and avoids silent loss. Offline devices reconcile when trusted connectivity returns.

## 7. Network boundary

Internet access is not required for local synchronization. Any optional remote path must be separately specified, disclosed, authorized, and isolated from Zero-Cloud core guarantees.

## 8. Validation

Test device enrollment, peer revocation, local-only operation, network interruption, replay resistance, concurrent changes, key rotation, device loss, and recovery.
