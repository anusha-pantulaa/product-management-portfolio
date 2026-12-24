# LaunchLoop — Opportunity Prioritisation

**Status:** Initial qualitative ranking of unvalidated hypotheses. Not a roadmap commitment.

## Decision context

The product concept could address several adjacent opportunities. The first strategic choice is where to focus discovery, not which features to build.

## Candidate opportunities

| Opportunity | Potential user value | Strategic fit | Main uncertainty | Initial stance |
|---|---|---|---|---|
| Feedback intake and classification | Organise incoming feedback into actionable categories | High | Is intake fragmentation a frequent, costly problem? | Explore |
| Context linking and duplicate detection | Connect feedback to existing requirements, decisions and work | High | Can relevant context be identified reliably across tools? | Explore |
| Scope-change impact summaries | Make potential impact and dependencies easier to review | High | Do teams lack this visibility today, and who needs it? | Explore |
| AI-generated user stories | Reduce drafting effort | Medium | Is drafting the bottleneck, and are outputs usable? | Defer |
| Automated priority decisions | Suggest or assign priority | Low initially | High risk of false authority and missing business context | Exclude from initial concept |
| Full project-management replacement | Consolidate all planning and delivery work | Low initially | Very broad scope, high switching costs and competition | Exclude |

## Proposed discovery focus

Investigate **feedback-to-decision traceability** first: how a piece of client feedback is captured, interpreted, checked against existing context, assigned an owner and given a disposition.

This is a discovery focus, not a validated product wedge. Scope-change impact may prove more valuable after interviews.

## Prioritisation method

Use a two-step method:

1. **Evidence gate:** Is there a repeated, consequential problem supported by recent examples from target users?
2. **Comparative assessment:** Compare opportunities on user pain, frequency, business impact, strategic fit, confidence and implementation effort.

RICE can be useful once reach, impact, confidence and effort can be estimated with some basis. At this stage, numeric RICE scores would create false precision because we do not yet have customer reach data, impact evidence or delivery estimates.

Reference: [Intercom — RICE prioritisation](https://www.intercom.com/blog/rice-simple-prioritization-for-product-managers/).

## What would change this ranking?

- Interview evidence shows another workflow is more frequent or costly.
- Existing tools already solve feedback intake well.
- The primary buyer values reporting, auditability or client communication more than triage.
- Teams cannot safely connect the necessary data sources.
- Users do not trust AI assistance or prefer a non-AI workflow.

## Next evidence to collect

- Three to five recent feedback examples per interviewee.
- Current tools and handoffs used for each example.
- Time, rework, delays or misunderstandings caused.
- How decisions are recorded and communicated.
- Existing workarounds and competing tools.
