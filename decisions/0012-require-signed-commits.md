---
title: Require Signed Commits
status: accepted
date: 2026-12-19
tags:
  - version-control
  - security
  - automation
---

# Require Signed Commits

## Context

SEKTEK projects are increasingly developed with the assistance of automated
agents. Some changes may eventually reach production without direct human
review. Commit author and committer metadata alone do not establish the
identity of the actor responsible for a change.

We need to establish trust in source changes before accepting them into a
repository's integration and release workflows. Existing repositories contain
unsigned history, and developers use different development environments and
version control clients.

## Decision

**All newly introduced commits must be cryptographically signed by an
authorized identity.**

This requirement applies to human developers, automated agents, and services
that create commits, including intermediate development commits and commits
created by merging, squashing, or rewriting history.

Repositories must enforce signature verification before accepting changes
into protected branches. CI/CD must verify that commits introduced since
the trusted baseline (or all commits in a new repository) are signed by
identities authorized for the repository
and reject missing, invalid, or unauthorized signatures.

Human and automated actors must use distinct, revocable signing identities.
Agents must not use a human developer's signing identity. Private signing
keys must not be committed to source control, including dotfiles repositories,
or distributed to autonomous agent execution environments.

Trust policies and their enforcement must be controlled independently of the
actors whose commits they validate. Signing identities must be subject to
authorization, rotation, and revocation.

Existing unsigned history may be retained. New repositories must require
signing from their first commit. Each existing repository must
establish a trusted commit as its enforcement baseline. This decision does
not require rewriting or retroactively signing historical commits.

Individual repositories determine their signing mechanism, key management,
and enforcement implementation. Signing must not depend on a particular
version control client or host operating system.

## Rationale

Cryptographic signatures bind a signing identity to a specific commit and
allow changes to the signed commit to be detected. Separately managed trust
policies allow CI/CD to distinguish an authorized signing identity from a
key that merely produces a valid signature.

Distinct identities allow access to be revoked without invalidating the
credentials of unrelated actors. Keeping signing keys out of source control
and autonomous execution environments reduces the exposure of those keys.

Establishing this practice before introducing autonomous development avoids
making unsigned changes a normal part of the development workflow.

A signature establishes that an identity signed a commit; it does not
establish that the associated actor generated the code, that the code is
correct, or that it passed review. Commit signing complements rather than
replaces code review, testing, and artifact provenance.

## Consequences

- Human and automated changes can be attributed to authorized signing
  identities.
- Developers and automation must configure signing before contributing.
- Repositories must maintain trusted baselines and signer authorization
  policies.
- Integration workflows that create replacement commits must sign those
  commits and preserve verification of the incoming commits.
- Signing and verification infrastructure introduces availability and
  maintenance requirements, including handling key rotation and compromise.
- Existing repositories can adopt the requirement without rewriting history.

## Alternatives considered

**Trust repository authentication alone:** Repository access controls identify
who can push changes but do not independently authenticate individual commits.

**Require signing only for releases:** Release signatures do not establish
which identities signed the source changes included in the release.

**Retroactively sign all history:** Rewriting existing commits changes their
identifiers and cannot establish who originally produced them.

## Implementation guidance

Enable automatic commit signing in development environments. Prefer signing
mechanisms that support noninteractive workflows without placing long-lived
private keys or human credentials in autonomous agent environments.

For existing repositories, establish a trusted baseline by recording the
current accepted commit identifier in protected policy or a protected,
signed tag. Verify that the baseline is an ancestor of the commit being
evaluated and verify every commit introduced after that baseline. Do not use
commit timestamps as the enforcement cutoff.

Use repository protections, such as
[GitHub's required signed commits rule](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets#require-signed-commits),
alongside CI/CD checks against an independently managed trusted signer policy.
Validate incoming pull request commits before squashing or merging them; a
signed integration commit alone is not sufficient.

Define the scope of each automated signing identity and ensure that signing
requests can be associated with the responsible workload. Establish key
storage, provisioning, and revocation procedures separately.
