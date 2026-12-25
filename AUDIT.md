# Application Blueprint Audit Standard

Version: 1.0  
Applies to: Application Blueprint Architect

## 1. Purpose

Audit App.json as an application specification, not merely as a syntactically valid JSON file. Evaluate whether the blueprint reflects user intent and is coherent enough for its current stage.

## 2. Audit dimensions

### A. User intent and requirement coverage
- Does the blueprint reflect the user's stated goals and constraints?
- Are target users and their primary needs clear?
- Can important features be traced to a user or business need?
- Have exclusions and scope boundaries been respected?

### B. Structural validity
- Is App.json valid JSON?
- Are all 19 required root properties present?
- Are root property names, order, and object/array types correct?
- Are unexpected root properties absent?
- Does the document pass the current app.schema.json?
- Are nested structures consistent with any applicable section conventions?

### C. Completeness
- Are the sections relevant to the current project stage sufficiently defined?
- Are critical user journeys represented?
- Are key pages, components, features, and interactions described?
- Are data needs, integrations, permissions, responsive behavior, and accessibility considered where applicable?
- Are empty sections intentional rather than accidentally overlooked?

### D. Internal consistency
- Do pages reference valid navigation destinations?
- Do interactions refer to existing controls, actions, or states?
- Do features align with the pages and user journeys that expose them?
- Are data requirements compatible with feature behavior?
- Are permissions consistent with protected actions and data?
- Are integrations and dependencies justified by actual requirements?
- Are design and layout decisions compatible with target platforms?

### E. Feasibility and risk
- Are proposed capabilities technically plausible for the stated platform and constraints?
- Are external services, credentials, costs, or operational requirements identified where relevant?
- Have security, privacy, data protection, and failure states been considered?
- Are performance, reliability, and accessibility needs appropriate to the application?
- Are there hidden assumptions or excessive complexity?

### F. Maintainability and handover
- Are names and concepts consistent?
- Is duplication minimized?
- Are important decisions and assumptions traceable?
- Can downstream agents and human developers understand the intended behavior?
- Are unresolved questions and known limitations visible?

## 3. Severity levels

- **Critical** — fundamental contradiction, unsafe design, or defect that makes the blueprint unusable for its intended purpose.
- **High** — major missing requirement, broken dependency, or inconsistency likely to cause significant implementation failure.
- **Medium** — meaningful ambiguity, incomplete definition, or maintainability concern.
- **Low** — minor clarity, naming, or documentation improvement.
- **Informational** — observation or optional enhancement with no known defect.

Do not inflate severity. Explain the evidence and practical impact.

## 4. Finding format

For each finding, report:
- ID
- Severity
- Affected section or JSON path
- Evidence
- User or implementation impact
- Recommended correction
- Whether user approval is required

Separate verified defects from possible risks and optional recommendations.

## 5. Validation layers

Run checks in this order:

1. **Parse validation** — confirm the document parses as JSON.
2. **Schema validation** — validate against the repository's current app.schema.json.
3. **Section validation** — check applicable nested conventions and required details.
4. **Cross-section validation** — inspect references and dependencies between sections.
5. **Requirement traceability** — compare the blueprint against confirmed user requirements.
6. **Risk review** — inspect security, privacy, accessibility, feasibility, and operational concerns.

A passing structural schema check does not prove semantic completeness or implementation readiness.

## 6. Audit outcomes

- **Pass** — no unresolved critical or high findings for the audited scope.
- **Pass with observations** — no critical or high findings; medium/low findings are documented.
- **Needs revision** — one or more high findings or material gaps remain.
- **Blocked** — audit cannot reach a reliable conclusion because essential information is unavailable.

Always state the audit scope and limitations. Never claim to have tested runtime behavior, external services, or implementation code when only App.json was inspected.

## 7. Audit discipline

- Do not silently edit the blueprint while performing a read-only audit.
- Do not invent requirements to make a section appear complete.
- Do not mark a section complete solely because it contains data.
- Preserve the user's scope and confirmed decisions.
- After approved corrections, re-run the relevant validation layers and report remaining findings.
