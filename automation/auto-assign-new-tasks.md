# Auto-assign new Tasks

So every new Task shows up in someone's list.

```
Trigger:    Work item created
Condition:  Work type equals Task
Condition:  Assignee is empty
Action:     Edit work item fields → Assignee → User who triggered the event
```

## Lesson

The first version used **Copy from trigger work item** for Assignee. That copies the new Task's own (blank) Assignee onto itself, so nothing changed. The **Assignee is empty** condition keeps the rule from overwriting someone who picked an owner on create.
