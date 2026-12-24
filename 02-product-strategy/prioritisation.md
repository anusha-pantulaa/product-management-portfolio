# LaunchLoop — Opportunity Prioritisation

**Status:** Initial qualitative ranking of unvalidated hypotheses. Not a roadmap commitment.

## Decision context

The first concept overlapped with existing product-management and engineering tools. The current strategic direction is to investigate a narrower workflow around client-requested scope changes, while integrating with existing systems rather than replacing them.

The key question is whether teams experience a meaningful gap between recording an engineering task and evaluating, approving and communicating its business and delivery implications.

## Candidate opportunities

| Opportunity | Potential user value | Main uncertainty | Initial stance |
|---|---|---|---|
| Change-request intake and clarification | Capture a request with enough context to assess it | Are requests routinely incomplete or scattered? | Investigate |
| Scope and delivery impact assessment | Bring effort, dependencies, timeline and scope implications into one review | Are impacts difficult to assess or communicate today? | Investigate |
| Client review and approval traceability | Record options, decisions, approvers and rationale | Is the current approval process genuinely fragmented? | Investigate |
| Jira/Linear integration | Link approved changes to existing engineering work | Which system is authoritative, and what data/API access is available? | Validate feasibility |
| AI-assisted change summaries | Reduce manual synthesis of request details and impact inputs | Can AI produce reliable summaries from available context? | Explore after workflow validation |
| Autonomous estimates or approvals | Automatically decide cost, priority or delivery dates | High risk; requires judgement, authority and commercial context | Exclude from initial concept |
| Full project-management replacement | Replace task tracking, planning and delivery tools | Broad scope, high switching costs and weak differentiation | Exclude |

## Current discovery focus

Investigate the end-to-end **client change-request workflow**:

1. A client raises a request.
2. The team clarifies the intended outcome and missing details.
3. Relevant scope, dependencies and delivery context are gathered.
4. Engineering and delivery stakeholders assess possible impacts.
5. The client and authorised business stakeholders review options.
6. A decision and rationale are recorded.
7. If approved, the change is reflected in the existing delivery system.
8. The client receives an updated commitment or next step.

This sequence is a research prompt, not a claim that every agency follows the same process.

## Strategic choice: integrate, do not replace

The current product hypothesis is to complement systems such as Jira or Linear. A potential differentiation area is the cross-functional change-control workflow around engineering work—not another backlog, board or roadmap.

Integration is not yet a confirmed solution. Research may show that a Jira configuration, workflow automation or process change is sufficient and that a standalone product is unnecessary.

## Prioritisation method

Use a two-step method:

1. **Evidence gate:** Is the problem repeated, consequential and poorly served by current tools or processes?
2. **Comparative assessment:** Compare opportunities on user pain, frequency, business impact, strategic fit, confidence, integration complexity and implementation effort.

RICE may be useful once reach, impact, confidence and effort can be estimated credibly. Numeric scores now would create false precision.

## What would change this ranking?

- Jira or existing agency tooling already supports the workflow effectively.
- Change requests are rare or low-impact.
- The main pain is unclear contracts or weak governance rather than a software workflow.
- The buyer does not value improved traceability enough to pay for it.
- Integration effort or data-access constraints outweigh the benefit.
- Research reveals a more frequent and costly adjacent problem.

## Next evidence to collect

- Recent real change requests, including one handled smoothly and one that caused difficulty.
- Current tools, documents, approval steps and handoffs.
- How scope, cost, effort and schedule impacts are assessed.
- Who can estimate, approve and communicate changes.
- Time spent, rework, delays, disputes or missed expectations.
- What Jira already handles and what is managed outside it.
- Existing workarounds, integrations and competing products.
