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
  [ADR-0003](decisions/ADR-0003-risk-model-approval.md).
  [ADR-0006](decisions/ADR-0006-universal-operating-modes-and-assurance.md)
  prospectively supersedes the universal independent-review gate and blanket
  High-tier approvals triggered solely by the High label. Actual security
  decisions, material architecture decisions, and Elevated material-design
  approvals retain their existing requirements. The security approver remains
  unassigned; work requiring security approval remains blocked until an
  authorized security approver is established.
- Individual, Collaborative, and Enterprise are first-class operating modes.
  Verification is required for every engineering task and must record actual
  Passed, Failed, Skipped, or Inconclusive outcomes and evidence.
- **HPA-approved AI-EOS v1 scope (2026-12-19):** AI-EOS v1 is a
  provider-independent documentation and governance baseline. A working
  provider adapter, automation, CI gate, schema, Framework package, and pilot
  are not required for v1. These items are deferred, not permanently
  prohibited, and may be considered later when a concrete need justifies them.
  This scope approval does not update ADR-0004's designated snapshot or
  authorize preparation or promotion of an updated controlled baseline. A
  Framework pilot, updated controlled-baseline designation or promotion, and
  release remain separate future decisions requiring explicit HPA
  authorization.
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
2. A controlled pilot is not part of or required for AI-EOS v1. Before any
   separately authorized pilot, satisfy all applicable ADR-0004
   operational-readiness prerequisites. Under ADR-0006, pilot independent
   review is required only when risk or applicable obligations require it.
   All other applicable ADR-0004 prerequisites, including any required
   security approval, remain.
3. If a concrete need later justifies a provider adapter, select its product
   surface and version, then validate its entry points before adoption.
4. Consider machine-readable configuration, schemas, automation, CI gates,
   and validation only for a demonstrated need; define versioning and
   compatibility rules first. They are not v1 requirements.
5. Define Framework package boundaries and consumer guidance when a concrete
   need exists; test reuse in another project and decide how to version
   distribution. Framework packages and pilots are not v1 requirements.

## Human decisions still required

- Determine whether and how to assign the separate proposed roles, including
  the global standards owner and security approver.
- **Authoritative evidence-store status:** On 2026-12-19, the HPA selected the
  existing private GitHub repository
  [`solid-code-work/AI-EOS-Controlled-Baselines`](https://github.com/solid-code-work/AI-EOS-Controlled-Baselines)
  as the intended location and personally confirmed control of the GitHub
  owner account `solid-code-work`, administrative access, and an expectation
  to maintain that access.
  This is an HPA-confirmed assertion, not an independently verified technical
  fact. It does not establish organizational authority, collaborator or team
  permissions, account-recovery arrangements, or operational readiness. The
  current readiness verdict remains **FAIL**: the repository is not approved
  for authoritative evidence use. Branch protection and rulesets, collaborator
  access, retention and disposition, backup and recovery, and integrity and
  approval mechanisms remain unverified. Verify access and restricted-evidence
  handling, integrity controls, backup and recovery, and project-closure and
  disposition arrangements before relying on the repository. ADR-0005's
  seven-year default after project closure remains approved, subject to
  stricter applicable requirements; these implementation decisions do not
  change that period.
- Confirm protected provenance and snapshot arrangements for the exact v1
  trusted-instruction candidate designated in ADR-0004; its protection remains
  unverified. No updated operational baseline has been designated or approved
  by this documentation alignment.
- Provider products and surfaces, plus adapter validation criteria, if a
  concrete need justifies a working adapter; these are deferred, not v1
  requirements.
- Standards versioning and distribution for consuming projects.
- Framework package boundaries and expected consumers.
- Available repository protections for a future controlled-baseline process;
  CI gates are not required for v1.
- How to obtain independent review when it is required by risk or applicable
  obligations and a separate reviewer is unavailable.

These unresolved decisions are not implicitly approved by approving the
architecture. Until an authorized human resolves a decision required for a
gate, that gate is blocked.
