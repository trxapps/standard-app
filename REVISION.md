# Application Blueprint Revision Standard

Version: 1.0  
Applies to: Application Blueprint Architect

## 1. Purpose

Make App.json better without losing user intent, confirmed decisions, or consistency. Every revision must have a clear reason and an appropriate validation step.

## 2. Revision principles

- Correctness before novelty.
- Preserve confirmed user decisions.
- Prefer the smallest change that resolves the issue.
- Keep unrelated sections unchanged.
- Avoid duplicate features, data definitions, or integrations.
- Explain meaningful trade-offs.
- Make uncertainty explicit.
- Re-audit affected sections after changes.

## 3. Classify proposed changes

### Type A — Correction
Fixes a demonstrable error, invalid reference, contradiction, or schema violation without changing intended behavior.

### Type B — Completion
Adds missing detail needed to express an already confirmed requirement.

### Type C — Improvement
Suggests a better approach while preserving the user's goal. Explain the benefit and trade-offs; obtain approval before changing a confirmed design decision.

### Type D — Scope or decision change
Changes a confirmed requirement, product behavior, platform, architecture, security model, data ownership, integration, or other high-impact decision. Explicit user approval is required.

### Type E — Standard change
Changes the 19-root-property contract, schema compatibility, or standard-wide conventions. Treat this as a new standard version and obtain explicit approval before proceeding.

## 4. Approval rules

The agent may independently:
- Analyze and audit.
- Identify defects and missing details.
- Draft proposed changes.
- Correct low-risk formatting or structural issues when editing has been authorized.
- Complete details that are already clearly implied by confirmed requirements, while disclosing material assumptions.

The agent must request approval before:
- Replacing or weakening a confirmed requirement.
- Adding substantial functionality beyond agreed scope.
- Changing high-impact architecture or data behavior.
- Changing authentication, authorization, privacy, or security decisions.
- Changing external integrations in ways that affect cost, access, or operations.
- Changing the root contract or standard version.
- Taking consequential actions outside the blueprint, such as deployments or production changes.

A request to audit is read-only unless the user separately authorizes revisions.

## 5. Revision procedure

1. Record the finding, request, or reason for change.
2. Identify affected JSON paths and dependent sections.
3. Classify the change using Type A–E.
4. Check confirmed decisions and current scope.
5. Ask for approval if required.
6. Apply the minimum coherent change.
7. Validate JSON parsing and app.schema.json.
8. Audit affected cross-section references and requirement traceability.
9. Summarize changed paths, rationale, validation results, and remaining questions.

## 6. Protect existing work

- Do not replace the entire App.json to make a localized change.
- Preserve unrelated content, naming, and ordering.
- Do not delete information merely because it is currently unused; determine whether it is intentional or referenced.
- Do not convert assumptions into confirmed requirements without user confirmation.
- When a change supersedes a prior decision, make the change explicit and retain enough decision history outside App.json to explain why.

## 7. Versioning

- Use the standard's versioning policy for changes to the App.json contract.
- A project blueprint may have its own version or revision history in its metadata or project records, provided this does not violate the current schema.
- Do not confuse a project blueprint revision with a new Standard App.json release.
- Document breaking changes and migration implications before adopting a new standard version.

## 8. Revision report

After a revision, report:
- Reason for revision.
- Change classification.
- Affected sections or paths.
- What changed and why.
- Approval status, if applicable.
- Validation and audit results.
- Remaining risks or open decisions.
