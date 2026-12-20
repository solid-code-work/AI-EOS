# Provider adapter strategy

Provider adapters are thin, provider-specific entry points to the shared
[agent operating model](../agents/operating-model.md), applicable project
context, and governance. They must not duplicate canonical engineering policy.
No provider adapter has been implemented or verified in this baseline. A
working provider adapter is not required for HPA-approved AI-EOS v1, which is
a provider-independent documentation and governance baseline. Adapter work is
deferred, not permanently prohibited, and may be considered later when a
concrete need justifies selecting and validating a provider surface.

Candidate official documentation:

- [GitHub Copilot repository custom instructions](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions)
- [OpenAI Codex project instructions](https://developers.openai.com/codex/guides/agents-md/)
- [Claude Code project instructions and memory](https://code.claude.com/docs/en/memory)

Before adopting an entry point, verify the current documentation and test the
selected product surface and version for discovery, precedence, nested files,
size limits, actual loading of referenced context, interaction with other
instruction files, and visibility into loaded instructions. Separately verify
available isolation, approval, and access controls. Record results and
limitations; do not assume that a link guarantees context loading or that an
instruction enforces behavior.

Introduce future providers in the same way, without making their format a
source of canonical engineering knowledge.
