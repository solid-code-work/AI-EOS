# ADR-0001: Provider-independent AI-EOS architecture

- **Status:** Project-level approval of the initial architecture proposal,
  within the scope below.
- **Date:** 2026-12-19.
- **Approval:** The human project requester approved the initial proposal at
  the project level; no name or formal organizational role was provided.
- **Approval evidence:** The requester replied "I approve" to the initial
  architecture proposal in that conversation on 2026-12-19. No separate
  signature or external approval reference was provided; independent
  verification depends on access to the original conversation.
- **Scope:** The initial AI-EOS architecture proposal and its phased approach;
  not subsequent governance decisions, role assignments, provider behavior,
  project-specific decisions, or changes introduced after that proposal.

## Context and problem

AI-EOS needs a reusable engineering operating model for different AI coding
agents without tying canonical engineering knowledge to a provider. The model
must support human authority, progressive context, collaboration, and
evidence-based governance across project types.

## Decision

Separate provider-independent global standards, the AI-EOS project
specification, future Framework consumer standards, the agent operating
layer, and governance. Use thin provider adapters rather than duplicate
canonical rules. Load context progressively and distinguish design,
implementation, verification, independent review, acceptance, and release
readiness. Require evidence and human authority for important decisions.
Adopt a phased implementation without assuming provider capabilities or
introducing unnecessary infrastructure.

## Alternatives and trade-offs

- Provider-specific instruction collections would be easy to start but risk
  divergent sources of truth.
- A single undifferentiated policy would simplify navigation but blur
  ownership and require agents to load irrelevant context.
- Up-front automation and infrastructure could enforce some controls but
  introduce complexity before the operating model has been piloted.

These trade-offs describe alternatives to the approved architecture; the
conversation did not record separate approvals of individual alternatives.

## Consequences

Canonical documents and adapters require clear ownership and versioning.
Instructions alone do not enforce compliance, and provider loading behavior
must be verified. This decision approved only the initial architecture
proposal within the scope stated above; it did not approve human role
assignments, evidence-storage arrangements, risk controls, or other project
decisions. ADR-0003 subsequently approved the AI-EOS Low / Elevated / High
risk model and its controls. Functional role assignments and evidence-storage
arrangements remain unresolved where applicable. This clarification does not
change ADR-0001's original approval scope or retrospectively expand its
authority.
