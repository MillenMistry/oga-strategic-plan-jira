# Strategic Plan in Jira: from spreadsheet to execution system

**Organization:** Oregon Golf Association (OGA)
**Timeframe:** Fall 2026
**Role:** Project lead: design, configuration, automation, documentation and staff training
**Tools:** Jira Cloud (team-managed business project), Jira Automation, JQL, Confluence, Loom

> This repository documents how the project was designed and built. It holds no live data: staff names, account IDs and initiative details have been removed or replaced with placeholders.

## The problem

OGA's 2026–2030 Strategic Plan lived in one large Excel workbook, with a tab per initiative and a row per milestone. That meant:

- version copies emailed around, with no single source of truth
- co-owners and unclear accountability for each milestone
- status updates collected by hand for every Executive Committee and Board report
- no way to see, at a glance, which initiatives were on track

## What was built

| Area | What it does |
|---|---|
| [Plan structure](docs/structure.md) | 19 initiatives as **Workstreams**, about 190 milestones as **Tasks** (one owner, one due date each), optional sub-tasks. Every item is tagged to one of 7 **Strategic Pillars**. |
| [Workflow and approvals](docs/workflow.md) | Tasks: To Do → In Progress → In Review → Done, with no approval needed. Workstreams: Open → In Review → Closed, with a single leadership sign-off. |
| [Health stoplight](docs/reporting.md) | Each Workstream carries a Green/Yellow/Red **Health** field and a short **Status Note**, reviewed on one leadership dashboard. |
| [Pillar progress](docs/reporting.md) | A dashboard showing how much of each pillar's work is done. |
| ["My work" searches](jql/saved-searches.md) | One-click searches that show each person only their own work (overdue, due in 30 days, ready to close, needs proof). |
| [Automations](automation/) | Proof-of-completion check, automatic flag clearing, auto-assign on create, default approver, admin-only approver changes, pillar field sync. |
| [Rollout](docs/rollout.md) | A Confluence how-to guide, a 5-minute overview video and a 17-minute full walkthrough. |

## Results

- The plan moved from a spreadsheet to a shared system that staff update every day.
- Every milestone has one owner and a due date. Nothing is co-owned by default.
- Leadership reviews initiative health on a dashboard instead of in a status meeting.
- Staff adopted it within days of launch, and the automations needed only light tuning after real use.

## Lessons learned

1. **Structure beats features.** Most of the value came from deciding what a Workstream, a Task and an owner mean, not from the tool itself.
2. **Make the right thing the easy thing.** Personal views and gentle automations changed habits more than reminders did.
3. **Test with real users.** Opening the guide on a colleague's laptop showed that the searches needed to be personal, not team-wide.
4. **Expect to iterate on automations.** The proof-of-completion rules took several rounds of testing (OR-vs-AND branching, add-vs-remove label actions, comment-only triggers, keyword matching) before they behaved as intended.

## Repository layout

```
docs/
  structure.md      work types, fields and how the plan maps to Jira
  workflow.md       statuses, transitions and approvals
  reporting.md      Health stoplight, pillar progress, dashboards
  rollout.md        guide, training videos, adoption
automation/
  README.md         index of all rules
  *.md              one file per rule: trigger, conditions, actions, lessons
jql/
  saved-searches.md the "My work" searches and admin queries
```
