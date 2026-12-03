# Workflow defaults

The values every repository of the organization uses unless its `docs/workflow.md` states another ([contract](workflow-data.md)). A skill reads this file first, then the overrides of the repository. The project URL is the one value with no default.

## Project

| Key | Default |
|---|---|
| Project URL | none: read from `docs/workflow.md`, else from the project of a recent issue of the repository ([command](../references/project.md#find-the-project-of-a-repository)) |
| Auto-add | the project adds a new issue of the repository by itself within seconds; a pull request is added by an agent |

## Status

| Key | Default |
|---|---|
| Field | `Status` |

| Role | Option | Meaning | Set by |
|---|---|---|---|
| `backlog` | `Backlog` | a dependency is neither in review nor merged | on creation |
| `ready` | `Todo` | can start now: dependencies merged, or in review and stacked on | the agent, when the dependency's pull request opens |
| `in progress` | `In progress` | taken; the assignee is set | the agent that takes it |
| `in review` | `In review` | its pull request is open | the agent, when the pull request opens |
| `blocked` | `Blocked` | the latest comment says on what | the agent |
| `needs decision` | `Needs decision` | a design or a question waits for the owner's answer in the issue | the agent |
| `done` | `Done` | closed | the project workflows, or the agent |

## Size

| Key | Default |
|---|---|
| Field | `Size` |
| Options | `XS`, `S`, `M`, `L`, `XL`; `XL` is split before it starts |

## Issue kinds

The first row is the top of the hierarchy. The hierarchy can cross repositories.

| Kind | Label | Parent kind | Size |
|---|---|---|---|
| epic | `epic` | none | no |
| milestone | none | epic | no |
| step | none | milestone | yes |

A kind with Size `no` carries no Size: a status change on it sets the Status only. A kind with the label `none` is an issue with no kind label.

## Issue sections

| Key | Default |
|---|---|
| Dependencies section | `Depends on`, each dependency as `owner/repo#n`, or `#n` for the repository of the step |
| Tests section | `Tests written first` |
| Acceptance section | `Acceptance test` |
| Scope section | `Scope` |

## Labels

| Key | Default |
|---|---|
| Type labels | `enhancement`, `bug`, `documentation`, `refactor`, `test`, `chore`, `dependencies`, `github_actions` |

## Rules

| Key | Default |
|---|---|
| Rules document | `CLAUDE.md` |
| Rule delivery | a `docs:` pull request that the owner approves, or a step of the current work |

## Comments

| Key | Default |
|---|---|
| Decision comment | `Decision (owner, YYYY-MM-DD): <meaning>.` then `Effect: <change>.`, three lines at most |
| Project change comment | `Project change: Status -> <option>`, written by a session that cannot reach the project, which is a session with `CLAUDE_CODE_REMOTE=true` |

## Agents

Read by `take-step`.

| Key | Default |
|---|---|
| Orchestrator model | `opus` |
| Implementer model | `sonnet` |
| Gate command | the `ci` check of the repository |
| Brief items | location, issue, hard rules, scope, test cases, mutations, check, report |
| Mutation testing | every test is tried by mutation: break the code, see the test fail |
| Stacking | branches stack with `gh stack` |
| Codex path | none |

## Release

Read by `close-milestone`.

| Key | Default |
|---|---|
| Release flow | `develop` merges into `main` by a merge commit, never squashed; release-please reads each commit and releases from `main` |
