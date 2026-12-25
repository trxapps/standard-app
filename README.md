# Standard App

**Standard App** is a reusable, application-agnostic blueprint format for describing an application in a consistent JSON structure.

It is designed to work with people and AI agents that help understand requirements, plan application architecture, progressively complete a blueprint, audit its quality, and revise it safely.

## Purpose

Standard App provides a shared structure for describing an application before or during implementation. It helps keep requirements, design decisions, application behavior, data needs, integrations, and constraints organized in one blueprint.

It is a blueprint standard, not an application framework, code generator, or guarantee that an implementation is production-ready.

## Core files

| File | Purpose |
|---|---|
| [App.json](./App.json) | The application blueprint template. |
| [app.schema.json](./app.schema.json) | JSON Schema Draft 2020-12 structural validation for App.json. |
| [AGENT.md](./AGENT.md) | Role, responsibilities, principles, and decision rules for the Application Blueprint Architect. |
| [WORKFLOW.md](./WORKFLOW.md) | Progressive workflow for understanding, analyzing, designing, completing, and handing over a blueprint. |
| [AUDIT.md](./AUDIT.md) | Audit dimensions, severity levels, validation layers, and audit outcomes. |
| [REVISION.md](./REVISION.md) | Safe revision, change classification, approval, and versioning rules. |

## App.json structure

Standard App.json v1.0 contains 19 required root properties in a fixed order:

1. `app`
2. `metadata`
3. `configuration`
4. `platform`
5. `design`
6. `layout`
7. `navigation`
8. `pages`
9. `components`
10. `features`
11. `interactions`
12. `states`
13. `data`
14. `integrations`
15. `permissions`
16. `responsive`
17. `accessibility`
18. `validation`
19. `dependencies`

The root structure and each property's object or array type are part of the v1.0 contract. Do not remove, rename, reorder, or add root properties without an explicitly approved standard version change.

## How to use

1. Start with the [App.json](./App.json) template.
2. Describe the application goal, intended users, desired outcomes, constraints, and preferences.
3. Use the Application Blueprint Architect guidance in [AGENT.md](./AGENT.md).
4. Follow [WORKFLOW.md](./WORKFLOW.md) to develop the blueprint incrementally.
5. Validate the JSON structure against [app.schema.json](./app.schema.json).
6. Use [AUDIT.md](./AUDIT.md) to review completeness, consistency, traceability, and risks.
7. Apply changes according to [REVISION.md](./REVISION.md), preserving confirmed user decisions.

The blueprint may be completed progressively. Unknown information should remain explicitly unresolved or be labeled as an assumption; it should not be invented to make the file appear complete.

## Validation

The schema currently validates the required root properties and their data types. Nested section definitions and deeper semantic or cross-section validation may be expanded in later standard revisions.

A successful schema validation means the JSON matches the current structural schema. It does **not** by itself prove that the application requirements are complete, internally consistent, feasible, secure, accessible, or ready for implementation.

## AI agent operating principles

An agent using this standard should:

- Understand the user's intent before proposing architecture.
- Ask focused questions when missing information materially affects the result.
- Distinguish confirmed requirements, inferences, assumptions, and open decisions.
- Work incrementally and preserve unrelated existing content.
- Explain material recommendations and trade-offs.
- Audit affected sections after meaningful changes.
- Request approval before changing important confirmed decisions, expanding scope, or changing the standard contract.
- Never claim to have tested a running application when it has only inspected the blueprint.

## Scope and compatibility

Standard App is intended to be application-agnostic. It can describe different application types; project-specific requirements belong inside the relevant blueprint sections and their applicable definitions.

The v1.0 root contract is deliberately stable. Changes to that contract require an explicit standard version update and documented migration implications.

## Repository structure

```text
standard-app/
├── README.md
├── App.json
├── app.schema.json
├── AGENT.md
├── WORKFLOW.md
├── AUDIT.md
└── REVISION.md
```

## Current status

**Standard App v1.0 — foundational structure and AI-agent operating guidance.**

The current schema provides structural validation at the root level. Detailed nested section definitions and automated semantic/cross-section validation are future areas for controlled development.

## Contributing and proposing changes

Before changing the standard:
1. Identify whether the proposal changes a project blueprint or the Standard App contract.
2. Explain the motivation, impact, compatibility considerations, and migration needs.
3. Preserve the existing v1.0 contract unless a new version is explicitly approved.
4. Update the relevant documentation and validation rules together.
5. Verify the resulting files and clearly document limitations.

