---
title: Limit Inline Functions in Application Flow Composition
status: accepted
date: 2026-11-27
tags:
  - coding-standards
  - component-design
  - testing
---

# Limit Inline Functions in Application Flow Composition

## Context

Inline functions provide a convenient way to supply behavior without defining a
separate function or component. They are particularly useful when composing
components, writing tests, and prototyping.

However, inline functions supplied as behavior when composing application flows
can conceal responsibilities that would otherwise warrant independent components
and unit tests. This can undermine established principles for component design
and testing.

## Decision

**Simple, single-expression inline functions are permitted when supplying
component behavior during production application flow composition.** This is
permission to inline simple behavior, not a preference for inline functions
over named functions or components.

Application flow composition configures and connects components to fulfill an
application requirement. This includes supplying function-based components,
such as providers, predicates, processors, and handlers, to other components.
The rule applies to the responsibility of the code, not its location: a class
method that assembles an application flow is subject to the rule.

If an existing function or component already satisfies the required contract,
supply it directly. Do not wrap a compatible function or component in an
inline function solely to delegate to it. A simple inline function may adapt
behavior when the contracts differ, but must satisfy the same single-expression
constraint.

Do not extract a simple expression solely because it is inline. The
single-expression constraint applies to the implementation, not the number of
physical lines it occupies. A single expression does not automatically justify
inlining complex behavior. Extract multistatement callbacks, complex expressions,
or independently meaningful responsibilities into named functions or components
that can be unit tested independently of the flow. Unit test nontrivial
extracted behavior separately from the flow tests.

Callbacks used internally to implement a component's own responsibility are
outside the scope of this decision. Do not extract internal callbacks solely
to satisfy the single-expression constraint. Evaluate internal responsibility
boundaries under [EDR 0001](./0001-favor-small-composable-components.md) and
other applicable design decisions instead.

### Exceptions

- **Test code:** Inline functions may contain multiple statements, including
  when composing components within tests.
- **Prototyping:** Inline functions may contain multiple statements during
  exploratory development. Refactor them before incorporating the implementation
  into production application flow composition.

## Rationale

### Preserve responsibility boundaries

Inline functions can introduce additional responsibilities without making those
responsibilities apparent in the component structure.

Limiting inline implementations encourages developers to identify and extract
distinct responsibilities, reinforcing
[EDR 0001: Favor Small, Composable Components with Focused Responsibilities](./0001-favor-small-composable-components.md).

### Encourage independent testing

Embedding behavior within application flow composition can encourage reliance
on flow tests to verify behavior that should also be independently unit tested.

Extracting distinct responsibilities into independently testable components
reinforces the complementary roles of unit tests and flow tests established in
[EDR 0002: Require End-to-End Integration Tests for Application Flows](./0002-require-end-to-end-integration-tests.md).

### Preserve composition readability

Application flow composition should communicate how components interact.
Embedding implementation details within composition makes it more difficult to
distinguish component relationships from application behavior.

### Recognize the benefits of inlining

Simple inline expressions can improve flow readability by keeping trivial
behavior visible at the point of composition. Supplying compatible components
directly avoids unnecessary indirection and makes their relationships visible.

Inlining can improve test readability by keeping test-specific behavior close
to the setup and expectations that depend on it.

Inlining also reduces the effort required to explore an implementation during
prototyping. However, agent-assisted development reduces the cost of extracting
components and writing corresponding unit tests, diminishing this advantage.

## Consequences

### Positive

- More visible responsibility boundaries.
- Greater opportunities for independent unit testing.
- Improved readability of application flow composition.
- More consistent application of component design principles.

### Negative

- Additional named functions and components.
- Potentially greater navigation between composition and implementation.
- Additional abstraction for behavior that might otherwise be expressed
  concisely.

We accept these tradeoffs while preserving the benefits of inlining simple
behavior in application flows, tests, and prototypes.

## Alternatives considered

### Allow inline functions at developer discretion

Allow developers to determine when inline implementations in application flow
composition warrant extraction.

**Rejected:** This provides insufficient guidance and allows inline
implementations to undermine established component design and testing
principles.

### Prohibit inline functions in application flow composition

Require all functions supplied during application flow composition to be defined
independently before use.

**Rejected:** Simple inline expressions can communicate intent clearly without
introducing unnecessary indirection.

## Implementation guidance

### Supply compatible components directly

When `MyProcessor` already satisfies the processor contract, supply its instance
rather than wrapping its operation in an inline function. Avoid this unnecessary
forwarding callback:

```typescript
const myProcessor = new MyProcessor();

const myComponent = new MyComponent({
  processor: event => myProcessor.process(event),
});
```

Supply the component directly instead:

```typescript
const myProcessor = new MyProcessor();

const myComponent = new MyComponent({
  processor: myProcessor,
});
```

### Inline simple behavior when appropriate

Inline functions are permitted for simple expressions that do not warrant
independent components. For example, a provider that selects an optional event
identifier is acceptable when the component's contract permits that result:

```typescript
const component = new MyComponent({
  provider: event => event?.id,
});
```

A simple predicate is another example:

```typescript
const channel = new FilterChannel({
  predicate: event => event.type === 'order.created',
});
```

### Extract multistatement implementations

Avoid embedding multistatement implementations within application flow
composition, even when the composition occurs inside a class method.

```typescript
const channel = new FilterChannel({
  predicate: event => {
    const { order, customer } = event.payload;

    if (!customer.active || customer.suspended) {
      return false;
    }

    if (order.status !== 'pending') {
      return false;
    }

    return order.items.every(item => item.inStock);
  },
});
```

Extract the implementation into a named function or component.

```typescript
import { isOrderEligible } from './is-order-eligible';

const channel = new FilterChannel({
  predicate: isOrderEligible,
});
```

Implement and unit test `isOrderEligible` independently of the application flow.
Keep the flow tests focused on how the configured components interact.

Do not restructure multistatement implementations into complex single
expressions solely to satisfy this decision.

### Keep cohesive internal callbacks inline

The Promise executor and timer callback below implement timeout handling inside
`ProcessManager.#withTimeout`. They do not supply behavior to an application
flow.

```typescript
let handle: ReturnType<typeof setTimeout>;
const timeout = new Promise((_resolve, reject) => {
  handle = setTimeout(() => {
    const error = new Error(
      `ProcessManager '${this.name}': service '${serviceName}' - ${phase} timed out`,
    );
    reject(error);
  }, maxWaitMs);
});

try {
  await Promise.race([promise, timeout]);
} finally {
  clearTimeout(handle!);
}
```

Both callbacks are outside the scope of this decision. Extracting them into
local named functions would not create independently testable components or
improve application flow readability. Test timeout behavior through the
component's contract. Consider extracting internal behavior when justified by
other applicable design decisions.
