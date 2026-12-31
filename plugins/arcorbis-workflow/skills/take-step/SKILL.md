---
name: take-step
description: 'Takes a ready step issue through to an open pull request, orchestrating an implementer subagent, review, the gate, commit, push and project fields. Use when the owner says "take #n", "do #n", "implement step n", "start the next step", or "work on the ready issue".'
---
# take-step

No comment announces taking a step or opening a pull request.

## Steps

1. Read the [defaults](../../docs/workflow-defaults.md), then `docs/workflow.md` of the current repository when it exists; a value there replaces the default ([contract](../../docs/workflow-data.md)). Read the step with [`read-issue`](../read-issue/SKILL.md). Stop and tell the owner what is missing when the step is not at the role `ready`, has an open question, is of size `XL`, or has no approved design (Step delivery, Approved design). A design is written when the epic is planned: this skill does not write it. When the key Documentation names a wiki and this session does not know the part that the step changes, read its pages, and put what serves the step in the brief.
2. Assign the agent ([command](../../references/issues.md#assign-an-issue)). Set the type when it is missing or differs from Issue types ([command](../../references/issues.md#set-the-type-of-an-issue)). Declare as "blocked by" each dependency of the section that is not declared yet ([command](../../references/issues.md#block-an-issue)). When the scope differs from the Size, or the Size is missing, set the Size and write one comment that names the finding.
3. Set the Status to the role `in progress` ([command](../../references/project.md#set-status-and-size)). When another issue stops the step, declare it as "blocked by" and set the role `blocked` instead; a cause outside the issues is named in one comment (Dependencies, Blocked). Check `git config --get user.email` against the rules document and set the agent identity when it differs.
4. Create the branch as Step delivery states: the first step of a milestone starts the stack from `origin/develop`, the next steps use `gh stack add` (see the `gh-stack` skill). In a repository without pull requests, work on `develop` and commit there.
5. Write the brief for the implementer subagent, with the model of Agents, every item of Brief items. It lists every mutation of the issue, and the rules of Shell scripts when the step writes or changes one. The implementer writes the tests first, then the change, then tries each mutation.
6. Read the whole diff, not the report. Check each item of the Review list, fix what it finds, and name each fix of the orchestrator in the commit message. Check that the mutation table of the report holds every mutation of the issue, each with its outcome.
7. Before a heavy run, follow Heavy runs. Run the gate until it is green, once at the end and not after each edit.
8. Stage explicit paths, never `git add -A`. Write the commit message to a file as Step delivery, Commit states, then `git commit -F "$MESSAGE_FILE"`.
9. Batch the pushes: when several steps of the stack are committed, push and submit them at once with the command of Push. Then set the body of each pull request to the sections of Pull request body, and its type label and milestone ([command](../../references/pull-requests.md#edit-a-pull-request), [command](../../references/pull-requests.md#label-a-pull-request)). In a repository without pull requests, push `develop`.
10. Add each pull request to the project ([command](../../references/project.md#add-an-item-to-the-project)) and set the Status of the pull request and of its step to the role `in review` ([command](../../references/project.md#set-status-and-size)). Set to the role `ready` the next step of the milestone whose dependencies are now merged or in review.
11. Read the CI run with `gh run list`.
12. Merge only as Merge states. After the merge, check that each step closed and has the role `done` ([command](../../references/pull-requests.md#find-the-pull-requests-of-an-issue)). Close by hand ([command](../../references/issues.md#close-an-issue)) only a step that did not close. Open again a step closed before its `Done when` is met ([command](../../references/issues.md#edit-an-issue)).
13. When it was the last step of the milestone, continue with [`close-milestone`](../close-milestone/SKILL.md).

Notes on the stack: see Stack notes in the defaults. The Hard rules apply to every step.
