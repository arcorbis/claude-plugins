---
name: read-issue
description: 'Reads a GitHub issue of the current repository with its comments, its type, its parent issues and the issues it depends on, declared or written, then states what to do, what is decided and what is open. Read-only. Use when the owner says "read #n", "what is #n", "look at issue n", "brief me on #n", or before taking, planning or asking about any issue.'
---
# read-issue

Read-only: no comment, no Status change, no file edit.

## Steps

1. Read the [defaults](../../docs/workflow-defaults.md), then `docs/workflow.md` of the current repository when it exists; a value there replaces the default ([contract](../../docs/workflow-data.md)). Resolve the project as the contract states, and say which project was used and where it came from. Stop only when no project is found. Take no value from another repository or from memory.
2. Read the issue, its type and its comments ([command](../../references/issues.md#read-an-issue)), and its declared "blocked by" dependencies ([command](../../references/issues.md#block-an-issue)). Name each issue by its repository and number: the hierarchy and the dependencies cross repositories of the same project.
3. Read its parent ([command](../../references/issues.md#read-the-parent-of-an-issue)). The answer carries `repository_url`: take the owner and the repository of the parent from it, then read the parent and its comments in that repository, then its own parent the same way, up to the top kind of the hierarchy in Issue kinds.
4. Read every issue under the dependencies section named in Issue sections, and every declared dependency, the same way. Compare the two lists as Dependencies, Check states. A dependency is written `owner/repo#n`, or `#n` for the current repository. Read its pull request in the repository of the dependency, and whether it is merged ([command](../../references/pull-requests.md#find-the-pull-requests-of-an-issue)).
5. Read the Status and Size of each issue read, from one list of the project's items, matched on repository and number ([command](../../references/project.md#read-the-items-of-the-project)).
6. Read the files and symbols the issue names, only far enough to confirm they exist.

## Brief

Answer with these sections and nothing else.

| Section | Content |
|---|---|
| What to do | Goal and scope in three lines at most |
| Decided | Each decision as recorded, with its issue and comment |
| Open or blocked | Unanswered questions, a Status with the role blocked or needs decision, a dependency not merged, a dependency written but not declared or declared but not written, a role `blocked` with no declared dependency and no outside cause in the latest comment, a type missing or different from Issue types, a Size missing on a kind that carries one |
| Dependencies | Each issue as `owner/repo#n`, its state and Status, whether it is declared, written or both, and whether its pull request is merged |
| Files named | Paths and symbols from the scope, each marked as existing or missing |
| Tests expected | The cases and literals of the tests section named in Issue sections, or the acceptance test of a parent issue |

Add each parent issue in one line, with the type, Status and Size of the issue. A contradiction between
the issue and the rules document named in the workflow values or the code is stated as open, never
resolved silently.
