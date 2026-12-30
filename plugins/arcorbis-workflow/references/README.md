# GitHub commands

The `gh` calls the skills of this plugin run against the current repository and its project, one topic per file. Each call is given as REST first, then as the GraphQL fallback when one is given.

| File | Sections |
|---|---|
| [`basics.md`](basics.md) | [Notes](basics.md#notes), [Rate limits](basics.md#rate-limits) |
| [`issues.md`](issues.md) | [Read an issue](issues.md#read-an-issue), [Read the parent of an issue](issues.md#read-the-parent-of-an-issue), [List the sub-issues of an issue](issues.md#list-the-sub-issues-of-an-issue), [Create an issue](issues.md#create-an-issue), [Edit an issue](issues.md#edit-an-issue), [Set the type of an issue](issues.md#set-the-type-of-an-issue), [Assign an issue](issues.md#assign-an-issue), [Add a sub-issue](issues.md#add-a-sub-issue), [Block an issue](issues.md#block-an-issue), [Comment on an issue](issues.md#comment-on-an-issue), [Close an issue](issues.md#close-an-issue) |
| [`milestones.md`](milestones.md) | [Find a GitHub milestone](milestones.md#find-a-github-milestone), [Create a GitHub milestone](milestones.md#create-a-github-milestone), [Close a GitHub milestone](milestones.md#close-a-github-milestone) |
| [`pull-requests.md`](pull-requests.md) | [Find the pull requests of an issue](pull-requests.md#find-the-pull-requests-of-an-issue), [Create a pull request](pull-requests.md#create-a-pull-request), [Label a pull request](pull-requests.md#label-a-pull-request), [Edit a pull request](pull-requests.md#edit-a-pull-request), [List the files of a pull request](pull-requests.md#list-the-files-of-a-pull-request), [Bring develop into main](pull-requests.md#bring-develop-into-main), [Read the CI run](pull-requests.md#read-the-ci-run) |
| [`project.md`](project.md) | [Find the project of a repository](project.md#find-the-project-of-a-repository), [Read the fields of the project](project.md#read-the-fields-of-the-project), [Read the items of the project](project.md#read-the-items-of-the-project), [Add an item to the project](project.md#add-an-item-to-the-project), [Set status and size](project.md#set-status-and-size), [Set the WSJF of an epic](project.md#set-the-wsjf-of-an-epic) |

The project URL, the field names and the option names come from the workflow defaults and the `docs/workflow.md` of the current repository ([contract](../docs/workflow-data.md)). No project, field or option id is written down: each is read when the command runs.
