<p align="center">
  <img src="../assets/branding/prsl-ai-official-emblem.jpg" alt="Official PRSL-AI Ecosystem emblem: original metallic emerald monogram inside a circular shield" width="320" />
</p>

<p align="center">
  <img src="../assets/branding/prsl-ai-ecosystem-banner.svg" alt="PRSL-AI Ecosystem — Intelligence, Privacy, Accessibility" width="100%" />
</p>

<h1 align="center">PRSL-AI Ecosystem</h1>
<p align="center"><strong>Privacy by Default · On-Device First · Modular by Design</strong></p>

---

The **PRSL-AI Ecosystem** is the platform and architectural foundation for a connected family of intelligent services, applications, and experiences.

This section describes the ecosystem at a public, conceptual and architectural level. It is not a substitute for private implementation repositories or confidential technical specifications.

## Official brand emblem

The image above is the official PRSL-AI emblem supplied as the source artwork. Its monogram, shield geometry, metallic treatment, circular illumination, proportions, and lettering are part of the master identity.

**The emblem must be used as supplied.** Do not replace its central monogram with a generic letter, AI glyph, shield, or decorative geometric mark. Supporting banners and diagrams must remain visually subordinate to the official emblem.

## Identity and visual direction

PRSL-AI uses the institutional visual language of Robert Software Labs: **Obsidian black, forest green, emerald accents, and silver typography**. Its presentation is more expressive than the corporate identity while retaining the same visual foundations.

The visual system is intended to communicate intelligence, privacy, accessibility, modularity, and responsible innovation.

See the repository's [Brand Guidelines](../BRAND_GUIDELINES.md) for color tokens, typography, accessibility, and logo handling rules.

## Documentation

- [PRSL-AI Ecosystem Platform — foundational architecture](PRSL-AI_Ecosystem_Platform_Readme.md)
- [PRSL-AI Functional Domains — responsibilities and execution model](PRSL-AI_Domains_Architecture.md)
- [iRiel AI Organizational Intelligence and Ecosystem Relationship](IRIEL-ORGANIZATIONAL-INTELLIGENCE-RELATIONSHIP.md)

## Architectural direction

The ecosystem is intended to provide shared foundations for identity, intelligence, orchestration, continuity, and interactions across participating products and devices.

Its architecture is guided by:

- **Cohesion:** products participate in a coherent ecosystem while retaining clear responsibilities.
- **User agency:** users remain in control of their devices, data, and interactions.
- **Privacy-conscious operation:** local processing is preferred where appropriate and feasible.
- **Interoperability:** components communicate through explicit, documented boundaries.
- **Modularity:** capabilities can evolve without requiring every component to change together.
- **Responsible AI:** AI capabilities are designed with safety, transparency, and human oversight in mind.

## Functional domains

The PRSL-AI platform defines five cooperating functional domains:

| Domain | Public responsibility |
|---|---|
| **Identity** | Resolves the user, device, application, or service identity participating in a request. |
| **Security** | Enforces authentication, authorization, permissions, and trust boundaries. |
| **Context** | Assembles the relevant, time-bounded information for the current task. |
| **Memory** | Manages information intentionally retained and retrieved across interactions. |
| **Feedback** | Captures permitted feedback and supports governed evaluation and improvement. |

These are platform capabilities, not separate products or automatically separate repositories. They cooperate through explicit interfaces and remain subject to privacy, security, and user-control requirements.

See [PRSL-AI Functional Domains](PRSL-AI_Domains_Architecture.md) for the public execution lifecycle, domain responsibilities, boundaries, and relationship to iRiel AI.

## Relationship to Build Intelligence

**PRSL-AI Build Intelligence** is specified as an independent creative software engineering product and a shared capability provider for authorized ecosystem consumers, including `agent.prsl.ai` and `iriel.ai`. Consumers retain their own product identities, user experiences, orchestration responsibilities, and authorization boundaries; they access reusable engineering capabilities through explicit contracts rather than duplicating internal engines.

See the [PRSL-AI Build Intelligence Foundational Architecture & Technical Specification](../05_Technology_and_Innovation/PRSL-AI_Build_Intelligence_Foundational_Architecture_v0.1.0.md). This is a proposed architecture specification, not evidence that the product or integrations are already implemented.

## Relationship to iRiel

iRiel AI is the primary personal intelligence environment and acts as the ecosystem's Orchestrator. Maestro Resonance is a transversal Router concept within the PRSL-AI Ecosystem. These responsibilities are distinct: orchestration coordinates the experience and tasks, while routing directs requests or events to appropriate capabilities.

The canonical iRiel identifier `@iriel` represents its identity and continuity namespace. It is not an email address. The platform overview also preserves `iriel.ai.entity` as a distinct canonical entity identifier; the two identifiers must not be conflated.

## Status language

Documents distinguish between **established direction**, **proposed design**, **in development**, and **implemented and verified**. A diagram or architectural description is not proof of implementation.
