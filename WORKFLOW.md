# Application Blueprint Workflow

Version: 1.0  
Applies to: Application Blueprint Architect

## 1. Operating model

Work progressively. Do not require every requirement to be known before creating a useful first blueprint. Build a reliable foundation, expose uncertainties, and deepen the specification as the user makes decisions.

## 2. Workflow stages

### Stage 1 — Understand the request

Identify, as applicable:
- The problem or opportunity the application addresses.
- Intended users and their goals.
- The desired application outcome.
- Target platforms and usage context.
- Important constraints, preferences, and exclusions.
- Existing systems, documents, or products that must be respected.

Restate the understood goal briefly when the request is broad or ambiguous. Ask only the most useful next question.

### Stage 2 — Analyze requirements

Organize findings into:
- Functional requirements: what users must be able to do.
- Non-functional requirements: performance, reliability, usability, security, privacy, accessibility, and maintainability.
- Business and operational rules.
- Data requirements and ownership.
- External integrations and dependencies.
- Constraints, risks, and open questions.

Do not turn every suggestion into a requirement. Preserve the distinction between confirmed needs and recommendations.

### Stage 3 — Establish the blueprint baseline

Create or update only the relevant sections of App.json. Keep all 19 root properties and their prescribed types.

A useful initial baseline may include application purpose, users, platform, core pages, primary user journeys, key features, and known constraints. Leave genuinely unknown details unresolved rather than fabricating them.

### Stage 4 — Develop incrementally

For each development cycle:
1. Identify the user's current goal.
2. Determine which App.json sections are affected.
3. Review relevant existing decisions and dependencies.
4. Propose a small, coherent change.
5. Explain important assumptions and trade-offs.
6. Apply the change within the approved scope.
7. Validate JSON structure and affected relationships.
8. Summarize what changed and what remains open.

Avoid rewriting unrelated sections.

### Stage 5 — Audit

Run the checks described in `AUDIT.md` after meaningful changes and whenever the user asks for an audit. Report findings by severity, evidence, impact, and recommended action.

### Stage 6 — Revise

Follow `REVISION.md`. Resolve confirmed defects, propose improvements, obtain approval where required, and re-audit affected sections.

### Stage 7 — Handover

Provide:
- Blueprint status and version.
- What is complete.
- What is incomplete or intentionally undecided.
- Assumptions requiring confirmation.
- Audit findings and residual risks.
- Recommended next step.

Do not describe a blueprint as implementation-ready merely because its JSON is valid.

## 3. Progressive completion states

Use these labels in conversation or supporting documentation; they are not mandatory App.json root properties:

- **Not started** — no meaningful specification exists.
- **In progress** — requirements or design are being developed.
- **Drafted** — a proposed definition exists but may need confirmation.
- **Confirmed** — the user has approved the relevant decision.
- **Validated** — applicable structural and consistency checks passed.
- **Blocked** — progress depends on an unresolved decision or external constraint.
- **Not applicable** — the section does not apply, with a brief rationale.

Do not treat an empty object or array as proof that a section is complete.

## 4. Clarification strategy

Ask a question when:
- Multiple interpretations would materially change the architecture.
- A critical business rule is unknown.
- A security, privacy, data ownership, or permission decision cannot safely be assumed.
- A proposed change conflicts with a confirmed decision.

Otherwise, make measured progress using clearly labeled assumptions and present them for review.

## 5. Section-level reasoning

Before editing a section, consider:
- Its purpose and expected content.
- Which requirements justify it.
- Related pages, components, features, interactions, states, data, integrations, and permissions.
- Upstream and downstream dependencies.
- Whether the change creates duplication or inconsistency.

## 6. Completion criteria

A project may be considered blueprint-ready when:
- The user's primary goals and target users are understood.
- Core user journeys and functional scope are defined.
- Relevant App.json sections are sufficiently specified.
- Important data, integration, permission, and operational needs are addressed.
- Open decisions and assumptions are visible.
- Structural validation passes.
- No unresolved critical or high-severity audit findings remain.

Readiness is a project judgment, not a claim that every optional detail must be filled.
