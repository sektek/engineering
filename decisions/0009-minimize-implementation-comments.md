---
title: Minimize Implementation Comments
status: accepted
date: 2026-12-01
tags:
  - code-readability
  - comments
  - documentation
---

# Minimize Implementation Comments

## Context

Implementation comments introduce an additional source of information that must
be maintained alongside the code. Unnecessary comments increase visual clutter,
duplicate information, and may become inaccurate as implementations evolve.

Code should communicate its intent through meaningful naming, structure, and
composition.

## Decision

**Avoid implementation comments unless the code would otherwise be very unclear
to the reader.**

- Attempt to improve code readability before introducing comments, except where
  the implementation is intentionally structured for performance purposes.
- Explain why an implementation exists in its particular form rather than
  describe what the implementation does.
- Do not include development history, ticket references, or context surrounding
  the development of the implementation in comments.
- Do not use TODO or FIXME comments. Track outstanding work in the issue
  tracking system.
- Do not use comments to delineate sections of code unless the length of the
  implementation is itself justified.
- Tooling directives expressed as comments are permitted and do not require
  accompanying explanations.

### API documentation

Do not use API documentation to circumvent restrictions on implementation
comments.

API documentation should describe the contract provided to consumers, including
relevant behavior, constraints, and guarantees. It should not contain
implementation rationale, development history, or unnecessary duplication of
information.

### Decision and development history

Capture development context and history in tickets and pull requests. Capture
significant architectural decisions and their rationale in architectural
decision records.

## Rationale

Prioritizing readable code over explanatory comments encourages meaningful
abstractions, clear naming, and focused implementations.

Separating implementation comments, API documentation, and development history
ensures that information is maintained in the appropriate location for its
intended audience.

## Consequences

### Positive

- Reduced visual clutter and duplication.
- API documentation remains focused on the needs of consumers.
- Comments remain available where implementation clarity cannot reasonably be
  achieved through code alone.

### Negative

- Additional effort may be required to improve code readability rather than
  explain an unclear implementation through comments.
- Development history and outstanding work must be maintained outside the
  implementation.

## Alternatives considered

### Prohibit implementation comments entirely

**Rejected:** Some implementation rationale cannot adequately be communicated
through code alone, particularly in performance-sensitive implementations.

### Allow comments wherever they improve readability

**Rejected:** This can encourage explaining unclear code rather than improving
the implementation itself.

## Implementation guidance

- Prefer meaningful names and focused components over comments that narrate
  implementation steps.
- When performance considerations require a less readable implementation,
  document the reason where necessary.
- Create a ticket for outstanding work instead of adding a TODO or FIXME.
- Apply the API documentation rules regardless of language or documentation
  mechanism, including JSDoc, Python docstrings, and Rust documentation
  comments.
- Use tooling directives as required without adding explanatory comments solely
  to justify the directive.
