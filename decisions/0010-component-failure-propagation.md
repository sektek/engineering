---
title: Component Failure Propagation
status: accepted
date: 2026-12-06
tags:
  - components
  - failure-handling
---

# Component Failure Propagation

## Context

Composable components rely on well-defined behavioral contracts. Suppressing
failures within a component can prevent callers from determining whether an
operation completed successfully and responding appropriately.

Some components, however, intentionally provide failure handling as part of
their responsibilities.

## Decision

Failures must propagate to the caller unless their suppression or handling is
part of the component's defined behavior.

Components must:

- Communicate failures using the established failure-handling conventions of
  the implementation language and the component's behavioral contract.
- Preserve relevant failure information when translating failures between
  contracts.
- Not report successful completion when an operation has failed, unless
  handling that failure is part of their defined behavior.

Observing or reporting a failure does not constitute handling it. Logging,
instrumentation, and notification of a failure do not remove the requirement
to propagate it.

When failures cannot propagate directly to a caller, such as failures
occurring during background operations, the component must define how those
failures are communicated.

## Rationale

Failure propagation allows callers to determine how failures should be handled
without requiring individual components to anticipate their callers'
requirements.

Explicit failure-handling responsibilities preserve composability while
allowing recovery, fallback, retry, and intentional suppression.

## Consequences

- Callers can rely on the failure semantics of component contracts.
- Failure-handling behavior can be composed independently.
- Components must distinguish between observing and handling failures.
- Components whose failures cannot propagate directly to a caller must define
  how those failures are communicated.

## Alternatives considered

**Handle failures within every component:** Couples components to
failure-handling policies that may not be appropriate for their consumers.

**Prohibit failure suppression:** Prevents legitimate failure-handling
behaviors, including fallback and recovery.

## Implementation guidance

A component that invokes another component should ordinarily allow its
failures to propagate.

A component whose defined responsibility is to provide fallback behavior may
handle a failure and return an alternative result.

A component that records a failure for observability purposes must still
propagate that failure unless handling it is part of its defined behavior.
