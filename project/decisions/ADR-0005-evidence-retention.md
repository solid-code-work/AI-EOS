# ADR-0005: AI-EOS evidence retention

- **Decision ID, title, date, and scope:** ADR-0005, AI-EOS evidence
  retention, 2026-12-19; AI-EOS engineering and governance evidence.
- **Status:** Approved.
- **Decision owner:** Human Project Authority for AI-EOS.
- **Approval authority:** Human Project Authority for AI-EOS.
- **Approval identity, date, and durable evidence reference:** The Human
  Project Authority explicitly approved this decision in the AI-EOS project
  conversation on 2026-12-19. This ADR is the durable project reference; no
  separate signature or exported conversation record was provided.

## Context and problem

AI-EOS needs a consistent retention period for task and governance evidence
without overriding stricter applicable requirements or implying storage
controls that have not been established.

## Decision and affected requirements

Retain AI-EOS task records, approved requirements, implementation handoffs,
verification evidence, independent reviews, acceptance and release decisions,
and applicable exception or waiver records for **seven years after project
closure** by default. This period is subject to any stricter applicable legal,
regulatory, contractual, or organizational requirement.

Do not routinely delete these records while the project and related artifacts
remain active. Records must remain traceable, as applicable, to their task,
artifact or revision, author, reviewer, and approval decisions.

Do not place sensitive evidence in the ordinary private evidence repository
unless an appropriate restricted handling and access arrangement has been
approved.

This decision does not establish backup, immutable storage, access
permissions, or a deletion mechanism. Those arrangements require separate
verification and implementation. Changes to this retention policy require an
explicit governance decision.

## Alternatives and trade-offs

A single default period simplifies record handling, while the stricter-
requirement clause preserves applicable legal, contractual, and
organizational obligations. Storage protections and deletion processes remain
separate decisions and must not be inferred from this retention period.

## Consequences and follow-up

Retain superseded records as historical evidence rather than silently
replacing them. Verify storage, access, backup, and eventual deletion
arrangements separately before relying on them.

## Related or superseded decisions

- [ADR-0004](ADR-0004-v1-trusted-instruction-baseline.md): trusted baseline
  designation and outstanding storage limitations.
- [Governance lifecycle](../../governance/lifecycle.md): evidence and
  checkpoint requirements.
