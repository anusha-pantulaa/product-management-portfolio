# LaunchLoop — Product Goals and Measurement

**Status:** Proposed measurement model; no baseline or targets have been validated.  
**Principle:** Measure outcomes before choosing feature-level success metrics.

## Product outcome hypothesis

Reduce the time and effort product and delivery managers spend reconstructing project context, while improving their ability to identify important changes, risks and decisions requiring attention.

## Candidate outcomes and metrics

| Outcome | Candidate metric | How it could be measured | Caution |
|---|---|---|---|
| Faster project understanding | Time required to answer a defined set of project-status questions | Timed task using current workflow and prototype | Faster answers must remain accurate |
| Better information traceability | % of sampled requirements, decisions and changes linked to relevant source records | Audit a sample of linked records | A link existing does not prove it is correct |
| Earlier risk awareness | Time between an identifiable risk signal and its acknowledgement by an owner | Compare source event and acknowledgement timestamps | Detection depends on signal availability and agreed risk definitions |
| Less manual consolidation | Time spent gathering and reconciling project updates per week | Before/after time study | Self-reported estimates may be biased |
| Better decision follow-through | % of decisions with owner, rationale and next action recorded | Structured quality review | Documentation completeness is a proxy, not the outcome itself |
| Safe AI assistance | Material error/omission rate and human correction rate in AI outputs | Review a representative sample | Define severity and sampling method before setting thresholds |

## North Star candidate

**Project questions answered accurately with traceable, current source information.**

This is a candidate metric, not a final North Star. It needs a precise definition of the questions, accuracy threshold, freshness expectations and user value. Avoid rewarding answer volume or speed at the expense of correctness.

## Guardrail metrics

- Incorrect or unsupported statements in AI-generated summaries.
- Material omissions in risk or change summaries.
- Stale information presented as current.
- Incorrect links between requirements, tasks, decisions or source records.
- Percentage of AI suggestions rejected or materially edited.
- Unauthorised access or cross-client data exposure incidents.
- User-reported trust and usefulness.

## Goal-setting approach

1. Observe how target users currently gather project context and establish a baseline.
2. Identify a narrow set of recurring, high-value project questions.
3. Define what counts as an accurate, current and traceable answer.
4. Set targets only after baseline and stakeholder expectations are understood.
5. Review metric quality to ensure efficiency does not undermine accuracy, transparency or trust.

**Do not present numeric targets or performance improvements as achieved results.**
