---
title: Use Typed Constructor Options
status: proposed
date: 2026-12-06
tags:
  - typescript
  - constructors
  - component-design
---

# Use Typed Constructor Options

## Context

Constructors may accept dependencies and configuration. Positional arguments
can obscure their meaning and make constructor contracts harder to evolve.

## Decision

Constructors accepting arguments must accept a single options object with
an explicitly defined type.

Use named properties to express required and optional dependencies and
configuration. Provide sensible defaults where appropriate.

Parameterless constructors do not require an options object.

## Rationale

Named options make construction intent explicit and allow optional
configuration to evolve without changing positional argument ordering.

An explicitly defined type communicates the constructor contract and
supports TypeScript's static checking.

## Consequences

- Constructor calls communicate the meaning of their arguments.
- Optional configuration can be introduced without changing argument order.
- Constructor contracts require a defined options type.
- Simple constructors may require additional syntax.

## Alternatives considered

Positional arguments are concise for small constructors but provide less
consistent call-site semantics as dependencies and configuration evolve.

## Implementation guidance

```typescript
interface RetryOptions {
  attempts: number;
  delay?: number;
}

class Retry {
  constructor(options: RetryOptions) {
    // Initialize from options.
  }
}

const retry = new Retry({ attempts: 3 });
```
