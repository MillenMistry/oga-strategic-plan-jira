# Clear the flag when proof is added

## Rule

```
Trigger:    Work item commented
Condition:  Labels contains any of: needs-proof
If:         Work item attachments → Exist
            → Edit work item fields → Labels → Values to remove → needs-proof
Else if:    Smart values: {{comment.body}}
            matches regular expression
            (?is).*(http|lives in|located|saved in|attached|google|sharepoint|onedrive|drive|teams).*
            → Edit work item fields → Labels → Values to remove → needs-proof
```

## Regex notes

- `(?is)`: case-insensitive, and `.` also matches line breaks.
- `.*` on both ends: Jira's *matches* must match the whole string.
- "done" is deliberately **not** a keyword: "not done yet" would clear the flag.

## What went wrong in early versions

- The Else-if branch's Labels action was left on **Values to add**, so it re-added the label.
- Attaching a file without commenting didn't trigger the rule. Fixed by the [daily sweep](daily-proof-sweep.md).
- The keyword list was typed into a **contains** box with commas, which matches the literal phrase only.
