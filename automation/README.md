# Automation rules

All rules live in **Project settings → Automation** of the team-managed project. Account IDs are replaced with placeholders such as `<ADMIN_1_ACCOUNT_ID>`.

| Rule | Trigger | What it does |
|---|---|---|
| [Flag Tasks closed without proof](flag-tasks-closed-without-proof.md) | Task moved to Done | Comments and adds `needs-proof` if there's no attachment and no proof in comments |
| [Clear the flag when proof is added](clear-flag-when-proof-added.md) | Comment added | Removes `needs-proof` when an attachment exists or the comment points to the work |
| [Daily proof sweep](daily-proof-sweep.md) | Scheduled, daily | Removes `needs-proof` from items that now have an attachment |
| [Auto-assign new Tasks](auto-assign-new-tasks.md) | Task created | Assigns the creator when Assignee is blank |
| [Set approver on new items](set-approver-on-create.md) | Item created | Sets the default approver |
| [Change approver (admins)](change-approver.md) | Manual button | Lets admins pick a new approver from a list |
| [Protect Approvers](protect-approvers.md) | Approvers changed | Reverts changes made by non-admins |
| [Sync Strategic Pillar from Category](sync-strategic-pillar.md) | Category changed or item created | Copies Category into Strategic Pillar |

## Shared lessons

- **If / Else-if / Else is OR logic.** Exactly one branch runs. Checks that must all pass go *before* the block as plain conditions.
- **Check add vs remove.** "Edit work item fields → Labels" defaults to *Values to add*; clearing a flag needs *Values to remove*.
- **Attachments don't fire comment triggers.** Uploading a file isn't a comment, so a scheduled sweep catches attachment-only proof.
- **"contains" is a literal phrase.** `http, done, or lives in` only matches that exact text. Use *matches regular expression* for keyword lists.
- **Leave "Allow rule trigger" off** on rules that edit the field they listen to, so they can't re-trigger themselves.
