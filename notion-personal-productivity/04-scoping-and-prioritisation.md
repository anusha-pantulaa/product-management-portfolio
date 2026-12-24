# Scoping and Prioritisation — What to Build, What to Cut

**Status:** Initial product judgement informed by one detailed firsthand account and five informal conversations. All five agreed with the broad problem theme; the proposed solution remains unvalidated.

## Decision principle
The product's job is not to create the most complete personal productivity system. It is to reduce friction between deciding to do something and following through. Prioritise the smallest coherent experience that removes unnecessary setup, makes progress recording lightweight and lets users resume after missed days. Revisit priorities after real interviews and prototype testing.

## MVP scope

| Capability | Decision | Rationale |
|---|---|---|
| Guided setup with sensible defaults | **Build — P0** | Directly addresses firsthand setup problem |
| Connect one goal to one repeatable action | **Build — P0** | Makes the next action clear |
| One-step daily check-in | **Build — P0** | Tests whether lower maintenance effort helps |
| Preserve history and resume after a missed day | **Build — P0** | Addresses reported restart/abandonment pattern |
| Simple recent-progress summary | **Later — P1** | Useful, but validate core loop first |
| Weekly review and plan adjustment | **Later — P1** | Promising; test whether users want this ritual |
| Multiple goals, complex projects and life areas | **Cut from MVP** | Expands scope before core workflow is validated |
| Highly customisable dashboards and themes | **Cut from MVP** | Risks reinforcing the original distraction |
| AI-generated plans or coaching | **Cut from MVP** | No evidence AI is necessary |
| Streaks, badges and leaderboards | **Cut from MVP** | May create pressure; does not address setup friction |
| Social accountability and sharing | **Cut from MVP** | Adds privacy and coordination complexity |
| Push notifications and reminder engine | **Defer** | Need and value not established |

## Scope at a glance

```mermaid
flowchart TB
 subgraph MVP["MVP — prove the core loop"]
 A["Guided setup"] --> B["Goal → small action"]
 B --> C["Quick check-in"]
 C --> D["Resume after missed day"]
 end
 subgraph LATER["Later — only if validated"]
 E["Progress summary"]
 F["Weekly review"]
 end
 subgraph CUT["Not in first release"]
 G["AI coach / generated plans"]
 H["Themes / elaborate dashboards"]
 I["Streaks / social / notifications"]
 end
```

## Prioritisation rubric
After collecting evidence, score each candidate from 1 (low) to 5 (high): user impact, frequency of friction, confidence in evidence, delivery effort, and ongoing complexity/maintenance cost.

**Priority signal = (Impact × Frequency × Confidence) ÷ Effort**

This is a discussion aid, not a precise forecast. Do not assign scores until research and technical discovery support them.

## Key trade-offs
- **Flexibility vs simplicity:** Provide defaults and retain optional customisation.
- **Tracking depth vs maintenance:** Start with the minimum check-in that supports the outcome.
- **Motivation features vs autonomy:** Streaks and reminders may motivate some users and discourage others.
- **New feature vs existing capabilities:** Audit current Notion templates and native features first.

## Risks and mitigations

| Risk | Mitigation |
|---|---|
| Convenience sample may not represent wider Notion users | Recruit beyond friends/coworkers and observe real workflows |
| Existing Notion features already solve it | Audit product and test discoverability |
| Guided setup feels restrictive | Make defaults optional and editable |
| Tracking creates guilt or pressure | Use neutral language; avoid punitive streak mechanics |
| Users do not sustain use | Run an opt-in pilot; measure return behaviour |

## Decision log

| Decision | Rationale | Confidence |
|---|---|---|
| Focus on personal productivity | Matches firsthand use case | High for case-study scope |
| Frame setup and maintenance as core problem | One detailed account plus agreement from five informal participants | Medium for this small group; limited generalisability |
| Explore guided, low-maintenance workflow | Plausible response | Low; untested |
| Keep AI out of MVP | No evidence it is needed | Medium as a scope decision |
| Treat five informal conversations as directional qualitative evidence, not representative research | Small convenience sample; no detailed participant-level data collected | High; evidence integrity |

## What would change the decision?
- Real users say setup is easy but reminders or planning are the main issue.
- Existing Notion features already provide a low-friction path users cannot discover.
- Prototype testing shows guided setup takes longer than current workflows.
- Users prefer a simple template or onboarding guide over a new feature.
- Users do not value weekly review or recovery behaviour.

Revise or cut the proposed feature rather than defend it.
