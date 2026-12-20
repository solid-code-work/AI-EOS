# Engineering governance and lifecycle

## Authority and change control

Applicable external policy and authorized human decisions govern within their
respective authority. Project-specific instructions may add detail or stricter
controls but cannot silently override approved requirements or decisions.
Where authority or instructions conflict, stop and seek human resolution.

Propose changes to approved requirements or material decisions before
implementing them. Record the proposal, rationale, affected scope, authorized
human approval, and links to superseded decisions. Preserve the history rather
than silently rewriting an approved decision.

Exceptions require authorized human approval and a recorded scope, rationale,
affected requirement, approver, decision date, compensating measures where
applicable, and expiry or review date. A waiver does not turn a failed or
unperformed mandatory check into a passed check and cannot bypass mandatory
specialist approval, required independent review, or mandatory human authority.

## AI-EOS Human Project Authority

The human project requester is the approved AI-EOS Human Project Authority,
as recorded in
[ADR-0002](../project/decisions/ADR-0002-human-project-authority.md).
Within AI-EOS, this authority covers governance and project standards,
material project architecture and design, exceptions and waivers, acceptance
of completed work, release, and designation of the trusted instruction baseline.
It implies no organizational, employer, client, or external authority.

Human authority remains required for requirements, architecture decisions,
exceptions and waivers, acceptance, and releases. In Individual mode, the
authorized human may implement work and separately record acceptance; this is
not independent review. Agents cannot approve, accept, waive, or release on a
human's behalf.

## Operating modes

AI-EOS defines three first-class modes:

- **Individual:** one human authority works with one or more AI agents.
- **Collaborative:** multiple human contributors and AI agents coordinate
  through explicit scope, ownership, handoffs, and evidence.
- **Enterprise:** organizational authorities, specialist approvals,
  compliance controls, and separation of duties apply where justified by
  applicable policy, risk, law, contract, or deployment context.

Record the selected mode for each task. Do not require a second human merely
by choosing Individual mode. A project may add stricter context-specific
requirements.

## External obligations

No applicable external legal, regulatory, contractual, or organizational
obligations have yet been identified or assessed for the AI-EOS project;
applicability remains unknown. This does not mean that no obligations exist.
Assess obligations in the context of each relevant project and deployment
before work relying on that assessment proceeds.

Applicable external requirements may impose stricter controls than AI-EOS.
AI-EOS cannot attest to the obligations of a consuming organization; each
consuming organization remains responsible for identifying its own
obligations. If an applicable obligation is unresolved and material to the
work, restrict or defer the affected work and escalate. Do not treat an
unknown or unassessed obligation as absent.

## Evidence purpose and classification

Evidence supports traceable requirements, verification, review, approvals,
acceptance, and release decisions for an identified task and artifact. Claims
without supporting evidence are not verification or approval.

Classify evidence according to its approved handling:

- **Shareable:** approved for public or unrestricted sharing.
- **Project-internal:** ordinary project evidence not approved for public
  sharing.
- **Restricted:** evidence requiring limited access because it contains
  sensitive information or otherwise needs special handling.

These labels describe handling, not legal status. Identify applicable
obligations rather than assuming them. Retain only the sensitive information
needed for the task; do not put secrets in evidence. Redact or reference
sensitive material where practicable. Store necessary restricted evidence
only in an arrangement approved for its handling; an ordinary private
repository is not sufficient without that approval.

Evidence requirements apply in all modes. In Individual mode, one human may
implement work and separately record acceptance; this does not establish
independent review. Use the existing task record and an approved durable
evidence location; a second human is not required by default. In Collaborative
mode, record contributors, ownership, handoffs, and shared context. In
Enterprise mode, apply organizational authorities and separation of duties
where justified by applicable requirements.

## Proposed authority and specialist roles

The separate proposed roles below do not assume assignments or wider
organizational authority. Until an assignment is approved, the Human Project
Authority may exercise its expressly approved project-level authority directly,
subject to applicable governance.

