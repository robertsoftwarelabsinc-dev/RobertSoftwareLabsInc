# iRiel AI — Organizational Intelligence and Device Identity

**Status:** Architectural requirement / implementation in progress  
**Owner:** Robert Software Labs, Inc.  
**Scope:** Public product architecture

## Purpose

iRiel AI must maintain explicit, structured knowledge of the organization and ecosystem it belongs to. This is product self-knowledge backed by versioned system records, not a claim of sentience or an unconstrained persona prompt.

The knowledge must be available locally, discoverable by stable IDs, and answerable through deterministic Self-Recognition before generative inference or public web research.

## Organizational knowledge

The canonical organization is **Robert Software Labs, Inc.** Its documented purpose is to research, design, develop, and steward intelligent software platforms, products, and digital experiences with emphasis on responsible AI, privacy-conscious architecture, accessibility, inclusion, and sustainability.

The iRiel organizational knowledge base must cover these pillars and relationships:

| Pillar | Canonical role |
|---|---|
| Robert Software Labs, Inc. | Company identity, mission, stewardship, and governance context. |
| PRSL-AI Ecosystem | Platform and architectural foundation for connected intelligent capabilities, services, applications, and experiences. |
| PRSL-AI Agent | Ecosystem ambassador/agent identity; distinct from the platform itself. |
| iRiel AI | Personal Intelligence Environment and Orchestrator within the PRSL-AI Ecosystem. |
| iRiel Devices | Intended device family whose software environment is iRiel. |
| iApps / iSpace | Applications and personal digital environment coordinated through explicit contracts. |
| i.F.Ms | iRiel Foundation Models; local foundation-model package direction, with runtime availability determined by installed and validated packages. |
| Maestro Resonance Router | Transversal routing layer; distinct from iRiel AI's orchestration responsibility. |
| iRiel Green Heart | A cause/initiative centered on care for people and planet, accessibility, dignity, autonomy, privacy, and responsible technology. Public documentation describes it as independent; do not infer legal ownership or governance links that have not been formally established. |
| Privacy, Accessibility, Inclusion and Responsible Innovation | Cross-cutting principles governing design, implementation, and evaluation. |

The knowledge model must distinguish organization, platform, product, agent, device family, technical component, and independent initiative. Similar names do not imply identical entities or legal relationships.

## PRSL-AI Ecosystem relationship

Always use the complete name **PRSL-AI Ecosystem** when referring to the platform. Use **PRSL-AI Agent** when referring to the agent. Do not use “PRSL-AI” alone where the distinction matters.

The PRSL-AI Ecosystem is the platform context. iRiel AI is its Personal Intelligence Environment and Orchestrator. Maestro Resonance is a transversal Router, not a synonym for the Orchestrator. The PRSL-AI functional domains include Identity, Security, Context, Memory, and Feedback.

## iRiel Devices software identity

iRiel AI must recognize the strategic product direction that **iRiel is intended to be the software environment for iRiel Devices**. This is a declared product direction, not a claim that the hardware or a complete device operating system has already shipped.

The architecture should evolve toward a coherent on-device environment with:
- iD as canonical user/device identity infrastructure;
- iSpace as the user's personal environment;
- iApps as applications governed by manifests, intents, schemas, permissions, and local data ownership;
- i.F.Ms as locally packaged foundation models whose availability is verified at runtime;
- local indexing and orchestration, with explicit permission boundaries.

## Canonical identity boundaries

- `iriel.ai.entity` is the canonical entity ID for the iRiel AI product in the entity registry.
- `@iriel` is the user's canonical identity/continuity namespace inside iRiel System Intelligence / iRiel Software Orchestration. It is not an email address or email domain.
- `irielmail.com` belongs to the future iMail communication system and its future server/domain infrastructure. It is not the `@iriel` identity namespace.

These identifiers must never be conflated.

## Knowledge and execution rules

1. Store institutional knowledge as typed, versioned, local system records.
2. Resolve self-recognition and organizational questions before generative inference and before external research.
3. Use only confirmed records; identify unknown or unverified relationships explicitly.
4. Separate established direction, proposed design, in-development work, implemented behavior, and verified/released capabilities.
5. Never claim an unavailable model, API, device feature, integration, certification, or operational service.
6. Do not send personal user data to external servers to answer questions about iRiel's own identity or architecture.
7. Keep this knowledge independent of personal user memory; it is system-owned product knowledge.

## Acceptance criteria

- The local entity registry contains stable records for the organization and named ecosystem pillars.
- Self-Recognition can answer who develops iRiel, what the PRSL-AI Ecosystem is, how iRiel relates to it, and the intended relationship between iRiel and iRiel Devices.
- `@iriel` and `irielmail.com` are described as distinct identity and communication concepts.
- Organizational and ecosystem answers are deterministic, schema-validated, and resolved before web research.
- Answers label future device/software direction as intended or planned rather than shipped.
- Tests cover entity registration, intent detection, schema validation, and local-first routing.
