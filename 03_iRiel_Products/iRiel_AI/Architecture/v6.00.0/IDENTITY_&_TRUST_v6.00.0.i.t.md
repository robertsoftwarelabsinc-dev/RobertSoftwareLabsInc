# Domain 09 — Identity and Trust

**Canonical identifier:** `v6.00.0.i.t`  
**Version:** 6.00.0  
**Status:** Proposed canonical baseline

## 1. Purpose

Defines sovereign user and device identity, authentication, trust relationships, and recovery requirements for the iRiel environment.

## 2. Identity namespace

The `@iriel` namespace is a product identity and continuity namespace; it must not be represented as an email address unless a separate email service explicitly provides one. User identity, device identity, account handle, and authentication credential are distinct concepts. User-visible renaming must not silently break continuity or rewrite historical provenance.

## 3. Authentication

FIDO2/WebAuthn passkeys are the preferred phishing-resistant authentication mechanism where supported. The v6 baseline records TOTP as a required additional authentication factor for protected account operations, subject to platform and recovery design review. Recovery codes must be high-entropy, single-use where feasible, stored and displayed securely, and invalidated after use or rotation.

## 4. Authorization separation

Authentication establishes who or what is presenting a credential. Authorization determines what that principal may do. Successful authentication does not grant access to all data, devices, or capabilities. Device trust is evaluated independently and can be revoked.

## 5. Device and peer trust

Each participating device requires a distinct cryptographic identity and explicit enrollment. Pairing must authenticate both sides, establish keys securely, communicate device identity, and allow revocation. Unrecognized peers cannot join Smart Synchronization.

## 6. Recovery and continuity

Recovery flows must balance account continuity with resistance to takeover. Recovery must not silently disable security requirements or expose private memory. Changes to identity credentials, trusted devices, or recovery methods must be auditable.

## 7. Validation

Review account lifecycle, passkey registration, TOTP enrollment, recovery-code lifecycle, device revocation, rename continuity, session expiry, and compromised-device scenarios before implementation is considered conformant.
