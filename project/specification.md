# AI-EOS project engineering specification

## Purpose and boundaries

AI-EOS defines a reusable engineering operating model for AI coding agents.
Its canonical standards, operating model, and governance are
provider-independent. Provider entry points are adapters, not independent
policy sources. The system should work across languages, frameworks, and
project types.

The [Framework consumer standards](../framework-consumers/README.md) concern
future consuming applications. They are separate from this specification,
which governs the AI-EOS project itself.

## Current state and constraints

- The initial architecture has human approval. This documentation baseline
  records the intended operating model; it does not itself enforce the model.
  See [ADR-0001](decisions/ADR-0001-architecture.md) for the scope and
  evidence of that approval.
- The requester is the approved AI-EOS Human Project Authority within the
  scope recorded in
  [ADR-0002](decisions/ADR-0002-human-project-authority.md). Separate proposed
  roles remain unassigned.
- The Low / Elevated / High risk model is approved by
  [ADR-0003](decisions/ADR-0003-risk-model-approval.md). The security
  approver remains unassigned; work requiring security approval remains
  blocked until an authorized security approver is established.
- No programming language, runtime, package manager, Framework package,
  distribution mechanism, automated gate, or provider adapter is selected.
- No build or test command is currently specified. Documentation links and
  consistency should be checked when this baseline changes; any future
  implementation must document its actual build and verification requirements.
- Avoid introducing tools, dependencies, or infrastructure without a
  demonstrated need and appropriate approval.

## Decisions and requirements

Keep global knowledge in [standards](../standards/engineering.md), task
execution rules in the [agent operating model](../agents/operating-model.md),
and authority, risk, trusted-baseline, evidence, and lifecycle requirements in
[governance](../governance/lifecycle.md).
Approved requirements and material decisions may change only through the
documented change-control process. Future decision records should identify the
decision, rationale, approval, affected scope, and any superseded decision.

## Roadmap

1. Establish the documentation baseline and resolve the authority and
   governance decisions below.
2. Before starting a controlled pilot, obtain human designation and approval
   of the trusted instruction baseline and satisfy the other prerequisites
   below. Then pilot a bounded task using the operating and governance model.
3. Validate provider entry points on selected surfaces before adding adapters.
4. Add machine-readable configuration and validation only for a demonstrated
   need; define a versioned schema and explicit compatibility rules first.
5. Define Framework package boundaries and consumer guidance when packages
   exist; test reuse in another project and decide how to version distribution.

## Human decisions still required

- Determine whether and how to assign the separate proposed roles, including
  the global standards owner and security approver.
- Durable task-record and evidence locations, access controls, and retention.
- Designate and approve the exact trusted instruction baseline and its
  protected provenance and snapshot location.
- Initial provider products and surfaces, plus adapter validation criteria.
- Standards versioning and distribution for consuming projects.
- Framework package boundaries and expected consumers.
- Available repository protections and CI controls.
- How to obtain independent review when a separate reviewer is unavailable.

These unresolved decisions are not implicitly approved by approving the
architecture. Until an authorized human resolves a decision required for a
gate, that gate is blocked.
