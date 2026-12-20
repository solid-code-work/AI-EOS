# ADR-0006: Universal operating modes and risk-proportionate assurance

- **Decision ID, title, date, and scope:** ADR-0006, Universal operating modes
  and risk-proportionate assurance, 2026-12-19; AI-EOS-wide operating
  model for individual, collaborative, and enterprise use.
- **Status:** Approved.
- **Decision owner:** Human Project Authority for AI-EOS.
- **Approval authority:** Human Project Authority for AI-EOS.
- **Approval date:** 2026-12-19.
- **Approval evidence:** The Human Project Authority explicitly approved the
  complete ADR in the AI-EOS project conversation on 2026-12-19. This
  conversation is the evidence source cited here. No approval ID, external
  archive, signature, or separate evidence artifact is cited.

## Context and problem

AI-EOS is intended to be a reusable operating model for individuals,
collaborative teams, and enterprises. Before this decision, ADR-0003 required
independent review at every risk level. That requirement could make routine
work depend on another reviewer even when one human authority is working with
AI agents.

The approved architectural principle is:

> AI-EOS must be usable by one human working with AI agents, without
> requiring another human by default. It must provide proportionate,
> evidence-based assurance, preserve human authority, and escalate when the
> available assurance is insufficient for the risk or applicable external
> obligations.

This decision applies the approved principle and amends existing decisions
only as specified below. The detailed thresholds and triggers listed under
Open decisions and follow-up remain unresolved.

## Decision

### First-class operating modes

AI-EOS supports the following modes without treating any as inherently
inferior:

- **Individual:** One human authority works with one or more AI agents. Routine
  work does not require another human by default.
- **Collaborative:** Multiple human contributors and AI agents coordinate
  through explicit task scope, ownership, handoffs, and evidence.
- **Enterprise:** Organizational authorities, specialist approvals,
  compliance controls, and separation of duties apply where the organization's
  policy, risk, law, contract, or deployment context requires them.

Projects may add stricter requirements appropriate to their context.

### Assurance principles

- **Evidence-based verification** checks approved criteria against an
  identified artifact or revision using proportionate, recorded methods.
  Verification is required for every engineering task. Record passed, failed,
  skipped, and inconclusive checks and their limitations; verification is not
  established by an agent's or implementer's assertion alone.
- **Independent technical review** is a distinct assessment of the actual
  change, requirements, and evidence by a reviewer who has not implemented,
  co-authored, debugged, or otherwise substantively contributed to the change
  under review. Whether a separate reviewer is required, and whether that
  reviewer must be human, depends on risk and applicable obligations.
  Independent human review is not a universal requirement.
- **Human authority and acceptance** remain with the Human Project Authority
  or another human explicitly authorized for the project. Agents may provide
  evidence and recommendations but cannot approve requirements, accept work,
  grant exceptions, or approve releases on a human's behalf.
- **Specialist human approval** is required where the actual risk, law,
  regulation, contract, applicable organizational policy, or deployment
  context requires it. It is not assumed to be a separate role for every
  project or task.

Actual security decisions remain subject to the existing requirement for
security approval regardless of risk classification, and to any stricter
applicable obligation. A High classification alone does not automatically
require a separate security approver. Where required specialist security
approval is unavailable or no authorized security approver has been
established, restrict or defer the affected work until that approval can be
obtained. The Human Project Authority's project authority does not
automatically establish security qualifications or specialist security
approval authority.

### Risk-proportionate assurance

- **Low:** Use focused verification appropriate to routine, localized, and
  reversible work. A separate technical reviewer is not required by default.
  The authorized human retains applicable acceptance authority.
- **Elevated:** Increase verification and review in proportion to effects on
  architecture, interfaces, data integrity, operations, and users. Obtain
  human approval for material decisions within the authority model. Require a
  separate reviewer or specialist only when justified by the actual risk or
  applicable obligations.
- **High:** Use stronger verification, failure and recovery analysis, and
  review suited to potential impact. A High classification alone does not
  automatically require a second human. Obtain human specialist approval when
  the work involves a decision or obligation that requires it.

These categories do not establish numerical thresholds or automatically
assign people to roles. If available assurance is insufficient for the risk,
restrict the scope, defer the work, or escalate to an authorized human. Do not
weaken controls or represent uncertainty as a pass.

### AI-agent verification and review boundaries

