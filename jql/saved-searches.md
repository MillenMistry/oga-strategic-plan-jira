# Saved searches (JQL)

## The "My work" pattern

Every personal search starts with:

```
project = OSP AND (assignee = currentUser() OR (assignee is EMPTY AND reporter = currentUser()))
```

That shows items assigned to the viewer, plus unassigned items in Workstreams they lead (leads are the Reporter). One link in the guide shows each reader their own list.

| Search | JQL after the "My work" pattern |
|---|---|
| My open Tasks, soonest due | `AND statusCategory != Done ORDER BY duedate ASC` |
| My overdue Tasks | `AND issuetype = Task AND statusCategory != Done AND duedate < now() ORDER BY duedate ASC` |
| Due in the next 30 days | `AND issuetype = Task AND statusCategory != Done AND duedate >= now() AND duedate <= 30d ORDER BY duedate ASC` |
| My work In Progress | `AND status = "In Progress" ORDER BY updated DESC` |
| Ready to finish | `AND type = Task AND status = "In Review" ORDER BY updated ASC` |
| Needs proof | `AND labels = needs-proof ORDER BY resolved DESC` |
| Upcoming comms milestones | `AND labels = comms-milestone AND statusCategory != Done ORDER BY duedate ASC` |
| Completed this month | `AND statusCategory = Done AND resolved >= startOfMonth()` |

## Team-wide searches

| Search | JQL |
|---|---|
| Initiatives waiting for sign-off | `project = OSP AND type = Workstream AND status = "In Review" ORDER BY updated ASC` |
| All Workstreams | `project = OSP AND type = Workstream ORDER BY summary ASC` |
| Red and Yellow initiatives | `project = OSP AND type = Workstream AND Health in (Red, Yellow)` |
| Unassigned Tasks | `project = OSP AND assignee is EMPTY AND issuetype = Task` |
| One pillar's open work | `project = OSP AND labels = lead-the-industry AND statusCategory != Done` |

## Gotcha

On this site, `Category = "…"` doesn't work in JQL. Use the custom field ID: `cf[10040] = "Lead the Industry"`.
