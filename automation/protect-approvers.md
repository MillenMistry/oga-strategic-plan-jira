# Protect Approvers

Team-managed projects have no per-field permissions: anyone who can edit an item can edit Approvers while it's visible. This guard reverts changes made by anyone other than the admins.

```
Trigger:    Field value changed → Approvers
Condition:  User condition → Initiator → is not one of → <three admins>
Action:     Edit work item fields → More options → Additional fields
            Option A (restore previous value):
            {"fields": {"customfield_10076": [{{#changelog.Approvers.from.split(",")}}{"accountId": "{{.trim()}}"}{{^last}},{{/}}{{/}}]}}
            Option B (reset to the default approver):
            {"fields": {"customfield_10076": [{"accountId": "<DEFAULT_APPROVER_ACCOUNT_ID>"}]}}
Action:     Comment: Only admins can change Approvers. Please ask an admin.
Rule details: "Allow rule trigger" OFF
```

It's a guard, not a lock: the change is visible for a moment before it's reverted.
