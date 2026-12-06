---
title: Use Typed Constructor Options
status: accepted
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
an explicitly defined type. Name the constructor parameter `opts`.

Use named properties to express required and optional dependencies and
configuration. Provide sensible defaults where appropriate.

Parameterless constructors do not require an options object.

### Exceptions

Value objects may accept one or two positional arguments when those arguments
represent the value itself rather than dependencies or configuration, and
have clear, intrinsic meaning within the abstraction. Constructors accepting
three or more arguments must use an options object unless an external contract
requires a different signature.

Constructors whose signatures are dictated by an external contract may follow
that contract, including custom error constructors where appropriate.

Components accepting dependencies or configuration must use typed options
objects even when accepting only one argument. Argument count alone does not
justify an exception.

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
- Value objects can retain concise construction where positional arguments
  express the value directly.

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
  constructor(opts: RetryOptions) {
    // Initialize from options.
  }
}

const retry = new Retry({ attempts: 3 });
```

A value object may use positional arguments when their meaning is intrinsic:

```typescript
class Duration {
  constructor(readonly milliseconds: number) {}
}

const duration = new Duration(500);
```
