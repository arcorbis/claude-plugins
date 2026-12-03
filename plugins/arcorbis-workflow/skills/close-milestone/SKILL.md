---
name: close-milestone
description: 'Closes a milestone issue, its GitHub milestones and, when it was the last, its epic, after verifying every step is closed and merged, then brings the development branch to the release branch. Use when the last step of a milestone merges, or when the owner says "close the milestone", "is M2 done", "wrap up the epic".'
---
# close-milestone

## Steps

1. Read the [defaults](../../docs/workflow-defaults.md), then `docs/workflow.md` of the current repository when it exists; a value there replaces the default ([contract](../../docs/workflow-data.md)). Read the milestone issue with [`read-issue`](../read-issue/SKILL.md).
2. List its open steps, in every repository ([command](../../references/issues.md#list-the-sub-issues-of-an-issue)). A step that is not closed stops the skill: report it and close nothing.
3. Check each point of Closes when: every pull request found by `Closes #n` is merged, in the repository of the step ([command](../../references/pull-requests.md#find-the-pull-requests-of-an-issue)); the acceptance test passed; the probe report is on the issue when the milestone reads an outside service. Stop and report any that fails.
4. Close the milestone issue with the closing line ([command](../../references/issues.md#close-an-issue)). Set its Status to the role `done` when the project workflow did not ([command](../../references/project.md#set-status-and-size)).
5. Close the GitHub milestone in each repository that holds a step of it, once it has no open issue ([command](../../references/milestones.md#close-a-github-milestone)).
6. Mark the milestone done in the milestone table of the epic and link its issue ([command](../../references/issues.md#edit-an-issue)), from the current body of the epic.
7. Close the epic when its last milestone issue closes, with one line naming its milestones, as in step 4.
8. Follow the Release flow: open the pull request that brings the development branch to the release branch, with the commits since the last tag ([command](../../references/pull-requests.md#bring-develop-into-main)). The owner merges it. A repository whose release flow is `none` skips this step.
9. Give the owner the list of closed issues and the Status of each.

The Hard rules of the defaults apply.
