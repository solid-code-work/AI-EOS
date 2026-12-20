# Project checkpoint

## 2026-12-19 — AI-EOS Operational Assurance Documentation Alignment

- **Status:** Accepted by the Human Project Authority on 2026-12-19.
- **Accepted scope:**
  - `governance/lifecycle.md`
  - `standards/engineering.md`
  - `agents/operating-model.md`
  - `governance/templates/`
  - `project/specification.md`
  - `README.md`
- **Acceptance basis:** Revised Operational Assurance Policy Proposal;
  completed bounded documentation-alignment implementation; final correction
  increment; and validation reported as `git diff --check` passed, relevant
  relative Markdown links resolved, and ADR preservation and supersession
  boundaries checked.
- **Governance preserved:** ADR-0002 through ADR-0006 remain unchanged.
  ADR-0006's limited prospective supersession remains intact. Human authority,
  acceptance, and release authorization remain distinct. The previously
  designated trusted-instruction baseline candidate remains a historical
  candidate identity, not an updated operational baseline.
- **Explicit exclusions:** No pilot was authorized or started. No updated
  operational baseline was designated or approved. No new baseline candidate
  was created. No commit, push, merge, tag, or release was authorized or
  performed.
- **Next status:** Documentation alignment accepted. Any pilot, operational
  baseline migration or designation, or release requires separate explicit
  authorization.

## 2026-12-19 — Evidence Management Governance

- **Status:** The HPA approved the Evidence Management Governance Proposal on
  2026-12-19. The approved documentation changes were implemented and
  validated.
- **Approved scope:**
  - `governance/lifecycle.md`
  - `standards/engineering.md`
  - `governance/templates/engineering-task.md`
  - `governance/templates/independent-review.md`
  - `governance/templates/agent-handoff.md`
  - `governance/templates/decision-record.md`
  - `project/specification.md`
- **Validation evidence:** `git diff --check` passed; relative Markdown links
  and heading anchors in the seven policy documents resolved; terminology and
  consistency were reviewed across the policy and templates; ADR-0001 through
  ADR-0006 were unchanged; no files were staged.
- **Governance and exclusions:** ADR-0005's seven-year default retention after
  project closure and ADR-0006's approved assurance boundaries remain
  unchanged. At the time of this milestone, no storage provider or
  infrastructure had been selected or deployed. No access-control, backup,
  immutability, or recovery mechanism is claimed operational. No new schema,
  automation, or CI requirement was introduced.
  No baseline was designated or promoted, no Framework pilot was started, and
  no AI-EOS release was authorized or performed.
- **Next status:** Evidence-management governance is documented. Storage,
  access, backup/recovery, and disposition arrangements remain subject to the
  HPA decisions in the project specification and must be implemented and
  verified before being relied upon.

## 2026-12-19 — AI-EOS v1 Scope Approval

- **Status:** The Human Project Authority explicitly approved this scope on
  2026-12-19: AI-EOS v1 is a provider-independent documentation and governance
  baseline.
- **Scope exclusions and deferral:** A working provider adapter, automation,
  CI gate, schema, Framework package, and pilot are not required for v1. They
  are deferred, not permanently prohibited, and may be considered later when
  a concrete need justifies them.
- **Separate future decisions:** This scope approval does not update
  ADR-0004's designated snapshot or authorize preparation or promotion of an
  updated controlled baseline. Framework pilot readiness, updated
  controlled-baseline designation or promotion, and release each require
  separate explicit HPA authorization.

## 2026-12-19 — Operational Risk Classification Criteria

- **Status:** The Human Project Authority approved the following operational
  risk criteria on 2026-12-19, within the Low / Elevated / High model in
  ADR-0003 and subject to ADR-0006's limited supersession:
  - **Low:** Limited, reversible changes with contained impact and no material
    security, data-integrity, architectural, or operational consequences.
  - **Elevated:** Changes with meaningful user or operational impact,
    cross-component effects, significant interfaces, or moderately difficult
    recovery.
  - **High:** Changes with potentially severe or widespread consequences,
    difficult recovery, sensitive security implications, or substantial
    data-integrity or critical operational impact.
- **Reassessment:** Reassess when scope, affected components, data, interfaces,
  deployment context, dependencies, or expected impact materially changes.
  When classification is uncertain, use the higher plausible category until
  clarified.
- **Governance preserved:** These criteria introduce no numeric thresholds,
  automatic role assignments, or new mandatory approvals. Verification,
  independent review, specialist approval, human acceptance, and release
  authorization remain distinct.

## 2026-12-19 — Independent-Review Policy

