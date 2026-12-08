---
name: merge-project-branch
description: 'Before a project branch merges into the default branch, lists every pull request merged into it (stacks included), every issue those pull requests close, and writes the final pull request whose body closes each of them, so GitHub closes the issues when the code reaches the default branch. Use when the owner says "merge project branch X", "close project X", "wrap up the project branch", "why are these issues still open", or before opening a pull request from a project branch to the default branch.'
---
# merge-project-branch

GitHub closes an issue named by `Closes #n` only when the pull request merges into the default branch. A step merged into a project branch, or into another step of a stack, closes nothing, and GitHub records no closing reference for it. The final pull request of the project branch must therefore name every issue of its steps.

## Steps

1. Read the [defaults](../../docs/workflow-defaults.md), then `docs/workflow.md` of the current repository when it exists; a value there replaces the default ([contract](../../docs/workflow-data.md)). Resolve the project branch from the owner's words or the current branch, and the default branch of the repository ([command](../../references/pull-requests.md#find-the-default-branch)).
2. List every pull request merged into the project branch, breadth first: those whose base is the project branch, then those whose base is the head branch of one already found ([command](../../references/pull-requests.md#list-the-pull-requests-merged-into-a-branch)). Keep number, title, head, base and body.
3. Read the closing references of each body ([command](../../references/pull-requests.md#read-the-closing-references-of-a-body)): `close`, `closes`, `closed`, `fix`, `fixes`, `fixed`, `resolve`, `resolves`, `resolved`, followed by `#n` or `owner/repo#n`. A keyword inside a code block does not count.
4. For each issue, read its state, its Status in the project and its milestone ([command](../../references/issues.md#read-an-issue)). An issue already closed is reported, not required.
5. List the pull requests still open into the project branch or into one of the heads found in step 2. Any open one is a stop: the owner decides whether it waits or leaves the project.
6. Report to the owner one table: issue, title, milestone, Status, the pull request that closes it. Then the open pull requests of step 5, and the issues of other repositories.
7. Write the body of the final pull request from the project branch to the default branch: `What was wrong`, `What changed` (the project in a few lines and `Merged in #a, #b, …`), `Check`, then one line `Closes #n` per open issue, grouped by milestone. Create it, or update its body when it exists ([command](../../references/pull-requests.md#create-a-pull-request), [command](../../references/pull-requests.md#edit-a-pull-request)). Its merge method follows the Release flow: a merge commit, never a squash.
8. After the owner merges it, check that every issue of the table is closed and has the role `done`; set the Status of any the project workflow missed ([command](../../references/project.md#set-status-and-size)). Report what is left.

The Hard rules of the defaults apply. The skill never closes an issue by hand before its code reaches the default branch, and never merges.
