---
title: Deterministic Behavior Over Probabilistic Execution
status: accepted
date: 2026-12-31
tags:
  - architecture
  - automation
  - ai
  - governance
---

# Deterministic Behavior Over Probabilistic Execution

## Context

Probabilistic systems, including AI agents, can interpret ambiguous inputs,
discover relevant information, and exercise judgment. They can also be used
to perform tasks whose behavior is already well defined.

Delegating well-defined behavior to probabilistic systems introduces
variability, execution costs, and failure modes that are not inherent to
the task itself. In particular, delegating enforcement to an agent makes
compliance dependent on the judgment of the actor being governed.

## Decision

**What can reasonably be implemented deterministically must be implemented
deterministically.**

Do not delegate well-defined behavior to probabilistic systems as a
substitute for deterministic engineering capabilities.

Use probabilistic systems where interpretation, judgment, discovery, or
creativity is required. Agents may select and compose deterministic
capabilities, but must not replace their execution with probabilistic
approximations.

Validation, authorization, workflow constraints, and policy enforcement
must be implemented independently of agent compliance wherever the rules
can be expressed deterministically.

## Rationale

Deterministic behavior is more readily tested, reproduced, and audited.
It avoids unnecessary model inference costs and latency and reduces
opportunities for unintended behavior.

Reusable deterministic capabilities also reduce the amount of behavior
agents must invent, consistent with
[EDR 0001](0001-favor-small-composable-components.md).

The objective is to maximize system capability, not AI utilization.

## Consequences

- Well-defined operations can be tested and enforced independently of AI.
- Agents can focus on tasks that require probabilistic reasoning.
- Engineering effort is required to implement and maintain deterministic
  capabilities rather than relying on prompts as substitutes.
- Boundaries between deterministic and probabilistic behavior must be
  identified as requirements become better understood.

## Alternatives considered

**Delegate behavior to agents by default:** This reduces initial
implementation effort but introduces avoidable variability, recurring
inference costs, and dependence on agent compliance.

**Prohibit probabilistic systems entirely:** This excludes useful
capabilities for tasks that require interpretation or judgment.

## Implementation guidance

Implement schema validation, permission checks, dependency enforcement,
and workflow transition rules as deterministic components. An agent may
propose a transition, but the workflow must independently enforce its
constraints.

Use agents to interpret ambiguous requirements or discover relevant
components. Execute the selected operations through their defined
interfaces and validate their results against deterministic constraints
where available.

Deterministic behavior does not require deterministic external inputs or
guaranteed success. Operations may fail or depend on changing state; their
defined rules and failure handling must not be replaced by agent judgment
when those rules can be implemented directly.
