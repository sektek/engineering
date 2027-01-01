# Engineering

Cross-repository engineering documentation for SEKTEK projects. This repository
holds decisions and guidance that apply to more than one project, so each
project doesn't have to restate them.

Use it to find out why we build things the way we do, and to record a new
decision that affects several repositories.

## Scope and authority

The engineering decisions in this repository apply to SEKTEK projects. Where
applicable organizational, team, or project decisions differ from those
documented here, those decisions take precedence and are authoritative within
their respective scope.

A decision that takes precedence within a specific scope does not supersede
the EDR for other projects.

Language-specific decisions extend these general decisions and apply to projects
using the corresponding language. More specific organizational, team, or project
decisions retain precedence within their scope.

## Contents

- [`decisions/`](decisions/): language-independent engineering decision records (EDRs).
- [`typescript/`](typescript/README.md): TypeScript engineering decisions.

### Decisions

An engineering decision record (EDR) captures one engineering decision: the
context that led to it, what we decided, and the tradeoffs we accepted. Each
record is a single Markdown file in [`decisions/`](decisions/).

- [0001](decisions/0001-favor-small-composable-components.md): favor small, composable components with focused
  responsibilities.

- [0002](decisions/0002-require-end-to-end-integration-tests.md): require end-to-end
  integration tests for application flows.

- [0003](decisions/0003-limit-inline-functions.md): permit simple single-expression
  inline functions in application flow composition; extract nontrivial behavior.

- [0004](decisions/0004-favor-minimal-component-interfaces.md): favor minimal,
  responsibility-focused component interfaces.

- [0005](decisions/0005-use-conventional-commits.md): use Conventional Commits.

- [0006](decisions/0006-favor-small-focused-pull-requests.md): favor small, focused
  pull requests.

- [0007](decisions/0007-align-package-versioning-with-application-boundaries.md): align package
  versioning with application boundaries.

- [0008](decisions/0008-minimize-implementation-comments.md): minimize implementation comments.

- [0009](decisions/0009-independent-replaceability-of-behavior.md): require
  independent replaceability of behavior.

- [0010](decisions/0010-component-failure-propagation.md): require component
  failure propagation.

- [0011](decisions/0011-isolate-implementation-dependencies.md): isolate
  implementation dependencies.

- [0012](decisions/0012-require-signed-commits.md): require signed commits.

- [0013](decisions/0013-deterministic-behavior-over-probabilistic-execution.md):
  require deterministic behavior where it can reasonably be implemented.

## Read a decision

Each EDR starts with front matter that gives its `title`, `status`, `date`, and
`tags`. The body follows a fixed order:

1. **Context:** the problem and the forces behind it.
2. **Decision:** what we decided, with guidelines you can apply directly.
3. **Rationale:** why we chose it.
4. **Consequences:** the positive and negative results we accept.
5. **Alternatives considered:** the options we rejected and why.
6. **Implementation guidance:** examples of the decision applied.

If you only need to apply a decision, read its Decision section.

## Propose a decision

Record a decision when it affects more than one repository, or when someone
joining a project would otherwise have to ask why it works that way. Decisions
that affect a single repository belong in that repository's own documentation.

Choose the applicable scope first. Language-specific records use their own
numbering sequence and index.

1. Pick the next number. Find the highest-numbered file in
   [`decisions/`](decisions/) and add one.
2. Create `decisions/NNNN-short-description.md`. Use four digits for `NNNN`
   and lowercase words separated by hyphens for the description.
3. Add the front matter and the six sections described in
   [Read a decision](#read-a-decision). Copy the structure of an existing
   record, such as
   [0001](decisions/0001-favor-small-composable-components.md).
4. Add the record to the [Decisions](#decisions) list in this file.
5. Open a pull request. Merging the pull request accepts the decision.

Don't edit an accepted record to reverse it. Write a new record that
supersedes it, and say which record it replaces.

## Writing conventions

Follow the technical-writing skill for style and language. In addition:

- Wrap prose at 80 columns.
- Reference other EDRs using inline relative Markdown links.
- Use exact identifiers, flags, and package names from the source.
- Keep examples short and limited to the behavior the decision describes.