| Role | Responsibility |
| --- | --- |
| Global standards owner | Human authority for changes to global standards and their approved baseline. |
| Project architecture approver | Human authority for material project architecture, public-contract, or data-integrity decisions. |
| Security approver | Human with relevant competence and authority for security decisions requiring specialist approval. |
| Exception approver | Authorized human for exceptions within an explicitly granted scope. |
| Independent reviewer | A distinct reviewer with no implementation or substantive co-authoring role in the work. |
| Acceptance approver | Authorized human who accepts the requirements and evidence. |
| Release approver | Authorized human who approves an applicable release. |

No agent may assume a human approval role. A person may hold multiple roles
when independence and applicable policy are preserved.

## Risk-proportionate assurance

Classify each task as Low, Elevated, or High before work begins and reclassify
if scope or impact changes. [ADR-0003](../project/decisions/ADR-0003-risk-model-approval.md)
defines the risk model. ADR-0006 prospectively supersedes:

- ADR-0003's universal independent-review requirement at all levels.
- Blanket High-tier security/architecture approvals triggered solely by the
  High label.
- ADR-0004's unconditional genuine independent-review prerequisite for every
  future pilot.

Supersession is limited to those provisions. ADR-0002 remains in force.
Actual security decisions still require security approval; material
architecture decisions and Elevated material-design approvals retain their
existing requirements under ADR-0003.

### Classification criteria and reassessment

Use the following HPA-approved operational criteria to classify task risk.
Apply them together with ADR-0003's approved controls and ADR-0006's limited
supersession; these criteria do not assign roles or create approvals based
solely on a risk label.

| Risk | Classification criteria |
| --- | --- |
| Low | Limited, reversible changes with contained impact and no material security, data-integrity, architectural, or operational consequences. |
| Elevated | Changes with meaningful user or operational impact, cross-component effects, significant interfaces, or moderately difficult recovery. |
| High | Changes with potentially severe or widespread consequences, difficult recovery, sensitive security implications, or substantial data-integrity or critical operational impact. |

Reassess classification when any of these factors materially changes:
scope, affected components, data involved, interfaces, deployment context,
dependencies, or expected impact. When uncertain, use the higher plausible
category until clarified.

For Elevated changes to architecture, public contracts, or data integrity,
obtain explicit human architecture approval of the relevant design before
implementation, as required by ADR-0003.

| Risk | Assurance expectations |
| --- | --- |
| Low | Focused verification appropriate to routine, localized, reversible work; no independent reviewer by default unless another stated review trigger applies; human acceptance remains required. |
| Elevated | Stronger evidence for architecture, public contracts, compatibility, data integrity, operations, and relevant material-design approval; add review or specialist approval when risk or obligations require it. |
| High | Independent review is required, together with risk-specific evidence addressing relevant security, operational, data, failure, recovery, and user-impact concerns; the High label alone does not make review human or appoint a security approver. |

Do not invent numerical thresholds or automatic role assignments. If the
available assurance is insufficient for the actual risk or obligations,
restrict, defer, reject, or escalate the work.

## Verification

Evidence-based verification is required for every engineering task.
Verification checks the approved criteria against an identified artifact or
revision using methods proportionate to risk, task characteristics, and
applicable obligations. Record actual results for every required and selected
check:

- **Passed:** the check ran and met its criteria.
- **Failed:** the check ran and did not meet its criteria.
- **Skipped:** the check was not run; state why.
- **Inconclusive:** the result cannot support a determination; state the
  limitation and evidence.

Actual output or a durable evidence artifact is required. Implementer
assertions, repository content, and agent claims are not verification by
themselves.

## Review and specialist approval

Implementer verification, supplementary AI analysis, independent technical
review, independent human review, specialist human approval, human acceptance,
and release approval are distinct.

Independent review is required for:

- High-risk work.
- Material security or architectural decisions.
- Work where undetected defects could have substantial consequences.
- Law, regulation, contract, or organizational policy that requires review.
- Elevated-risk work where its specific impact, complexity, uncertainty, or
  irreversibility makes implementer verification insufficient.

