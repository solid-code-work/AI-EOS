# ADR-0004: Designate the AI-EOS v1 trusted-instruction baseline

- **Status:** Approved / Designated.
- **Decision date:** 2026-12-19.
- **Approval authority:** Human Project Authority for AI-EOS.
- **Approval evidence:** The Human Project Authority explicitly approved
  designation of this exact candidate in the AI-EOS project conversation on
  2026-12-19. This decision record is the durable project reference to that
  approval; no separate signature or exported conversation record was
  provided.
- **Scope:** The 14 Markdown documents enumerated by the candidate manifest's
  `included_files` array. The manifest digest below fixes the exact file set,
  sizes, and content digests.

## Context

The AI-EOS governance lifecycle requires an authorized human to designate the
instruction baseline, its scope, protected source, and exact snapshot identity
before work relies on it as the trusted baseline. The candidate was prepared
and independently checked without designation or approval; its preparation
artifacts retain that historical status.

## Decision

The Human Project Authority designates the following exact source snapshot as
the **AI-EOS v1 trusted-instruction baseline**:

- **Source repository:** `solid-code-work/AI-EOS`
- **Source revision:** `f6e3f31815588d3a352a917f84c8c7a5684cf9a7`
- **Branch at designation:** `main`
- **Scope:** Exactly the 14 Markdown paths in the manifest's `included_files`
  array; no other files or later revisions are included.
- **Candidate manifest:** `candidate-manifest-20261219T110656Z.json`
- **Manifest SHA-256:** `c7697328aa1308fdaec15b3c907685429f0a65fdb67fe860ded6f5c251cfe28e`
- **Manifest location:** `/Users/Practice/AI-EOS-Controlled-Baselines/candidates/candidate-manifest-20261219T110656Z.json`
- **Verification report:** `/Users/Practice/AI-EOS-Controlled-Baselines/evidence/candidate-manifest-verification-20261219T110656Z.md`

The manifest records the candidate's original preparation status,
`candidate — not designated or approved`. That historical artifact and the
verification report are not altered or rewritten by this designation.

The designated baseline is immutable in identity. Any different source
revision, document set, or document content requires a new candidate and
explicit approval before it can be treated as a replacement baseline.

## Limitations and consequences

This designation identifies the baseline but does not establish that the
candidate has been uploaded to or protected by the private
controlled-baselines repository. Storage protection, access arrangements,
backup, and retention remain unverified.

This designation does not authorize a pilot, release, or Framework work. Any
future pilot remains subject to its applicable operational-readiness
prerequisites, including genuine independent review and any required security
approval. It does not assign reviewers or security approvers, claim that
review or acceptance has occurred, or waive any governance gate.

## Related decisions and evidence

- [ADR-0001](ADR-0001-architecture.md): initial AI-EOS architecture.
- [ADR-0002](ADR-0002-human-project-authority.md): AI-EOS Human Project
  Authority.
- [ADR-0003](ADR-0003-risk-model-approval.md): approved AI-EOS risk model.
