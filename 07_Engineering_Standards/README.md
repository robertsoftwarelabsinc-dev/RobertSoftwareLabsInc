# 07 — Engineering Standards

This section establishes public engineering expectations for projects documented by Robert Software Labs, Inc. Detailed implementation rules may live in the relevant private repositories.

## Core standards

### Clarity and maintainability

Use clear naming, modular design, documented interfaces, and code that can be understood and maintained by others.

### Secure development

Apply secure defaults, least privilege, input validation, safe error handling, dependency review, secret management, and appropriate security testing.

### Quality assurance

Define acceptance criteria and test behavior at suitable levels. Changes should be reviewed and tested before release. Do not claim a feature is verified without recorded evidence.

### Documentation

Keep documentation aligned with the implementation. Identify assumptions, limitations, compatibility, configuration requirements, and breaking changes.

### Accessibility

Include accessibility requirements in design reviews, implementation, and quality assurance rather than treating them as a final-stage enhancement.

### Reliability and observability

Design for graceful failure, diagnosability, and recovery. Logging and telemetry must respect privacy and data-minimization requirements.

## Suggested development lifecycle

1. Define the user problem and intended outcome.
2. Record requirements, constraints, and risks.
3. Review architecture, privacy, security, and accessibility.
4. Implement in small, reviewable changes.
5. Test against explicit acceptance criteria.
6. Document limitations and operational requirements.
7. Release with an appropriate version and change record.
8. Monitor, maintain, and retire responsibly.

## Repository hygiene

- Never commit credentials, tokens, private keys, or personal data.
- Keep public documentation separate from confidential implementation material.
- Use meaningful commit messages and reviewable changes.
- Track dependencies and address known vulnerabilities.
- Preserve canonical identifiers and approved interface contracts.

## Standards status

This page expresses baseline expectations. A project may publish more specific standards when they are approved and applicable.