An agent cannot claim independent review of work in which it participated,
including if it implemented, co-authored, debugged, or otherwise
substantively contributed to the change under review. Its analysis may be
recorded as supplementary, but not as an independent review. Different
agents, models, sessions, or providers do not automatically establish
independence, and AI review cannot guarantee independence.

When AI-generated review contributes to an assurance decision, record the
reviewer's involvement and shared context, the actual artifact and evidence
examined, methods used, findings, limitations, and any reliance on implementer
summaries. Assess common assumptions and shared verification methods rather
than treating a second agent as proof of independence. AI review does not
replace human authority or any legally, contractually, organizationally, or
risk-required human specialist approval. If the available review is not
sufficient for the risk, escalate, restrict, or defer the work.

### Operational implementation dependency

Approval of this ADR does not itself update operational governance or make
the approved model operational. Before operational use, separately authorized
work must reconcile and update the affected lifecycle documentation,
engineering standards, agent operating model, and governance templates, with
their approvals and trusted-baseline consequences handled through the
applicable change-control process. Existing project approvals remain intact
unless their authorized human explicitly adopts the applicable migration.

### External obligations

Applicable law, regulation, contract, and organizational policy may impose
stricter requirements, including human review, specialist approval, or
separation of duties. Projects must identify and follow those obligations.
AI-EOS provides a framework for recording and satisfying them; it does not
make one organization's requirements universal for all users.

### Product and project readiness

**AI-EOS product readiness** concerns whether the operating model, standards,
templates, and applicable provider adapters coherently support the three
modes and the approved assurance rules. **Project assurance** is the evidence,
reviews, and approvals actually achieved for a particular project, task,
artifact, and deployment context. Product readiness does not prove project
assurance, and project assurance does not by itself establish that AI-EOS is
ready as a product.

## Historical compatibility and supersession

This approved ADR amends only these provisions:

- **ADR-0003:** Supersede the requirement for independent review in Low-risk
  minimum controls and its universal requirement for independent review at
  every risk level, including the review requirement inherited by Elevated
  and High work. Human acceptance at every risk level remains unchanged by
  this decision.
- **ADR-0003:** Supersede the blanket application of High-tier security and
  architecture approvals when they are triggered solely by the risk label,
  rather than by an actual security or material architecture decision or an
  applicable external obligation. Human approval for actual security and
  material architecture decisions remains required under the existing
  authority model unless separately amended. Actual security decisions
  continue to require security approval regardless of classification. This
  decision does not appoint an approver or confer specialist security
  qualifications on the Human Project Authority.
- **ADR-0004:** Supersede the unconditional requirement for “genuine
  independent review” as a prerequisite for every future pilot. A pilot
  instead requires review proportionate to its risk and applicable
  obligations; all other applicable readiness prerequisites remain.

ADR-0002 and its Human Project Authority decision are preserved and unchanged.
ADR-0001, ADR-0003, ADR-0004, and other historical records must not be silently
rewritten. This ADR records the prospective amendment and its
scope. Existing projects retain their previously approved governance until
their authorized human explicitly adopts an applicable migration; this
decision does not retroactively change their approvals.

## Alternatives and trade-offs

Requiring a separate reviewer for every task can add assurance but makes
routine Individual Mode work depend on a second participant. Making review
risk-dependent preserves higher assurance where warranted while requiring
clear risk criteria, honest evidence, and escalation when assurance is
insufficient. AI review can add analysis but cannot guarantee independence or
replace required human authority.

## Open decisions and follow-up

The following details remain open and are not approved by this decision:

- Risk-classification criteria, thresholds, and reassessment triggers.
- Conditions that require independent technical review and when that review
  must be performed by a human.
- Minimum verification evidence by risk and how independence of evidence is
  assessed.
- Criteria for when an AI agent's review is sufficiently independent to
  contribute to a particular assurance level.
- How projects identify external obligations and record required specialist
  approvals.
- Migration and trusted-baseline update requirements after approval.

## Related or superseded decisions

- [ADR-0001](ADR-0001-architecture.md): initial provider-independent
  architecture.
- [ADR-0002](ADR-0002-human-project-authority.md): Human Project Authority,
  preserved by this decision.
- [ADR-0003](ADR-0003-risk-model-approval.md): amendments are limited to the
  provisions identified above.
- [ADR-0004](ADR-0004-v1-trusted-instruction-baseline.md): amendment
  is limited to the pilot review prerequisite identified above.
- [ADR-0005](ADR-0005-evidence-retention.md): evidence retention.
