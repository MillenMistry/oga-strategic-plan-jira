# Daily proof sweep

Catches Tasks where someone attached a file but didn't comment.

```
Trigger:    Scheduled, daily (6:00 am)
            Run a JQL search and execute actions for each work item:
            project = OSP AND labels = needs-proof AND attachments IS NOT EMPTY
Action:     Edit work item fields → Labels → Values to remove → needs-proof
```

Saved filter for follow-up: `project = OSP AND labels = needs-proof ORDER BY resolved DESC`
