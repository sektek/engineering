---
title: Component Event Emission
status: accepted
date: 2026-12-06
tags:
  - components
  - event-emission
---

# Component Event Emission

## Context

Components may need to communicate operational outcomes, state changes, and
failures independently of their return values.

Using inconsistent notification mechanisms makes observing and composing
components unnecessarily difficult.

## Decision

Components that expose event-based notifications must use a Node.js-compatible
event emitter contract.

Components must:

- Define strongly typed event names and listener arguments.
- Document the conditions under which each event is emitted.
- Emit events that accurately represent the associated operation or state change.
- Preserve the [failure propagation requirements](../../decisions/0010-component-failure-propagation.md).

Emitting a failure event does not constitute handling the failure. The presence
of an event listener must not implicitly suppress failure propagation.

Components should expose event emission capabilities when they perform
operationally significant actions, undergo lifecycle transitions, or produce
outcomes that consumers may need to observe independently of an operation's
return value or failure.

Components whose behavior is sufficiently communicated through their invocation
contracts should not introduce event emission capabilities without an identified
need.

## Rationale

A consistent event emission contract allows consumers to observe components
without coupling themselves to implementation-specific notification mechanisms.

Strongly typed event contracts make notifications discoverable and reduce
integration errors.

## Consequences

- Consumers can use a consistent mechanism for subscribing to component events.
- Event contracts form part of a component's public API.
- Components must maintain consistency between emitted events and operation
  outcomes.
- Components that do not require event emission remain unaffected.

## Alternatives considered

**Component-specific notification mechanisms:** Introduces inconsistent
subscription contracts and unnecessary integration complexity.

**Require all components to support event emission:** Introduces unnecessary
capabilities into otherwise minimal behavioral contracts.

## Implementation guidance

A component may emit an event indicating successful completion or failure of an
operation. When the operation fails, emitting the failure event does not replace
rejecting the operation's promise or throwing an exception.

A Provider ordinarily communicates its outcome through its return value or
failure. A caching Provider, however, may emit cache hit and cache miss events
so consumers can observe cache behavior independently of the returned value.
Event emission may be a requirement of the specialized component without
becoming a requirement of the underlying Provider abstraction.
