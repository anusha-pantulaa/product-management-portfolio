# LaunchLoop — Opportunity Prioritisation

**Status:** Initial qualitative ranking of unvalidated hypotheses. Not a roadmap commitment.

## Decision context

The selected long-term direction is **project intelligence**: helping product and delivery managers maintain a connected understanding of the project across requirements, progress, decisions, risks and changes.

This is not a commitment to build a broad project-management replacement. The immediate product question is which recurring PM workflow is sufficiently painful, underserved and feasible to address first.

## Candidate opportunities

| Opportunity | Potential user value | Main uncertainty | Initial stance |
|---|---|---|---|
| Project context and knowledge consolidation | Find key requirements, decisions, owners and milestones without manually searching multiple sources | How fragmented is information, and how often does this cause meaningful effort or errors? | Investigate |
| Project status synthesis | Prepare a current summary of progress, blockers, dependencies and outstanding actions | Do current tools already provide a trusted view? | Investigate |
| Change and requirement traceability | Understand what changed and which requirements, tasks or commitments may be affected | Can relationships be identified accurately from available data? | Investigate |
| Decision and approval history | Find what was decided, why, by whom and what happens next | Is missing decision context a recurring, consequential problem? | Investigate |
| Risk and attention signals | Surface stale updates, unresolved dependencies and potential delivery risks | Can useful signals be defined without creating alert fatigue? | Explore |
| AI-generated documentation | Draft structured requirements, meeting summaries and project updates | Does this reduce work, and can outputs be trusted and maintained? | Explore |
| Autonomous project decisions | Automatically change priorities, estimates or delivery commitments | High risk; requires authority, context and human judgement | Exclude from initial concept |
| Full project-management replacement | Replace task tracking, planning and collaboration tools | Broad scope, high switching costs and weak differentiation | Exclude |

## Strategic positioning: intelligence layer, not replacement suite

LaunchLoop should investigate how to connect and interpret information across existing project tools and documentation sources. Systems such as Jira may continue to own engineering tasks and execution.

The proposed differentiation is not another board or document editor. It is helping users answer project questions with current, connected and traceable information.

Integration is a hypothesis, not a foregone conclusion. Research may show that better configuration of existing tools or a lightweight workflow change solves the problem more effectively.

## Choosing the first use case

Evaluate candidate workflows using:

1. **Frequency:** How often does the user perform this work?
2. **Pain and consequence:** What time, rework, delay or decision risk does it create?
3. **Current alternatives:** How well do existing tools and manual workarounds solve it?
4. **Data availability:** Can the required information be accessed with permission and kept current?
5. **Trust requirements:** Can AI outputs be verified against source information?
6. **Feasibility:** Can a narrow experience deliver value without building a new system of record?

Do not assign numeric RICE scores until reach, impact, confidence and effort can be estimated credibly.

## Discovery questions

- What project questions do PMs answer repeatedly during a typical week?
- Where do they go to find the answer?
- Which answers require manual reconciliation across tools?
- What happens when information is missing, stale or contradictory?
- How do they track requirement changes, risks, decisions and dependencies?
- Which current dashboards or reports do they trust, and why?
- What would they stop doing if a product reliably provided this information?

## What would change this ranking?

- Existing tools already provide an accurate, trusted project-wide view.
- The main pain is process discipline or data quality rather than information fragmentation.
- Users do not want another layer or cannot grant access to source systems.
- AI cannot reliably preserve source context, freshness and traceability.
- Research identifies one narrower workflow with substantially greater value.

## Next evidence to collect

- Observe two or three PMs preparing a project status update or answering stakeholder questions.
- Ask for a recent example where project context was difficult to find.
- Map the sources, handoffs and manual reconciliation steps.
- Record frequency, time spent and consequences.
- Identify existing tool features and workarounds.
- Test whether users value a consolidated, source-linked answer enough to change their workflow.
