# PRD — Notion Personal Productivity: From Goals to Consistent Action

**Status:** Portfolio concept / draft for validation  
**Product:** Notion | **Area:** Personal habit tracking and life planning

## Summary
Explore a lightweight personal productivity flow that reduces the effort required to start and maintain a personal goal/habit system. The first version focuses on guided setup, a quick daily check-in and a forgiving way to resume after missed days. This is a proposed experience, not an existing Notion feature or a commitment by Notion.

## Problem
A firsthand Notion user reported spending too much time manually setting up and customising personal productivity dashboards, often recreating attractive layouts found elsewhere. This distracts from the original goals. The system can become burdensome to maintain, leading to missed updates, abandonment or starting over.

**Evidence:** Five informal conversations with friends and coworkers who use Notion; all five agreed with the broad setup/customisation-versus-follow-through problem. This small convenience sample supports further exploration, but does not establish prevalence or validate the proposed solution.

## Target user and job to be done
**Initial segment:** People using Notion for personal organisation who want to manage habits, routines and longer-term goals without building and maintaining a complex workspace.

**JTBD:** When I decide to improve an area of my life, help me turn that intention into a small routine I can track and return to, without spending more time managing the tracker than doing the activity.

## Objective and non-goals
**Objective:** Reduce setup and recurring interaction effort while helping users maintain or resume a routine.

**Non-goals:** Replace Notion's general workspace; build a complete life-management suite; provide therapy or health advice; add AI coaching, social accountability or complex gamification in the MVP; optimise for elaborate visual customisation.

## Proposed MVP
1. **Guided start:** User names one goal, defines one small repeatable action and selects a cadence. A usable tracker is created with sensible defaults.
2. **Daily check-in:** The planned action is visible and progress can be recorded with a minimal interaction.
3. **Resume and review:** Missed days do not erase history or require restarting. A simple review lets users keep or adjust the routine.

## Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Create one goal and connect it to a repeatable action. | P0 |
| FR-02 | Select or edit a simple cadence. | P0 |
| FR-03 | Create a usable default tracker from guided setup. | P0 |
| FR-04 | Record a daily check-in with minimal interaction. | P0 |
| FR-05 | View a simple summary of recent check-ins. | P1 |
| FR-06 | Review and adjust the routine. | P1 |
| FR-07 | A missed day does not delete prior progress or force a restart. | P0 |
| FR-08 | Edit or stop a goal without breaking the rest of the workspace. | P1 |

## User stories and acceptance criteria

### US-01 — Start without building a dashboard (P0)
**As a** person starting a personal goal, **I want** guided setup with sensible defaults, **so that** I can begin without designing a tracker.
- Given a user starts setup, when they enter a goal and repeatable action, then a usable tracker is created.
- Essential setup does not require manually creating a database or configuring a dashboard.
- Optional customisation is available after setup, not required to begin.

### US-02 — Connect a goal to an action (P0)
**As a** user with a broad personal goal, **I want** to define a small repeatable action, **so that** I know what to do next.
- User can enter a goal and its associated action.
- User can choose a simple cadence.
- Goal and action remain visibly linked.

### US-03 — Record progress quickly (P0)
**As a** user following a routine, **I want** to record today's progress with minimal effort, **so that** tracking does not become another task.
- Today's planned action is visible from the main view.
- User can record completion or indicate it was not completed.
- A check-in does not require a long note or editing multiple fields.

### US-04 — Resume after a missed day (P0)
**As a** user who missed a planned action, **I want** to continue from the next opportunity, **so that** one missed day does not make me abandon the system.
- Missed or skipped days do not delete previous check-ins.
- The next planned action remains available.
- User is not forced to restart the goal or tracker.

### US-05 — Review recent progress (P1)
**As a** user, **I want** a simple view of recent activity, **so that** I can understand whether my routine is workable.
- User can see recent planned actions and check-ins.
- View distinguishes completed, missed and not-yet-due actions.
- Summary does not rely only on streaks.

### US-06 — Adjust a routine (P1)
**As a** user whose plan is too ambitious, **I want** to change the action or cadence, **so that** the system reflects my current capacity.
- User can edit the action and cadence.
- Changes apply going forward without erasing historical check-ins.
- Updated plan is visible after saving.

### US-07 — Complete a weekly reset (P1)
**As a** user, **I want** a short weekly review, **so that** I can keep, reduce or change my plan.
- User can review recent check-ins.
- User can keep or adjust the plan.
- Skipping the review does not block daily use.

## Quality and UX considerations
- Minimise required fields and avoid setup dead ends.
- Use clear labels and accessible interaction states.
- Preserve user-entered data when routines change.
- Make status understandable without colour alone.
- Support mobile and desktop use.
- Respect Notion's existing permission and privacy model.

## Success measures
No baseline or outcome data currently exists. These are **provisional usability-test targets**, not achieved performance claims.

| Metric | Method | Initial test target |
|---|---|---|
| Time to first usable tracker | Time from setup start to usable goal/action tracker | Median under 5 minutes |
| Daily check-in effort | Time to record one check-in | Median under 30 seconds |
| Setup completion | Participants completing essential setup without help | At least 4 of 5 in first usability round |
| Recovery comprehension | Participants resuming after a missed day without restarting | At least 4 of 5 in first usability round |

For sustained use, run an opt-in pilot and measure weekly active use and return after a missed planned action. A short usability test cannot prove long-term habit formation.

## Assumptions, dependencies and risks
**Assumptions:** The five conversations indicate that the problem is recognisable among this small group. Guided defaults are preferable to a blank canvas for this use case; users value resuming without losing history. These solution assumptions remain untested.

**Dependencies:** Audit current Notion capabilities; validate with real users; review accessibility and mobile usability.

**Risks:** The idea may duplicate existing templates/features; too much structure may undermine flexibility; reminders or streaks may add pressure; a one-user problem may not represent a meaningful product opportunity.

## Open questions
- Which friction dominates across real users: setup, daily tracking, planning or recovery?
- What existing Notion features do users already rely on?
- Do users want an in-product guided flow, a template or simply better defaults?
- What does meaningful consistency look like without creating guilt?

## Release approach
1. Conducted five informal conversations; all five agreed with the broad problem theme.
2. Next, inspect current Notion capabilities and observe how users actually set up and update their trackers.
3. Prototype guided setup and daily check-in.
4. Test the prototype with five users; revise based on observed task completion and confusion.
5. Pilot only after privacy, accessibility and feasibility review.
