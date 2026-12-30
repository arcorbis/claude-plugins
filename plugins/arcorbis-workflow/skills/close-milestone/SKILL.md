---
name: close-milestone
description: 'Closes a milestone issue, its GitHub milestones and, when it was the last, its epic, after verifying every step is closed and merged, brings the documentation up to date, then brings the development branch to the release branch. Use when the last step of a milestone merges, or when the owner says "close the milestone", "is M2 done", "wrap up the epic".'
---
# close-milestone

## Steps

1. Read the [defaults](../../docs/workflow-defaults.md), then `docs/workflow.md` of the current repository when it exists; a value there replaces the default ([contract](../../docs/workflow-data.md)). Read the milestone issue with [`read-issue`](../read-issue/SKILL.md).
2. List its open steps, in every repository ([command](../../references/issues.md#list-the-sub-issues-of-an-issue)). A step that is not closed stops the skill: report it and close nothing.
3. Check each point of Closes when: every pull request found by `Closes #n` is merged, in the repository of the step ([command](../../references/pull-requests.md#find-the-pull-requests-of-an-issue)); the acceptance test passed; the probe report is on the issue when the milestone reads an outside service. Stop and report any that fails.
4. Close the milestone issue with the closing line ([command](../../references/issues.md#close-an-issue)). Set its Status to the role `done` when the project workflow did not ([command](../../references/project.md#set-status-and-size)).
5. Close the GitHub milestone in each repository that holds a step of it, once it has no open issue ([command](../../references/milestones.md#close-a-github-milestone)).
6. Mark the milestone done in the milestone table of the epic and link its issue ([command](../../references/issues.md#edit-an-issue)), from the current body of the epic.
7. When it was the last milestone of the epic, bring the documentation up to date, as the section Documentation below states. The epic stays open until its check passes. A repository whose key Documentation is `none` skips this step.
8. Close the epic when its last milestone issue closes, with one line naming its milestones and a link to each page that changed, as in step 4.
9. Follow the Release flow: open the pull request that brings the development branch to the release branch, with the commits since the last tag ([command](../../references/pull-requests.md#bring-develop-into-main)). The owner merges it. A repository whose release flow is `none` skips this step.
10. Give the owner the list of closed issues, the Status of each, and the pages that changed.

## Documentation

The key Documentation of the defaults names the skill that writes a page and the commands of the wiki.

1. List the files that the merged pull requests of the epic changed, in every repository, as `<owner>/<repo>/<path>` ([command](../../references/pull-requests.md#list-the-files-of-a-pull-request)). Add each issue of the epic as `<owner>/<repo>#<number>`.
2. Give the list to the command that names the stale pages. It prints the pages to read again, then the files that no page cites.
3. Read each of these pages beside the new code. Correct what is no longer true, and leave the rest. A page that still says the truth stays as it is.
4. For each file that no page cites, decide whether a reader needs it: a part, a command, a setting or an alert goes in the page of its subject. A file that no reader needs is left out, and the report says so.
5. Write each decision of the epic in the page of decisions of its subject, from the comments "Decision (owner, …)" of its issues: the choice, its date, its reason, the refused options with theirs, and what it replaced.
6. For a technology that the project did not have before, write its course, or create one issue for it when the course is long.
7. For a failure that somebody met during the epic, write its page of incident: its sign, its cause, its correction and its rule.
8. Run the check of every page. It must pass before the epic closes.

The Hard rules of the defaults apply.
