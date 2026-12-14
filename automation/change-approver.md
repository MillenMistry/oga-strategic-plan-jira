# Change approver (admins only)

In a team-managed project the Approvals panel only appears while an item is in its approval status, so admins need another way to change approvers. This is a button on every item.

```
Trigger:    Manual trigger from work item
            Input: approver (Dropdown: Admin 1, Admin 2, Admin 3; required)
Condition:  User condition → Initiator → is one of → <three admins>
If:         {{userInputs.approver}} equals Admin 1
            → Edit work item fields → More options:
              {"fields": {"customfield_10076": [{"accountId": "<ADMIN_1_ACCOUNT_ID>"}]}}
Else if:    {{userInputs.approver}} equals Admin 2  → same, <ADMIN_2_ACCOUNT_ID>
Else if:    {{userInputs.approver}} equals Admin 3  → same, <ADMIN_3_ACCOUNT_ID>
Action:     Comment: Approver changed to {{userInputs.approver}} by {{initiator.displayName}}.
```

Use: open the item → ⚡ → **Change approver** → pick a name → Run.