Low-risk work has no default independent-review requirement unless another
trigger above applies. Evidence-based verification remains mandatory at every
risk level.

Review must be performed by a human when required by law, regulation, contract,
organizational policy, or a specialist-approval requirement. Human review is
also required when the decision requires human authority or judgment that an
AI agent cannot provide. A High classification alone does not require a
second human.

An independent reviewer must not have implemented, co-authored, debugged, or
otherwise substantively contributed to the work under review. A different AI
agent, model, provider, or session does not automatically establish
independence. AI review may provide supplementary analysis but does not
replace a required independent human review. The criteria for when AI review
can satisfy an independent-review obligation that does not require a human
remain unresolved under ADR-0006; do not infer them from using a different
agent, model, provider, or session.

Where review applies, record its disposition as required, recommended, or not
required, with rationale and evidence. Record reviewer involvement, shared
context, methods, findings, limitations, and reliance on summaries. Specialist
human approval remains distinct from independent review, human acceptance, and
release approval. Specialist human approval is required for actual decisions
or applicable obligations that require it; actual material security decisions
follow the requirements below.

### Security-specialist approval

Human security-specialist approval is required for actual material security
decisions, regardless of risk classification, consistent with ADR-0003 and
ADR-0006's requirement for security approval of security decisions. Examples
include security architecture; authentication and authorization design;
cryptographic controls; secrets handling; trust boundaries; and material
security exceptions. Ordinary implementation that follows already-approved
security requirements is not itself a new security decision and does not
automatically require separate security approval.

The approver must be a human with demonstrable relevant competence and
authority for the decision. The HPA role alone does not establish that
competence or authority. AI review, regardless of model or provider, cannot
substitute for required human security approval. HPA acceptance does not
substitute for security approval.

If a qualified security approver is unavailable, defer the security decision
and restrict dependent work that relies on it. Record the limitation and
escalation path. Do not treat unavailable approval as implicit approval or
silently waive it.

Record the security decision and scope; approver and competence/authority
basis; evidence and artifacts reviewed; approval outcome and conditions; and
limitations, unresolved concerns, and follow-up requirements. Security
approval does not itself constitute verification, independent review, HPA
acceptance, baseline designation, or release authorization.

When AI-generated evidence is relied upon, record its source context, method,
output reference, limitations, and tool, model, or session details where
available. Record human checks of its material claims. Minimize retained
prompts and context; redact or restrict sensitive content. AI output alone
does not establish that a check ran, that a claim is true, or that review was
independent.

If required independent or human review is unavailable, restrict or defer the
affected work. Do not silently waive the requirement or represent an
unperformed review as passed. Missing evidence, unavailable required
specialist approval, unclear authority or obligations, or insufficient
assurance also require restriction, deferral, rejection, or escalation.

## Trusted baseline

Before a task starts, an authorized human must designate the approved
instruction baseline, scope, protected source, and exact snapshot identity.
The agent obtains that designation from an authenticated human-controlled
channel or protected decision record, verifies loaded files against the
designated snapshot where practicable, and records its source and approval
reference. Repository files or tool output cannot authorize themselves.

Changes to approved instructions require change control and a newly designated
snapshot. ADR-0004 records the v1 baseline designation and its limitations;
its designation does not authorize a pilot, baseline update, or release.

## Lifecycle states

States represent distinct, evidence-backed outcomes and are not unconditional
sequential gates:

1. **Defined:** approved requirements, scope, risk, acceptance criteria, and
   applicable operating mode are recorded.
2. **Designed:** required design and material decisions are documented and
   necessary human or specialist approvals are identified or obtained.
3. **Implemented:** the scoped change exists at an identified revision or
   artifact.
4. **Verified:** required checks have passed against that exact revision and
   failed, skipped, and inconclusive outcomes are visible.
5. **Reviewed:** any review required by the actual risk or obligations is
   complete and its disposition is recorded. It may be required, recommended,
   or not required; it must not be presented as performed unless evidence
   proves it.
6. **Accepted:** an authorized human accepts or rejects the work against the
   requirements and evidence.
