# ADR-0003: Approve the AI-EOS risk model

- **Status:** Approved.
- **Date:** 2026-12-19.
- **Approval authority:** The human AI-EOS Project Authority.
- **Approval evidence:** The Project Authority explicitly approved adoption of
  the Low / Elevated / High model in the AI-EOS project conversation on
  2026-12-19. No separate signature or external approval reference was
  provided; verification depends on access to the original conversation.
- **Scope:** The AI-EOS project risk model and controls below; this decision
  implies no organizational, employer, client, or external authority.

## Context and decision

AI-EOS needs risk-based controls for engineering work. The Project Authority
approves the following model:

### Low risk

Routine, localized changes without public-contract, data-integrity, or
security impact require documented requirements, focused verification,
independent review, and human acceptance.

### Elevated risk

Changes to architecture, public contracts, or data integrity require all Low
controls, documented impact and verification, and explicit architecture
approval of the relevant design before implementation.

### High risk

Security-sensitive changes or changes with high operational, data, or user
impact require all Elevated controls, documented security and failure impacts,
risk-appropriate verification, recovery considerations, and explicit
architecture and security approval of the relevant design before
implementation.

### Universal requirements

- Independent review and human acceptance are mandatory at every risk level.
- Human release approval is mandatory for every release.
- Security decisions require security approval regardless of classification;
  material architecture decisions require architecture approval.
- When uncertain, use the higher applicable risk level and escalate.
- Applicable external policy and stricter project requirements remain
  controlling.

## Consequences and limitations

The AI-EOS Human Project Authority may exercise its expressly approved
project-level authority directly, subject to applicable governance
requirements. This decision does not assign functional roles. The security
approver remains unassigned; work requiring security approval remains blocked
until an authorized security approver is established. Other proposed
functional-role assignments remain pending.

Independent-review requirements remain unchanged; no self-review exception is
permitted. This decision does not designate a trusted instruction baseline,
accept work, approve a release, or authorize a pilot to start.

## Related decisions

- [ADR-0001](ADR-0001-architecture.md): initial AI-EOS architecture.
- [ADR-0002](ADR-0002-human-project-authority.md): AI-EOS Human Project
  Authority.
