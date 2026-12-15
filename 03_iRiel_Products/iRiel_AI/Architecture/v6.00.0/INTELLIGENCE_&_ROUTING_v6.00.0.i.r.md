# Domain 05 — Intelligence and Routing

**Canonical identifier:** `v6.00.0.i.r`  
**Version:** 6.00.0  
**Status:** Proposed canonical baseline

## 1. Purpose

Defines local intelligence selection, routing boundaries, iRiel Foundation Models (i.F.Ms) taxonomy governance, and isolation of optional Generative Capabilities.

## 2. Routing principles

Routing selects an eligible implementation for a capability request using capability support, device resources, user settings, permissions, data classification, and execution policy. Routing MUST NOT expand the requested permission or change the declared task. The default route is local when a suitable local implementation exists.

## 3. i.F.M abstraction

i.F.Ms are local model implementations that may support one or more software capabilities. The taxonomy classifies models by supported capability, modality, resource profile, lifecycle, and constraints—not by vendor branding. A model is not itself a permission, Skill, or user-facing feature. Skills call Software Intelligence contracts defined in Domain 06.

## 4. Generative isolation

Generative Capabilities form an optional execution domain. When the user disables Generative, the policy state MUST prevent invocation, loading for execution, fallback, delegation, and indirect activation of generative components. Presence, deterministic reasoning, retrieval, memory, perception, and other non-generative paths remain independently eligible where installed and authorized.

## 5. Non-generative execution

Valid execution paths include deterministic algorithms, rules, search and retrieval, structured extraction, specialist classifiers, calculators, templates, and bounded planners. These paths must not be described as unrestricted open-ended content generation.

## 6. Maestro Resonance

Maestro Resonance is the transversal routing mechanism. It dispatches only eligible requests and preserves capability identity, policy decisions, provenance, and error states. It is not an identity provider, consent authority, or substitute for capability contracts.

## 7. Observability and failure

Routing decisions should be locally auditable without exposing sensitive content. No eligible implementation yields an explicit unavailable or unsupported result; it must not silently route to cloud.

## 8. Follow-up

The detailed i.F.M taxonomy, capability-to-model mappings, resource profiles, and generative allow/deny matrix are separate specifications derived from this domain.
