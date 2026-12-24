# LaunchLoop — Product Decision Log

Record material choices, alternatives, evidence, trade-offs and conditions that would cause a decision to change.

| ID | Decision | Current position | Rationale | Confidence | Revisit when |
|---|---|---|---|---|---|
| D-001 | Public case-study positioning | Company-agnostic independent concept | Keep the portfolio reusable and avoid implying affiliation with any organisation | High | If the project later becomes an authorised company case study |
| D-002 | Product problem space | Project-wide information fragmentation and context reconstruction | Product and delivery managers may need a connected view across requirements, progress, decisions, risks and changes | Low | After customer interviews and workflow evidence |
| D-003 | Role of AI | Assistive, explainable and human-reviewed | AI may accelerate synthesis but should not own consequential product decisions | Medium | After usability, quality and trust testing |
| D-004 | Long-term product direction | Project Intelligence | User wants to maintain the complete project picture, not focus only on change requests | Medium as a product direction; low as a validated market opportunity | If discovery shows a narrower problem has substantially greater value |
| D-005 | Initial product scope | Complement existing project and documentation tools; do not replace them | Avoid broad platform scope and unnecessary migration burden | Medium | If research reveals a compelling replacement use case |
| D-006 | Build-versus-integrate direction | Investigate an integration-first intelligence layer | Existing tools may remain systems of record while LaunchLoop connects and interprets their information | Low | If research shows integration adds little value or source data cannot be accessed reliably |
| D-007 | Initial discovery focus | Identify the most painful recurring PM workflow for maintaining project context | The broader vision needs a narrow, evidence-backed entry point | Low | After workflow observation and customer interviews |

## D-004 — Supporting rationale and caveats

- **User's reasoning:** LaunchLoop should help product managers maintain the complete project picture rather than only managing change requests.
- **Decision:** Adopt Project Intelligence as the broader product direction.
- **Evidence available:** User's product preference and discussion of a current project that uses Excel to track requirements, deliverables, task assignments, completion status, timelines, milestones and client-requested changes.
- **Assumptions:** Other teams may experience similar information fragmentation; this has not been validated.
- **Alternatives considered:** Specialised change and decision intelligence; a broader project intelligence layer.
- **Trade-off:** A broader vision can address more PM needs, but risks becoming unfocused and competing with established platforms.
- **Confidence:** Medium in the chosen direction; low in the existence, severity and willingness-to-pay for the hypothesised market problem.
- **What would change this decision?** Discovery shows that one narrower workflow has substantially greater user value or that current tools already solve the broader need.

## Decision quality rule

A decision can be made with incomplete information, but the uncertainty must be visible. Do not upgrade a hypothesis to a fact simply because it appears in this log.
