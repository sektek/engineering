---
title: Types and Interfaces
status: accepted
date: 2026-12-11
tags:
  - typescript
  - types
  - interfaces
---

# Types and Interfaces

## Context

TypeScript provides type aliases and interfaces with overlapping capabilities
for describing object contracts. Without a convention, their usage does not
consistently communicate design intent.

## Decision

Use `interface` for object contracts intentionally designed to be extended or
implemented by a class.
Use `type` for all other type definitions.

Base options contracts intended to be extended by specialized implementations
must use `interface`. Options contracts not intended for extension use `type`.

Always use `type` for function signatures. Functions are intended to be
implemented and used, not extended.

The possibility of future extension or class implementation alone does not
justify declaring a contract as an interface.

## Rationale

The choice of declaration communicates whether a contract is intended to
serve as an extension point or a contract for a class implementation.

This convention expresses design intent rather than a restriction imposed
by the TypeScript type system.

## Consequences

- Interfaces communicate intentional extensibility or class implementation.
- Type aliases are the default for data structures and function signatures.
- A type alias may be converted to an interface when intentional extension or class
  implementation becomes a requirement, where compatible with its existing contract.

## Alternatives considered

**Prefer interfaces for all object shapes:** Does not distinguish between
contracts intended for extension or class implementation and those intended
only for use.

**Use types and interfaces interchangeably:** Provides no consistent signal
of design intent.

## Implementation guidance

Use an interface for an extensible component contract or one implemented by
a class:

```typescript
interface Provider<T> {
  get(): Promise<T>;
}

class StaticProvider<T> implements Provider<T> {
  constructor(private readonly value: T) {}

  async get(): Promise<T> {
    return this.value;
  }
}
```

Use interfaces for base options and options that extend them:

```typescript
interface ProviderOptions {
  timeout: number;
}

interface HttpProviderOptions extends ProviderOptions {
  url: string;
}
```

Use a type alias for a concrete data structure or function signature:

```typescript
type Point = {
  x: number;
  y: number;
};

type Operation<T> = () => Promise<T>;
```
