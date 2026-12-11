---
title: Prefer Types Unless Intentionally Extensible
status: accepted
date: 2026-12-11
tags:
  - typescript
  - types
  - interfaces
---

# Prefer Types Unless Intentionally Extensible

## Context

TypeScript provides type aliases and interfaces with overlapping capabilities
for describing object contracts. Without a convention, their usage does not
consistently communicate design intent.

## Decision

Use `interface` for object contracts intentionally designed to be extended.
Use `type` for all other type definitions.

Always use `type` for function signatures. Functions are intended to be
implemented and used, not extended.

The ability to implement a contract or the possibility of future extension
does not justify declaring it as an interface.

## Rationale

The choice of declaration communicates whether a contract is intended to
serve as an extension point. Implementation and extension are distinct
intentions.

This convention expresses design intent rather than a restriction imposed
by the TypeScript type system.

## Consequences

- Interfaces communicate intentional extensibility.
- Type aliases are the default for data structures and function signatures.
- A type alias may be converted to an interface when intentional extension
  becomes a requirement, where compatible with its existing contract.

## Alternatives considered

**Prefer interfaces for all object shapes:** Does not distinguish between
contracts intended for extension and those intended only for use or
implementation.

**Use types and interfaces interchangeably:** Provides no consistent signal
of design intent.

## Implementation guidance

Use an interface for an intentionally extensible component contract:

```typescript
interface Provider<T> {
  get(): Promise<T>;
}
```

Use a type alias for a concrete data structure or function signature:

```typescript
type ProviderOptions = {
  timeout: number;
};

type Operation<T> = () => Promise<T>;
```
