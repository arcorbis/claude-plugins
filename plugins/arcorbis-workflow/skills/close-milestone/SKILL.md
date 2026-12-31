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

1. **List the issues of the epic:** the epic, its milestones, their steps and their dependencies, in every repository, as `<owner>/<repo>#<number>`.
2. **List its merged pull requests**, in every repository ([command](../../references/pull-requests.md#list-the-pull-requests-of-an-epic)): most of them only mention an issue, and do not close it. Leave out a pull request that only brings one branch into another: its files are those of the others.
3. **List their files** as `<owner>/<repo>/<path>`, each one once ([command](../../references/pull-requests.md#list-the-files-of-a-pull-request)). Take out the tests, the migrations and the translations, unless the epic is about them. Keep a deleted file: a page can still cite it.
4. **Name the pages to read.** Give the files and the issues to the command that names the stale pages. Then search the wiki for the names that the epic brought, changed or removed: a command, a setting, a host, a part. A page can speak of a thing without its file in its sources.
5. **Read them in this order:** maintenance, guide, architecture, decisions, courses. A maintenance page that is wrong breaks something. A screen, a label or a figure that the epic changed goes in the pages of `/guide`, and their steps are played again on a demonstration. For a long list, start with the pages whose last change is older than the epic, and read the part that speaks of the file. The report names the pages that were not read.
6. **Compare each page with the code that a reader meets.** A guide and a page of architecture say what runs: the version that is deployed. A course and a page of decisions follow the release branch. Correct what is no longer true, and leave the rest. A page that was already false before the epic is corrected too, when its subject is one of the epic.
7. **For the files that no page cites,** decide by folder, not by file, whether a reader needs them: a part, a command, a setting or an alert goes in the page of its subject. The report names the folders left out.
8. **Write each decision** in the page of decisions of its subject: the choice, its date, its reason, the refused options with theirs, and what it replaced. A decision is where the owner chose between options. It is in a comment "Decision (owner, …)", in the table of decisions of a body, in the reason of an issue closed as not planned, or in a closing comment. "Accepted as written" is a review, not a decision. The date is the one that the owner's sentence gives, not the date of the comment. A small choice is one line of the table of small decisions.
9. **For a technology that the project did not have before,** write its course. When it is long, create one issue for it in the repository of the wiki, and link it from the epic.
10. **For a failure that somebody met during the epic,** write its page of incident: its sign, its cause, its correction and its rule. Look for it in the issues of type bug, the reverted pull requests and the issues of the night runs. A failure caused on purpose in a rehearsal is not an incident.
11. **Correct the documentation of the repositories** too: a file of `docs/` that still names an issue of the epic as open is false once the epic closes.
12. **Check.** The check of every page passes, and no page cites a file that is gone. These two commands see the form, not the truth: only steps 5 and 6 see a sentence that is false.

The Hard rules of the defaults apply.
