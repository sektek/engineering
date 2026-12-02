---
title: Favor a Concise Vocabulary of Component Interfaces
status: proposed
date: 2026-12-02
tags:
  - component-design
  - interfaces
  - composition
---

# Favor a Concise Vocabulary of Component Interfaces

## Context

Component interfaces establish a vocabulary through which developers and agents
describe responsibilities, communicate intent, and compose software.

As an ecosystem of reusable components grows, independently introducing
interfaces can result in multiple contracts representing the same conceptual
responsibility. Each additional contract increases the vocabulary that
developers and agents need to understand.

[EDR 0005: Favor Minimal, Responsibility-Focused Component Interfaces](./0005-favor-minimal-component-interfaces.md)
establishes principles for individual component contracts. This decision
addresses the collective vocabulary those contracts establish.

## Decision

**Favor a concise, consistent vocabulary of component interfaces across SEKTEK
projects.**

Prefer expressing component responsibilities and composition using established
interfaces rather than introducing new terminology and contracts.

When designing components, consider the existing vocabulary beyond the immediate
package or application.

Introduce new interfaces when existing contracts cannot adequately express a
distinct responsibility or role. Preserve meaningful semantic distinctions
rather than consolidating interfaces solely to reduce their number.

Use established terminology consistently in code, documentation, and technical
discussions.

## Rationale

A concise vocabulary allows developers to understand unfamiliar components
through contracts they already recognize.

Consistent component contracts also establish a shared language between
developers and agents. Developers can communicate design intent using
established concepts without repeatedly explaining their responsibilities and
relationships.

Reusing familiar contracts makes components easier to discover, understand, and
compose across projects.

The objective is not to minimize the number of interfaces at any cost, but to
maximize the usefulness and consistency of the vocabulary.

## Consequences

### Positive

- Reduced cognitive burden when learning unfamiliar components.
- More consistent terminology across projects.
- Improved communication of design intent between developers and agents.
- Greater opportunities for component interoperability and reuse.

### Negative

- Component design requires awareness of contracts beyond the immediate project.
- Introducing new concepts requires additional design consideration.
- Maintaining a consistent vocabulary requires ongoing coordination as the
  ecosystem evolves.

## Alternatives considered

### Establish independent vocabularies for individual packages

Allow each package to define its own component contracts and terminology.

**Not preferred:** Independently defined vocabularies can introduce redundant
concepts and increase the effort required to understand and compose components
across packages.

### Minimize the number of interfaces without regard to semantics

Consolidate interfaces wherever their structural definitions permit.

**Rejected:** A smaller vocabulary is not beneficial when it obscures meaningful
distinctions between component responsibilities. This also conflicts with
[EDR 0005](./0005-favor-minimal-component-interfaces.md).

## Implementation guidance

When designing or reviewing a component, identify its conceptual responsibility
and determine whether an established interface already expresses that
responsibility.

For example, a developer familiar with `Provider`, `Processor`, and `Channel`
can use those concepts to describe a flow without needing to establish new
terminology for every implementation.

A new implementation does not necessarily introduce a new concept into the
vocabulary.

When a genuinely distinct responsibility emerges, introduce a contract that
expresses that responsibility clearly and use its terminology consistently.

Evaluate the vocabulary based on its semantic clarity, consistency, and
usefulness rather than the number of interfaces it contains.
