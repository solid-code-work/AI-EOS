# Independent review

- **Task ID and requirements:**
- **Project/repository identity and review-record date/time:**
- **Review applicability and disposition:** required / recommended / not
  required; trigger and rationale; whether human review is required and basis
- **Operating mode; current risk level, rationale, and material reassessments
  (see [lifecycle criteria](../lifecycle.md#risk-proportionate-assurance)):**
- **Evidence classification and durable evidence reference:**
- **Reviewer identity, distinct from implementer, and confirmation of no
  implementation, co-authoring, debugging, or other substantive contribution
  to the changes under review:**
- **Prior participation, collaboration, conflicts, and other relevant
  involvement:** disclose or state none
- **Starting baseline and exact result revision or protected snapshot:**
- **Direct examination of actual resulting artifact or identified protected
  copy: artifact identity, location, method, and evidence:**
- **Relevant requirements, changes, standards, and verification evidence
  examined:**
- **Artifact/revision identity and integrity check, where applicable:**
- **Reliance on implementer summaries or other indirect evidence:** yes / no;
  identify what was used
- **Checks reviewed: commands or methods, outcomes, and evidence locations:**
- **Findings, severity, and resolution or authorized exception references:**
- **Unrun or failed checks, remaining risks, and limitations:**
- **Reviewer's own independently reached conclusions:**
- **Review outcome, date, and record location:**

The reviewer must independently examine the artifact and evidence and reach
their own conclusions, not merely repeat the implementer's assessment. A
different agent, model, session, or provider alone does not establish
independence. AI review may provide supplementary analysis but does not
replace a required independent human review. The criteria for when AI review
can satisfy an independent-review obligation that does not require a human
remain unresolved under ADR-0006.

An exception is not a passed check; preserve the actual failed or not-run
outcome. A summary alone cannot satisfy the Reviewed gate. A preliminary review
must be labelled as such when the Verified gate is blocked.
Follow the [evidence and retention requirements](../lifecycle.md#evidence-and-retention);
do not copy unnecessary sensitive material into the review record.