- **Status:** The Human Project Authority approved this independent-review
  policy on 2026-12-19:
  - Review is required for High-risk work; material security or architectural
    decisions; work where undetected defects could have substantial
    consequences; and where external law, regulation, contract, or
    organizational policy requires it.
  - For Elevated-risk work, review is required when the specific impact,
    complexity, uncertainty, or irreversibility makes implementer verification
    insufficient. Low-risk work has no default review requirement; evidence-
    based verification remains mandatory.
  - Review must be human where an external obligation or specialist-approval
    requirement requires it, or where the decision requires human authority or
    judgment an AI agent cannot provide.
  - Reviewers must not have substantively contributed to the work. Different
    agents, models, sessions, or providers alone do not establish
    independence. AI review may supplement analysis but cannot replace
    required independent human review.
  - If required independent or human review is unavailable, restrict or defer
    the affected work; do not silently waive the requirement or report an
    unperformed review as passed.
- **Governance preserved:** This policy preserves ADR-0003 and ADR-0006's
  exact supersession boundaries. Risk classification, verification,
  independent review, specialist approval, human acceptance, baseline
  designation, and release authorization remain distinct. ADR-0006's
  criteria for when AI review may count as independent remain unresolved.

## 2026-12-19 — Security-Specialist Approval Policy

- **Status:** The Human Project Authority approved this policy on 2026-12-19:
  - Human security-specialist approval is required for actual material
    security decisions regardless of risk classification. Examples include
    security architecture; authentication and authorization design;
    cryptographic controls; secrets handling; trust boundaries; and material
    security exceptions. Ordinary implementation of already-approved security
    requirements does not automatically require separate approval.
  - The approver must be a human with demonstrable relevant competence and
    authority for the decision. HPA authority alone does not establish that
    competence or authority. AI review and HPA acceptance do not substitute
    for required security approval.
  - If a qualified approver is unavailable, defer the decision, restrict
    dependent work, and record the limitation and escalation path. Unavailable
    approval is not implicit approval and must not be silently waived.
  - Record the decision and scope; approver and competence/authority basis;
    evidence and artifacts reviewed; outcome and conditions; limitations,
    unresolved concerns, and follow-up.
- **Governance preserved:** No named approver is assigned. Security approval,
  independent review, verification, HPA acceptance, baseline designation,
  and release authorization remain distinct. ADR-0003 and ADR-0006 are
  unchanged.

## 2026-12-19 — External-Obligations Policy

- **Approval:** The Human Project Authority approved the following position
  on 2026-12-19: no applicable external legal, regulatory, contractual, or
  organizational obligations have yet been identified or assessed for the
  AI-EOS project. Applicability remains unknown; this is not a finding that
  no obligations exist.
- **Operational rule:** Applicability must be assessed in the context of each
  relevant project and deployment before work relying on that assessment
  proceeds. Applicable external requirements may impose stricter controls.
  If an applicable obligation remains unresolved and material to the work,
  restrict or defer the affected work and escalate.
- **Consumer responsibility:** AI-EOS cannot attest to the obligations of a
  consuming organization. Each future consuming organization remains
  responsible for identifying its own obligations.
- **Governance preserved:** No laws, regulations, contracts, or policies have
  been inferred or invented. ADR-0003 and ADR-0006 remain unchanged.

## 2026-12-19 — Evidence-Store Account-Control Confirmation

- **Subsequent location selection:** On 2026-12-19, the HPA selected the
  existing private GitHub repository
  [`solid-code-work/AI-EOS-Controlled-Baselines`](https://github.com/solid-code-work/AI-EOS-Controlled-Baselines)
  as the intended evidence-store location. This selection did not establish
  operational readiness or approve the repository for authoritative evidence
  use. It is separate from the AI-EOS source repository
  (`solid-code-work/AI-EOS`), which remains the source of AI-EOS documentation.
- **HPA-confirmed assertion:** The HPA confirmed personally controlling the
  GitHub owner account `solid-code-work` for
  [`solid-code-work/AI-EOS-Controlled-Baselines`](https://github.com/solid-code-work/AI-EOS-Controlled-Baselines),
  having administrative access, and expecting to maintain that access over
  time. This records the HPA's assertion; it is not an independently verified
  technical fact.
- **Limits:** Account control and expected access continuity do not establish
  organizational authority, collaborator or team permissions, account
  recovery arrangements, or operational readiness.
- **Readiness:** The current verdict remains **FAIL**. The repository is not
  approved for authoritative evidence use. Branch protection/rulesets,
  collaborator access, retention/disposition, backup/recovery, and
  integrity/approval mechanisms remain unverified. Access recovery and
  restricted-evidence arrangements also remain unverified.
- **Governance preserved:** This confirmation does not change ADR-0005's
  seven-year default retention decision, authorize evidence-store use, or
  designate or promote a baseline. No GitHub settings or repository contents
  were changed.
