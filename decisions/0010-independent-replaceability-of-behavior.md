---
title: Independent Replaceability of Behavior
status: proposed
date: 2026-12-06
tags:
  - component-design
  - composability
  - extensibility
---

# Independent Replaceability of Behavior

## Context

Components frequently encapsulate multiple responsibilities, some of which may
require customization by consumers.

When extension points encompass multiple independently variable behaviors,
consumers may be required to reimplement existing functionality to customize
only a portion of that behavior. This introduces unnecessary duplication,
increases maintenance costs, and reduces practical reusability.

## Decision

**Independently variable behaviors must be independently replaceable when there
is a demonstrated or reasonably anticipated need for customization.**

- Extension points must align with the responsibilities of the behavior being
  replaced.
- Replacing one behavior must not require reimplementing unrelated behavior.
- Consumers must be able to retain default implementations of behaviors they do
  not wish to customize.
- Default implementations must not prevent independent customization of their
  constituent behaviors where those behaviors warrant independent extension
  points.
- Independently replaceable behaviors must remain composable.

### Default behavior

- Sensible defaults must be provided wherever possible.
- Default behavior should reflect the most common expected usage of the
  component.
- Consumers must not be required to explicitly configure behavior for which a
  sensible default exists.
- When no sensible default exists, the consumer must explicitly provide the
  required behavior.
- Arbitrary defaults must not be introduced solely to make configuration
  optional.

### Constraints

This decision does not require every internal operation to be independently
replaceable.

Extension points must be justified by meaningful variation in behavior.
Speculative extensibility, unnecessary abstractions, and fragmentation of
cohesive responsibilities should be avoided.

This decision does not prescribe a specific mechanism for providing replaceable
behavior.

## Rationale

Providing extensibility alone is insufficient. The granularity at which behavior
can be replaced determines the effectiveness of that extensibility.

Independent customization complements
[small, composable components](0002-favor-small-composable-components.md) and
[minimal component interfaces](0005-favor-minimal-component-interfaces.md).
Sensible defaults preserve ease of use without sacrificing flexibility.

## Consequences

### Positive

- Consumers can customize behavior without duplicating existing functionality.
- Default implementations remain reusable across different use cases.
- Common use cases require minimal configuration.
- Components can accommodate new requirements through composition rather than
  replacement.

### Negative

- Component design requires deliberate consideration of the granularity of
  extension points and the suitability of default behaviors.
- Additional interfaces or configuration options may be necessary where
  independent customization is justified.

## Alternatives considered

No separate alternatives were evaluated. This record formalizes an engineering
principle.

## Implementation guidance

### Message deserialization and transformation

A component that deserializes an external message body and transforms the
resulting data into an application-specific representation performs two
independently variable behaviors.

A consumer wishing to support an alternative serialization format must be able
to replace the deserialization behavior without reimplementing the existing
transformation behavior.

Providing only an extension point for the complete deserialization and
transformation operation does not satisfy this requirement.

### Transport delivery

A transport component may default to JSON serialization and blocking delivery
when these represent its most common expected usage.

Consumers should be able to independently replace either behavior without
explicitly configuring the other.

### Predicate wrapper

A component that wraps a predicate to provide additional behavior cannot
reasonably determine the predicate to be wrapped.

The predicate must therefore be explicitly provided by the consumer. Introducing
an arbitrary default predicate would obscure a required configuration rather
than improve usability.
