# Reporting

## Health stoplight (Workstreams)

Each initiative lead sets **Health** and writes a **Status Note** at least monthly.

| Health | Rule of thumb |
|---|---|
| Green | On track |
| Yellow | Up to 30 days late, waiting on something that's late, or no update in two weeks |
| Red | More than 30 days late, blocked, or needs a leadership decision (add the `needs-decision` label) |

The **Stoplight dashboard** shows every Workstream's Health and Status Note in one place, so leadership reviews status there instead of in a meeting.

## Pillar progress

The **Pillar Progress dashboard** shows, for each of the 7 Strategic Pillars, how many milestones are done versus open, plus an overall percentage.

Built with native gadgets only (no add-ons):

- **Overall:** a pie chart of all Tasks by Status.
- **Per pillar:** one pie chart per pillar filter (`project = OSP AND issuetype = Task AND "Strategic Pillar" = "<pillar>"`).
- **One-glance grid:** a Two Dimensional Filter Statistics gadget, Status × Strategic Pillar, with totals.

**Note:** the new Jira dashboards read from a data store that refreshes on a delay, so charts can lag a few hours behind edits. Searches are always current.

## KPI pages

Each Workstream links to a Confluence KPI Tracker page with Current value, Status (On track / At risk / Off track), Last updated and Notes for each KPI. Leads update it monthly.
