# Adopting AI-EOS in an Existing or New Project

## 1. Purpose

This guide explains how to use AI-EOS in a project that already has its own
repository, folder structure, architecture, technologies, conventions, and
development process.

AI-EOS provides shared engineering governance. It does not replace the
project's own architecture, requirements, or conventions.

The project remains responsible for its own technical and business decisions.

## 2. Where to put AI-EOS files

Keep the existing project structure. Do not move or rename source-code folders
just to adopt AI-EOS.

Recommended arrangement:

```text
ProjectRoot/
├── AGENTS.md
├── README.md
├── src/
├── tests/
└── docs/
    ├── ai-eos/
    │   ├── adoption/
    │   │   ├── README.md
    │   │   └── adoption-record.md
    │   ├── adapters/
    │   ├── agents/
    │   ├── governance/
    │   │   └── templates/
    │   ├── standards/
    │   ├── framework-consumers/  # Optional reference material
    │   └── README.md              # Created by the adopting project
    ├── architecture/
    ├── decisions/
    ├── requirements/
    └── engineering/
```

This is a recommended layout, not a mandatory one. If the project already has
equivalent documentation folders, use them instead of creating duplicates.

## 3. Install the AI-EOS documentation

1. Select the AI-EOS version approved for the project.
2. Copy these paths from the AI-EOS repository into `docs/ai-eos/`, preserving
   their relative folder structure:
   - `governance/`
   - `standards/`
   - `agents/`
   - `adapters/`
   - `adoption/README.md` (this guide)
3. `framework-consumers/` is optional reference material for projects that
   need Framework consumer guidance. It is not a universal AI-EOS requirement.
4. Create `docs/ai-eos/README.md` as the adopting project's entry point; do not
   copy the AI-EOS root `README.md` as though it were project-specific. Record:
   - Adopted AI-EOS version.
   - Exact source revision or manifest identity.
   - AI-EOS folders copied.
   - Optional reference material retained.
   - Adoption date and approving human authority.
5. Do not place these AI-EOS project records among the adopting project's own
   project records:
   - `PROJECT-CHECKPOINT.md`
   - `project/specification.md`
   - `project/decisions/`
   - AI-EOS root `README.md`
6. AI-EOS ADRs may optionally be retained in a clearly labelled AI-EOS
   reference or provenance location, such as
   `docs/ai-eos/references/ai-eos-decisions/`. Never represent them as
   decisions approved by the adopting project.
7. Do not modify adopted AI-EOS rules without recording and authorizing the
   change.

The project may maintain a local copy of the adopted baseline. Updates should
be deliberate and traceable.

## 4. Document the project's own identity and conventions

Before starting new engineering work, inspect the existing project.

Identify and document, where applicable:

- Project purpose, scope, and requirements.
- Existing architecture and architectural boundaries.
- Source-code and test organization.
- Programming languages, frameworks, and dependencies.
- Naming and coding conventions.
- API and integration conventions.
- Data and persistence conventions.
- Security requirements and trust boundaries.
- Testing and verification strategy.
- Build, deployment, and release processes.
- Existing decisions and known constraints.
- Existing AI-agent instructions.

Use existing authoritative documents where they already contain this
information. Do not create duplicate documents merely to match the suggested
folder layout.

If information is missing or unclear, record it as unknown or requiring a
human decision. Do not invent a convention or silently change an existing
decision.

## 5. Configure AI-agent instructions

Create an `AGENTS.md` in the repository root. This copyable example assumes
the recommended `docs/ai-eos/` layout; update paths if the project uses
different locations.

~~~markdown
# AGENTS.md — Project Instructions

## Mandatory instructions
This repository uses AI-EOS for shared engineering governance.

Before starting any task, read and follow:

1. `docs/ai-eos/README.md` — adopted AI-EOS version and document entry point.
2. `docs/ai-eos/governance/lifecycle.md` — engineering lifecycle and governance requirements.
3. `docs/ai-eos/standards/engineering.md` — shared engineering standards.
4. `docs/ai-eos/agents/operating-model.md` — human and AI agent responsibilities.
5. The relevant templates under `docs/ai-eos/governance/templates/`.
6. This project's own authoritative requirements, architecture, conventions and decisions.
7. Any applicable nested `AGENTS.md` files.
Do not assume that previous conversations replace these instructions. Load the relevant instructions for every new task.

## Project-specific rules
This project's own documentation defines its:

- Purpose and requirements.
- Architecture and component boundaries.
- Technologies and dependencies.
- Coding and naming conventions.
- API and integration conventions.
- Data and persistence rules.
- Security requirements.
- Testing and verification practices.
- Approved architectural and engineering decisions.
Follow the existing project structure and conventions.