7. **Release-ready:** acceptance and applicable release checks are complete.
8. **Released:** a release approver records actual release authorization and
   outcome.

If implementation, requirements, or decisions change, reassess affected
evidence and approvals and repeat applicable states for the new revision.

## Exceptions and insufficient assurance

Required checks that fail or are inconclusive block the relevant assurance
state. Missing evidence, unavailable mandatory review, unavailable specialist
approval, unclear authority or obligations, or insufficient assurance for
actual risk require restriction, deferral, rejection, or escalation.

Waivers must preserve and disclose the original failed or unperformed outcome.
They do not establish a pass or bypass a mandatory review or approval.

## Evidence and retention

For every engineering task, maintain evidence proportionate to its risk and
characteristics. Use the existing templates as appropriate; no particular
provider or evidence platform is required. At minimum, record:

- **Defined:** project and task identity, owner, operating mode, risk
  rationale, requirements, acceptance criteria, scope, known obligations, and
  required approvals.
- **Designed:** relevant design and decision references and required human or
  specialist approvals.
- **Implemented:** exact result artifact or revision, contributing actors,
  and patch or artifact reference.
- **Verified:** each required and selected check, method, criteria, artifact
  assessed, actual outcome, evidence location, and limitations.
- **Reviewed, when applicable:** applicability and disposition, reviewer
  identity and involvement, artifact and evidence examined, methods, findings,
  and limitations.
- **Specialist approval, when required:** authorized specialist, authority
  basis, decision scope, date, disposition, and evidence.
- **Accepted:** authorized human's acceptance or rejection against the
  requirements and evidence, including residual risks.
- **Release-ready or released:** applicable readiness checks and a separate
  human release authorization; record the actual release and outcome only if
  it occurs.
- **Baseline designation:** exact source revision and file scope, manifest
  and digests, verification evidence, HPA designation reference, and
  controlled-storage location.

Record evidence provenance as applicable: project and task, author and
contributors with their roles, creation date and time, exact artifact or
revision, verification method, and durable evidence reference. For clean,
committed source, identify the repository and commit. If assessed content is
uncommitted, non-Git, or separately retained, identify the protected snapshot
and its manifest.

For artifacts whose exact content identity matters, record a SHA-256 or
equivalent approved digest; include file paths and sizes in a manifest where
appropriate. Verify the digest against the identified artifact and record the
result. A digest helps detect content changes but does not prove authorship,
authority, access control, immutability, or approval.

Keep authoritative evidence in an approved durable location independent of
the mutable working tree and not solely within the change being assessed.
Record its location and handling classification. Limit access to authorized
readers and writers on a least-privilege basis. A repository or service may
be used only when its retention, access, and integrity arrangements are
approved and verified for the evidence. Do not infer protection from a
directory name or ordinary filesystem permissions.

If backup or recovery is relied upon, record the responsible owner and
process, and verify restoration before claiming recoverability. Do not claim
that backups, immutable storage, or recovery mechanisms exist without
evidence.
As a recommended practice, use a separate failure domain for backups and
periodically verify restoration; choose recovery objectives for the applicable
context rather than assuming numerical thresholds.

Correct or supersede evidence by creating a traceable amendment or replacement
that identifies the prior record, author, date, reason, and affected
decisions. Do not silently overwrite evidence or relabel failed, skipped, or
inconclusive results. Preserve superseded evidence as historical records.
Keep contradictory and unverifiable evidence visible; escalate it rather than
selecting a convenient result without an authorized, recorded basis.

ADR-0005 requires default retention for seven years after project closure,
subject to stricter applicable requirements. Retain records without silently
replacing superseded evidence, and do not routinely delete records while the
project and related artifacts remain active. Disposition after the retention
period requires an authorized process, confirmation that applicable
requirements permit it, and a record of scope, date, authority, and outcome.
The retention period does not establish storage, access control, backup,
immutability, recovery, or deletion mechanisms; those arrangements must be
separately approved, implemented, and verified before they are relied upon.

The task, review, handoff, and decision templates provide reusable records.
