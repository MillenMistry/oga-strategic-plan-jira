# Plan structure

## How the spreadsheet maps to Jira

| Spreadsheet | Jira | Count |
|---|---|---|
| One tab per initiative | **Workstream** work type | 19 |
| One row per milestone | **Task**, child of its Workstream | about 190 |
| Steps inside a milestone | **Sub-task** (optional) | as needed |
| Strategic priority column | **Category** and **Strategic Pillar** fields, plus a matching label | 7 pillars |
| Communication milestones (EC, Board, Annual Meeting, staff updates) | Tasks titled `Comms: …` with label `comms-milestone` | about 55 |

Each Workstream's description holds the initiative's scope, team, board liaison, KPIs and communication plan, carried over from its spreadsheet tab.

## Fields

| Field | Type | On | Purpose |
|---|---|---|---|
| Summary | text | all | Starts with a verb, e.g. "Draft 2027 advocacy calendar" |
| Assignee | user | all | The single owner. Co-owners are named in the description and Watch the item. |
| Reporter | user | all | Set to the Workstream lead, so unassigned work and reminders reach them |
| Due date / Start date | date | all | Drives the timeline, calendar and overdue searches |
| Category | single select (colored) | all | Strategic Pillar, color-coded on Board, List and Timeline |
| Strategic Pillar | single select | all | Same value as Category; used by the pillar dashboard |
| Health | single select | Workstream | Green / Yellow / Red stoplight |
| Status Note | paragraph | Workstream | 1–3 sentences: what changed, what's next, what's needed |
| Approvers | user (multi) | Workstream | Who signs off when the initiative closes |
| Labels | labels | all | Pillar label, `comms-milestone`, `needs-decision`, `needs-proof` |

## Design decisions

- **One Assignee per Task.** The spreadsheet listed co-owners; Jira allows one Assignee. The first-named owner became the Assignee, and the rest Watch the Task. This made accountability explicit.
- **Workstream lead as Reporter.** Every item's Reporter was set to its Workstream lead (instead of the admin who imported it), so "unassigned work in Workstreams I lead" is searchable and automation reminders reach the right person.
- **Category and Strategic Pillar both kept.** Category is color-coded for the Board views; Strategic Pillar is a plain select that dashboards chart reliably. An automation keeps them in sync.
- **Keys aren't in initiative order.** Workstream titles start with their plan number (e.g. "14 – …"), so people navigate by number, not key.
