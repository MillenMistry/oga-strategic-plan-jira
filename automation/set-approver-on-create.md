# Set approver on new items

```
Trigger:    Work item created
Condition:  Work type equals Workstream (and Task, if Tasks use approvals)
Action:     Edit work item fields → More options → Additional fields:
            {"fields": {"customfield_10076": [{"accountId": "<DEFAULT_APPROVER_ACCOUNT_ID>"}]}}
```

`customfield_10076` is the Approvers field. It only runs on create, so later changes by admins aren't overwritten.
