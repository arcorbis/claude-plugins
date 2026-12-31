# Contract of `docs/workflow.md`

The skills of this plugin hold a workflow and no fact of a repository. Their values come in two layers.

1. The organization defaults, in [`workflow-defaults.md`](workflow-defaults.md).
2. The overrides of the repository, in its `docs/workflow.md`. Its Kind, `code` by default, selects the defaults of a repository of kind `config`.

A skill reads the defaults first, then the overrides. A value in `docs/workflow.md` replaces the default of the same key. `docs/workflow.md` is optional: a repository with no file uses the defaults, and a repository lists only what differs.

## Project

The project URL is the one value with no default. A skill resolves it in this order.

1. The key Project URL of `docs/workflow.md`.
2. The project of the issues of the repository ([command](../references/project.md#find-the-project-of-a-repository)): the organization project that a recent issue already belongs to. The skill states which project it used and that it read it from the issue.
3. When neither gives a project, the skill stops and says so.

## Format

`docs/workflow.md` is Markdown. Each section is a `##` heading with the name of a section below. A section holds a table with the columns Key and Value. The Status section holds a second table with the columns Role and Option. A repository writes only the sections and keys that differ from the defaults.

## Sections and keys

| Section | Key | Meaning | Read by |
|---|---|---|---|
| Repository | Kind | `code` or `config`. A repository of kind `config` has no tests: the defaults list the values it replaces. | every skill |
| Project | Project URL | The GitHub Project that holds the issues. The URL gives the owner, the owner type (`orgs` or `users`) and the number. | `read-issue`, `persist-decision` |
| Status | Field | Name of the single-select field that holds the state of an issue. | `read-issue`, `persist-decision` |
| Status | Role, Option | The option name of each role: `backlog`, `ready`, `in progress`, `in review`, `blocked`, `needs decision`, `done`. A role with no option has the value `none`. | `read-issue`, `persist-decision` |
| Size | Field | Name of the field that holds the scope estimate. `none` when the project has no such field. | `read-issue` |
| Size | Options | The options in order, smallest first. | `read-issue` |
| Issue kinds | one table | Kind, Label, Parent kind and Size of each kind. The first row is the top of the hierarchy. | `read-issue`, `persist-decision`, `create-issue` |
| Issue types | Types, Source, one table | The issue types of the organization, where the type of an issue comes from, and the type of each kind of issue. | `create-issue`, `read-issue`, `take-step` |
| Dependencies | Declaration, Blocked, Check | How the dependencies section becomes "blocked by" dependencies, what an issue with the role `blocked` declares, and how the two lists are compared. | `create-issue`, `plan-epic`, `read-issue`, `take-step` |
| Issue sections | Dependencies section | Heading that lists the issues a step depends on, each as `owner/repo#n`, or `#n` for the repository of the step. | `read-issue` |
| Issue sections | Tests section | Heading that lists the expected test cases of a step. | `read-issue` |
| Issue sections | Acceptance section | Heading that holds the acceptance test of a parent issue. | `read-issue` |
| Issue sections | Scope section | Heading that lists the files and symbols a step changes. | `read-issue` |
| Issue forms | Forms directory, Form, Title, Body, Repository of a kind | Where the forms are, the form and title of each kind, how the body is written, and which repository holds each kind. | `create-issue`, `plan-epic` |
| Milestones | Title, Scope, Carried by, Closing step, Epic shape | The GitHub milestone title form, the repositories that hold one, and the closing step of each milestone per epic shape. | `plan-epic` |
| Planning | WSJF, WSJF components, WSJF score, Grooming, Questions, Order, Design approval, Writes | How an epic is scored, groomed and ordered, and how the owner approves designs. | `plan-epic` |
| Project | Auto-add | Whether the project adds a new issue by itself. `none` when an agent adds each item. | `create-issue` |
| Labels | Type labels | The labels that state the kind of change. | `read-issue` |
| Rules | Rules document | Path of the document that holds the binding rules of the repository. | `read-issue`, `persist-decision` |
| Rules | Rule delivery | How a rule that outlasts an issue reaches the rules document or the document it governs. | `persist-decision` |
| Comments | Decision comment | The format of the comment that records a decision. | `persist-decision` |
| Comments | Project change comment | The comment a session writes when it cannot reach the project, and the signal that tells it so. | `persist-decision` |
| Agents | Orchestrator model, Implementer model | Aliases of the models of the planning session and of the subagents. | `take-step` |
| Agents | Gate command | The command that must pass before a change is done. | `take-step` |
| Agents | Brief items | The items of the brief an implementer receives. | `take-step` |
| Agents | Mutation testing | Whether and how a test is tried by mutation. | `take-step` |
| Agents | Codex path | Optional. The document that describes how Codex implements a labelled step, and the label. `none` without Codex. | `take-step` |
| Agents | Implementer limits, Report items, Review list | The limits of the implementer, the items of its report and the review list of the orchestrator. | `take-step` |
| Step delivery | Start, Approved design, Stack, First branch, Next branches, Branch name, Direct push, Commit, Push, Pull request body, Pull request fields, Status, Merge, Heavy runs, Scheduled jobs | How a step goes from the role `ready` to a pull request, and who merges. | `take-step` |
| Shell scripts | Header, Sections, Functions, Reason, Main part, Lines, Existing script | How a shell script is written, so that a person understands it on a first read. | `take-step` |
| Hard rules | one list | What a skill never does. A repository can add to the list, not remove from it. | every skill |
| Milestone closing | Closes when, Closing line, Closes, Epic, Milestone table | When and how a milestone and an epic close. | `close-milestone` |
| Milestone closing | Documentation | The skill that reads the wiki before a work, the skill that writes a page of it, and the commands that name the stale pages, write one and check them all. `none` when the project has no wiki. | `close-milestone`, `plan-epic`, `take-step` |
| Release | Release flow | How a closed milestone reaches a release: the branches, the merge method and the release tool. | `close-milestone` |

The sections Agents, Step delivery, Shell scripts, Milestone closing and Release are read by `take-step` and `close-milestone`. `read-issue` and `persist-decision` do not read them.

## Roles of the Status

`read-issue` reports the roles `blocked` and `needs decision` as open points. `persist-decision` moves an issue to the role `ready` when the decision unblocks it, and to the role `needs decision` when the decision leaves a question to the owner. Any other decision changes no Status.

## Example

An invented `docs/workflow.md` of a repository `example-org/example-app`. It states the project and the three values that differ from the defaults. Every other value is the default.

```markdown
# Workflow

## Project

| Key | Value |
|---|---|
| Project URL | https://github.com/orgs/example-org/projects/7 |

## Size

| Key | Value |
|---|---|
| Options | S, M, L |

## Rules

| Key | Value |
|---|---|
| Rules document | docs/rules.md |

## Agents

| Key | Value |
|---|---|
| Gate command | make check |
```
