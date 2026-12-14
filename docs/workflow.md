# Workflow and approvals

## Tasks

```
To Do ──► In Progress ──(Ready to Close)──► In Review ──(Finished)──► Done
                ▲                               │
                └──────────(Make Edits)─────────┘
```

| Status | Meaning | Who moves it |
|---|---|---|
| To Do | Not started | |
| In Progress | Actively being worked | Assignee, on the day they start |
| In Review | A last self-check before Done; no approval needed | Assignee (Ready to Close, only offered from In Progress) |
| Done | Complete, with proof attached or linked | Assignee (Finished) |

**Finishing a Task** requires proof: attach the file, or add a comment with a link to (or the location of) the finished work. See the [proof-of-completion rules](../automation/flag-tasks-closed-without-proof.md).

## Workstreams

```
Open ──► In Review ──(approver signs off)──► Closed
  ▲          │
  └──(sent back with a comment)──┘
```

A Workstream goes to In Review when every Task under it is Done, its KPI page is current and its lead has written a final Status Note. The approver signs off and it closes, or sends it back to Open with a comment.

## Approvals

- The approval step on **In Review** reads its approver from the **Approvers** field.
- New items get a default approver from an automation on create.
- In a team-managed project, the Approvals panel is only visible while an item is in the approval status, and there are no per-field edit permissions. Admins change approvers with a [button rule](../automation/change-approver.md), and a [guard rule](../automation/protect-approvers.md) reverts changes made by anyone else.

## Why no Task approvals

The spreadsheet had no approval step per milestone, and adding one would have created a bottleneck. Instead, Tasks have a lightweight In Review step and a proof-of-completion check; formal sign-off happens once per initiative.
