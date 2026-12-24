# LaunchLoop — Product Decision Log

Record material choices, alternatives, evidence, trade-offs and conditions that would cause a decision to change.

| ID | Decision | Current position | Rationale | Confidence | Revisit when |
|---|---|---|---|---|---|
| D-001 | Public case-study positioning | Company-agnostic independent concept | Keep the portfolio reusable and avoid implying affiliation with any organisation | High | If the project later becomes an authorised company case study |
| D-002 | Product problem space | Client-requested changes and their delivery/business implications | A narrower workflow to investigate than general feedback and task management | Low | After customer interviews and workflow evidence |
| D-003 | Role of AI | Assistive, explainable and human-reviewed | AI may accelerate synthesis but should not own consequential product decisions | Medium | After usability, quality and trust testing |
| D-004 | Initial discovery focus | End-to-end change-request assessment and approval | Potentially connects request clarification, impact assessment, approvals and delivery updates | Low | If evidence supports a different problem |
| D-005 | Initial product scope | Complement existing delivery tools; do not replace them | Avoid broad platform scope and unnecessary migration burden | Medium | If research reveals a compelling replacement use case |
| D-006 | Build-versus-integrate direction | Investigate an integration-first workflow layer around tools such as Jira | Jira may manage engineering tasks while business impact and client approval may involve other processes; this gap is not yet validated | Low | If research shows existing tools already solve the workflow or integration adds little value |

## D-006 — Supporting rationale and caveats

- **User's reasoning:** Jira tracks tasks, but business impact and client approval may be fragmented.
- **Decision:** Investigate integration rather than building a replacement task-management platform.
- **Evidence available:** Product strategy discussion only; no customer interviews or workflow observations yet.
- **Assumptions:** Some teams may manage scope, commercial implications and approvals outside their engineering tracker.
- **Alternatives considered:** Build another task platform; build a generic AI layer; investigate a specialised change-request workflow integrated with existing tools.
- **Trade-off:** Integration can reduce switching costs, but creates dependencies on third-party APIs, permissions, data models and customer configurations.
- **Confidence:** Low — direction selected for discovery, not validated as a product opportunity.
- **What would change this decision?** Evidence that existing tools already handle the workflow effectively, or that the proposed gap is not frequent or consequential.

## Decision record template

### D-00X — [Decision title]

- **Date:**
- **Status:** Proposed / Accepted / Reversed
- **Context:**
- **Evidence available:**
- **Assumptions:**
- **Options considered:**
- **Decision:**
- **Rationale:**
- **Trade-offs and risks:**
- **Confidence:** Low / Medium / High
- **What would change this decision?**
- **Owner / contributors:**

## Decision quality rule

A decision can be made with incomplete information, but the uncertainty must be visible. Do not upgrade a hypothesis to a fact simply because it appears in this log.
