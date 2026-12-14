# Sync Strategic Pillar from Category

Category is a colored select used on boards; Strategic Pillar is a plain select that dashboards chart. This keeps them identical.

```
Trigger:    Field value changed → Category   (plus a second trigger: Work item created)
Condition:  Category is not empty
Action:     Edit work item fields → Strategic Pillar → {{issue.Category.value}}
```

The existing ~205 items were backfilled once, and a search confirmed every item's Strategic Pillar matches its Category.
