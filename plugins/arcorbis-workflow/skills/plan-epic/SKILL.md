---
name: plan-epic
description: 'Plans an epic on GitHub from the owner''s answers: the epic, its milestone issues, the GitHub milestones and every step, designed before work starts, each with its Status, Size, labels and parents, across the repositories of the project. Use when the owner says "plan an epic", "new epic", "break this down into milestones and steps", "create the issues for this", or describes an outcome that needs several steps.'
---
# plan-epic

## Steps

1. Read the [defaults](../../docs/workflow-defaults.md), then `docs/workflow.md` of the current repository when it exists; a value there replaces the default ([contract](../../docs/workflow-data.md)). Resolve the project as the contract states and say which one was used. Stop only when no project is found.
2. Ask the owner and challenge the answers first: outcome, boundaries, what exists, risks, what an outside service reads, which repository holds each kind of issue, the short name of the epic. Record each answer with [`persist-decision`](../persist-decision/SKILL.md) once the epic exists.
3. When the repository uses WSJF, ask the value and the dependencies of the epic and the scores of the WSJF components, each with its reason. Challenge a score its reason does not carry, then compute the score. It goes in the body of the epic and in its project field.
4. Choose the shape (Milestones, Epic shape): the last milestone and the closing step of each milestone.
5. Groom ahead. Design every milestone and every step before any issue exists: goal, scope table, tests written first, mutations, done when, depends on. A step of size XL is split first. Order the steps so that those which need no owner decision come first and a step that needs one comes after them. It carries the role `needs decision` (Planning, Order). A question goes to the epic first, never to a step. Show the whole design to the owner. The owner may approve several step designs in one comment on the epic.
6. Open the state file for the epic, outside the repository, for example in the session scratch directory. Before each write, read it: a write recorded there is not repeated. After each write, record what was created, with its number and `id`. A run that stops resumes from the state file. A run never repeats a write to count or check it.
7. Create the epic with [`create-issue`](../create-issue/SKILL.md). Its number prefixes every milestone title.
8. For each milestone, in order: create its GitHub milestone in each repository that holds a step of it, with the same title ([command](../../references/milestones.md#create-a-github-milestone)), then its milestone issue with `create-issue`.
9. Create each step with `create-issue` in its repository: the title is the commit title, the body carries the designed sections and "Depends on", and the closing step comes last in each milestone.
10. Write the steps of each milestone into the table of its milestone issue ([command](../../references/issues.md#edit-an-issue)).
11. Spend the fewest API calls ([rules](../../references/basics.md#rate-limits)): read the fields of the project once and list its items once, after the issues exist; one call for the Status and Size of an item. On a rate limit, stop and do not retry in a loop.
12. Read the epic back with its sub-issues and theirs ([command](../../references/issues.md#list-the-sub-issues-of-an-issue)). Give the owner the table of `owner/repo#n`, titles, Status and Size, and name any item missing from a view.
13. When the owner approves designs in one comment on the epic, record the approval on each step that comment names, as Planning, Design approval states ([command](../../references/issues.md#comment-on-an-issue)), and set the Status the role gives.
