# AI-EOS

AI-EOS is a proposed provider-independent operating model for engineering with
AI coding agents. Its canonical engineering knowledge is separate from
provider-specific entry points.

## Start here

1. Read the [agent operating model](agents/operating-model.md).
2. Read the [engineering standards](standards/engineering.md) and
   [governance lifecycle](governance/lifecycle.md).
3. Load the relevant [AI-EOS project specification](project/specification.md)
   and task-specific context.
4. For applications integrating Framework packages, also consult the
   [consumer standards](framework-consumers/README.md).
5. To adopt AI-EOS in an existing or new project, follow the
   [adoption guide](adoption/README.md).

The [provider adapter strategy](adapters/README.md) describes how provider
entry points may be introduced and verified. The HPA-approved AI-EOS v1 scope
(2026-12-19) is a provider-independent documentation and governance baseline.
A working provider adapter, automation, CI gate, schema, Framework package,
or pilot is not required for v1. These items are deferred, not permanently
prohibited, and may be considered later when a concrete need justifies them.

The [architecture decision](project/decisions/ADR-0001-architecture.md)
records the approval that is known. The governance lifecycle describes
authority, risk, trusted-baseline bootstrap, and evidence; reusable
[task](governance/templates/engineering-task.md),
[review](governance/templates/independent-review.md),
[handoff](governance/templates/agent-handoff.md), and
[decision](governance/templates/decision-record.md) templates support its use.
The AI-EOS v1 trusted-instruction baseline designation is recorded in
[ADR-0004](project/decisions/ADR-0004-v1-trusted-instruction-baseline.md).
The approved evidence retention period is recorded in
[ADR-0005](project/decisions/ADR-0005-evidence-retention.md).
Approved operating modes and risk-proportionate assurance are recorded in
[ADR-0006](project/decisions/ADR-0006-universal-operating-modes-and-assurance.md).
ADR-0006 was approved on 2026-12-19; operational documentation is now aligned
with its operating modes and assurance decision. The scope approval does not
authorize a Framework pilot, preparation or promotion of an updated controlled
baseline, or a release. Each requires separate explicit HPA authorization.
Authority assignments and other open decisions are listed in the project
specification. Instructions reduce risk but cannot guarantee correct behavior.
If required context or authority is missing, stop and request human direction.

The operational model supports Individual, Collaborative, and Enterprise modes.
It requires evidence-based verification for every engineering task and applies
independent review when required by risk or applicable obligations. Other
specialist approvals remain dependent on applicable risk, external obligations,
and project requirements. Actual material security decisions require approval by
a human security specialist with demonstrable relevant competence and
authority, regardless of risk classification. Ordinary implementation that
follows already-approved security requirements does not automatically require
separate security approval. If required specialist approval is unavailable,
defer the affected decision and restrict or defer dependent work. HPA status
alone does not establish security-specialist competence or authority. Human
authority and acceptance remain required; AI analysis cannot claim
independence or substitute for required human or specialist approval.
