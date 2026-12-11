---
title: Isolate Implementation Dependencies
status: accepted
date: 2026-12-10
tags:
  - package-architecture
  - dependency-management
  - components
---

# Isolate Implementation Dependencies

## Context

Reusable components may have multiple implementations of the same behavioral
contract. Some implementations require external libraries or runtime-specific
capabilities that other implementations do not need.

Distributing all implementations together can impose unnecessary dependencies
and runtime constraints on consumers. Separating every implementation,
however, introduces package and release management overhead without
necessarily providing a corresponding benefit.

## Decision

Prefer colocating abstractions and implementations when their dependency and
runtime requirements are compatible.

Isolate implementations in separate packages when they introduce external
dependencies or runtime requirements that are not otherwise required by the
shared package.

The existence of multiple implementations does not, by itself, justify
separate packages. Shared dependencies that support the responsibilities of
the package are permitted.

Dependencies on implementation-specific packages must not be required to
consume the shared abstractions.

## Rationale

Dependency isolation allows consumers to select implementations without
inheriting dependencies for unrelated behavior. It also preserves the runtime
compatibility of shared components.

Colocating compatible implementations avoids unnecessary package boundaries
and the associated maintenance overhead.

This decision complements
[EDR 0007](0007-align-package-versioning-with-application-boundaries.md),
which addresses package versioning rather than dependency isolation.

## Consequences

- Consumers can adopt implementations without unrelated dependencies.
- Shared packages can include implementations that use capabilities available
  across their supported runtimes.
- Implementation-specific packages introduce additional release and
  compatibility management.
- Changes in dependency or runtime requirements may warrant extracting an
  existing implementation.

## Alternatives considered

**Separate every implementation:** Introduces package boundaries even when
implementations have compatible requirements.

**Distribute all implementations together:** Imposes implementation-specific
dependencies and runtime constraints on consumers that do not need them.

**Require dependency-free shared packages:** Prevents legitimate shared
dependencies that support the responsibilities of the package.

## Implementation guidance

Evaluate the dependencies and supported runtimes of an implementation before
choosing its package.

Synaptik's `HttpChannel` can reside in the shared package because `fetch`
is available in its supported runtimes. RabbitMQ and BullMQ implementations
reside in separate packages because they require transport-specific libraries.

A security implementation using native cryptographic capabilities may reside
alongside shared security contracts when those capabilities are available
across supported runtimes. An implementation requiring an additional JOSE
library should ordinarily reside in a separate package.

Do not introduce a shared abstraction or a separate package solely to
anticipate implementations that do not yet exist.
