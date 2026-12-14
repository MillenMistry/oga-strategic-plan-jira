# Flag Tasks closed without proof

Team-managed projects have no transition screens, so a "did you attach proof?" pop-up on Done isn't possible. This rule checks after the fact instead, without sending the Task back.

## Rule

```
Trigger:    Work item transitioned → To status: Done
Condition:  Work type equals Task
Condition:  Work item attachments → Don't exist
Condition:  Smart values: {{issue.comments.body}}
            does not match regular expression
            (?is).*(http|lives in|located|saved in|attached|google|sharepoint|onedrive|drive|teams).*
If / else   (only chooses who to tag)
  If:   Assignee is not empty
        → Comment: [~accountid:{{issue.assignee.accountId}}] This Task was marked Done without an
          attachment or a link to the finished work. Please attach proof of completion, or add a
          comment with a link to where it lives. Thanks!
  Else: → Same comment, tagging {{issue.reporter.accountId}} (the Workstream lead)
Action:     Edit work item fields → Labels → Values to add → needs-proof
```

## What went wrong in early versions

1. The two proof checks were placed **inside** an If / Else-if / Else block. Because exactly one branch always runs, every Task moved to Done got flagged, including ones with proof.
2. One version had the comment check set to **contains** `http` instead of **does not contain**, so only Tasks *with* links were flagged.
3. A comment like "Lives in Google Sheets…" (a location, not a URL) was flagged. Switching from `contains http` to a keyword regex fixed it.

## Notes

- Links in the **description** don't count; many descriptions already had links copied from the spreadsheet.
- Only Tasks that reach Done after the rule was turned on are checked.
