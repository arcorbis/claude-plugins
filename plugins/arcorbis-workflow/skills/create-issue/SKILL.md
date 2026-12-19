---
name: create-issue
description: 'Creates one GitHub issue of a repository, an epic, a milestone issue, a step or a bug, from the fields of its form, with its type, labels, milestone, assignee, parent issue, "blocked by" dependencies, Status and Size. Use when the owner says "create an issue", "open a step", "file a bug", or when plan-epic needs an issue.'
---
# create-issue

## Steps

1. Read the [defaults](../../docs/workflow-defaults.md), then `docs/workflow.md` of the current repository when it exists; a value there replaces the default ([contract](../../docs/workflow-data.md)). Resolve the project as the contract states and say which one was used. Stop only when no project is found.
2. Choose the repository `REPO` that holds the kind (Issue forms, Repository of a kind). Take the form of the kind from the forms directory of that repository. The API does not render it. Take the type from the form and the title as Issue types states.
3. Write the body to a file as Issue forms, Body states: one `### Label` heading per field of the form, in its order, with the field's content. Follow each field's description and default value. Keep the body short for a human reader and complete for an agent with no context.
4. Create the issue with the title the form gives, its type, the label of its kind from Issue kinds, a type label from Labels, its GitHub milestone number in `REPO` (Milestones, Carried by), and the agent as assignee only when the issue is taken at once ([command](../../references/issues.md#create-an-issue)). Keep the `number` and the `id` returned.
5. Attach it as a sub-issue of its parent, the kind that Issue kinds gives. The parent can belong to another repository: the call goes to the repository of the parent and takes the `id` of the child ([command](../../references/issues.md#add-a-sub-issue)).
6. Declare each issue of the dependencies section named in Issue sections as "blocked by", as Dependencies, Declaration states ([command](../../references/issues.md#block-an-issue)). A dependency that does not exist yet is declared once it exists: `plan-epic` declares those of the issues it plans.
7. Set its Status and Size on the project in one call ([command](../../references/project.md#set-status-and-size)), by the table of Planning: every kind with Size `yes` in Issue kinds gets one. When the project does not add issues by itself (Auto-add), add the item first ([command](../../references/project.md#add-an-item-to-the-project)); otherwise the item appears within seconds and its id is read from the list of items. For an epic that uses WSJF, set the field too ([command](../../references/project.md#set-the-wsjf-of-an-epic)).
8. Give back `owner/repo#n`, the `id`, the type, the declared dependencies and the URL.
