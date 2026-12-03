# GitHub commands

The `gh` calls the skills of this plugin run against the current repository and its project, one topic per file. Each call is given as REST first, then as the GraphQL fallback.

| File | Sections |
|---|---|
| [`basics.md`](basics.md) | [Notes](basics.md#notes), [Rate limits](basics.md#rate-limits) |
| [`issues.md`](issues.md) | [Read an issue](issues.md#read-an-issue), [Read the parent of an issue](issues.md#read-the-parent-of-an-issue), [Comment on an issue](issues.md#comment-on-an-issue) |
| [`pull-requests.md`](pull-requests.md) | [Find the pull requests of an issue](pull-requests.md#find-the-pull-requests-of-an-issue) |
| [`project.md`](project.md) | [Find the project of a repository](project.md#find-the-project-of-a-repository), [Read the fields of the project](project.md#read-the-fields-of-the-project), [Read the items of the project](project.md#read-the-items-of-the-project), [Set status and size](project.md#set-status-and-size) |

The project URL, the field names and the option names come from the workflow defaults and the `docs/workflow.md` of the current repository ([contract](../docs/workflow-data.md)). No project, field or option id is written down: each is read when the command runs.
