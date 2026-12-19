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

The [provider adapter strategy](adapters/README.md) describes how provider
entry points may be introduced and verified. No provider adapter, automated
gate, schema, or enforcement mechanism is implemented by this baseline.

The [architecture decision](project/decisions/ADR-0001-architecture.md)
records the approval that is known. The governance lifecycle describes
authority, risk, trusted-baseline bootstrap, and evidence; reusable
[task](governance/templates/engineering-task.md),
[review](governance/templates/independent-review.md),
[handoff](governance/templates/agent-handoff.md), and
[decision](governance/templates/decision-record.md) templates support its use.
Authority assignments and other open decisions are listed in the project
specification. Instructions reduce risk but cannot guarantee correct behavior.
If required context or authority is missing, stop and request human direction.