Do not invent missing requirements or architecture. If information is missing or unclear, identify it and ask the appropriate human authority.

## AI-EOS and project instruction relationship

- AI-EOS defines shared engineering governance.
- Project documentation defines project-specific engineering rules.
- Task instructions define the authorized scope and acceptance criteria.
Project rules may add stricter controls or specialize implementation guidance. They must not silently override mandatory AI-EOS governance.

If instructions conflict, identify the conflict and request human clarification before proceeding with affected work.

## Engineering work

- Inspect relevant documentation and existing implementation before making changes.
- Keep changes within the authorized task scope.
- Avoid unnecessary refactoring and dependencies.
- Preserve approved architecture and public contracts.
- Follow applicable AI-EOS verification, review, evidence and acceptance requirements.
- Report actual verification results, failures and limitations.
- Never claim approval, independent review or acceptance without evidence.

## Documentation maintenance
When an authorized change affects architecture, requirements, conventions or decisions, update the relevant project documentation.

Do not modify the adopted AI-EOS baseline as a side effect of project work. Propose broader improvements separately.

## Human authority
Humans retain authority over requirements, architecture decisions, security decisions, exceptions, acceptance and releases.

If a decision exceeds your authority or the available information is insufficient, stop and ask.

## Final rule
Understand the applicable AI-EOS instructions and this project's actual context before acting. Never guess when an important requirement or decision is missing.
~~~

Configure equivalent repository-level instructions for AI tools that do not
automatically read `AGENTS.md`.

## 6. Establish the adoption record

Create `docs/ai-eos/adoption/adoption-record.md`.

Record:

- Project name and repository.
- Adopted AI-EOS version.
- Source revision or manifest identity.
- Adoption date.
- Human authority approving adoption.
- Project operating mode: Individual, Collaborative, or Enterprise.
- Locations of project requirements, architecture, conventions, and decisions.
- Applicable external obligations and assessment status.
- Project-specific additions or stricter controls.
- Approved deviations, if any, and their authority and rationale.
- Unresolved matters and restrictions.

Do not claim that an obligation, approval, review, or control exists unless it
has been established and supported by evidence.

## 7. Resolve conflicts

AI-EOS and project documentation serve different purposes:

- AI-EOS defines shared engineering governance.
- Project documentation defines the project's requirements, architecture,
  technologies, and conventions.
- Task instructions define the scope and constraints of an individual task.

Project-specific instructions may add detail or stricter controls. They must
not silently override mandatory AI-EOS governance.

When instructions conflict:

1. Stop the affected work.
2. Identify the conflicting documents and requirements.
3. Explain the practical impact.
4. Refer the decision to the appropriate human authority.
5. Record the resolution before proceeding.

An AI agent must not resolve a material architectural, security, requirements,
or governance conflict by guessing.

## 8. Start using AI-EOS

Before the first engineering task:

1. Confirm that the adopted AI-EOS documents are available.
2. Confirm that repository-level AI instructions point to them.
3. Review the project's requirements, architecture, and conventions.
4. Identify missing decisions and applicable obligations.
5. Establish the task scope and acceptance criteria.
6. Apply the AI-EOS engineering lifecycle and evidence requirements.

For each subsequent task, agents must load the applicable instructions and
project context before making changes.

## 9. Keep the adoption current

When project architecture, conventions, requirements, or decisions change,
update the project's own authoritative documentation.

When a new AI-EOS version becomes available:

1. Review its changes.
2. Assess compatibility with the project.
3. Identify affected instructions and workflows.
4. Obtain the required human approval.
5. Update the adopted copy and adoption record.
6. Verify that repository-level AI instructions still point to the correct
   documents.

Do not automatically replace the adopted baseline.

A project-specific improvement may be proposed to AI-EOS when it is useful
beyond that project. It does not become an AI-EOS rule until separately
reviewed and approved.

## 10. Adoption completion

AI-EOS adoption is ready for project use when:

- The adopted version is identifiable.
- Applicable AI-EOS instructions are present.
- The project's existing architecture and conventions have been identified or
  their unknowns recorded.
- Repository-level AI instructions direct agents to the relevant documents.
- The adoption record is completed.
- Required obligations, security matters, and approvals are assessed for the
  intended work.
- The project can apply the AI-EOS task, verification, review, and acceptance
  lifecycle.

Adoption does not mean that every project is automatically secure, compliant,
or ready for production. Those conclusions require project-specific assessment
and evidence.
