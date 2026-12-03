# Contract of `docs/workflow.md`

The skills of this plugin hold a workflow and no fact of a repository. A repository provides its facts in `docs/workflow.md`. A skill reads the file first. When the file or a section is missing, the skill stops and names it. A value is never taken from another repository, from memory or from a default.

## Format

`docs/workflow.md` is Markdown. Each group below is a `##` section with the exact name given here. A section holds a table with the columns Key and Value, unless the section says otherwise. A key a repository does not use is written with the value `none`.

## Sections

### Project

| Key | Meaning | Example | Read by |
|---|---|---|---|
| Project URL | The GitHub Project that holds the issues. The URL gives the owner, the owner type (`orgs` or `users`) and the number. | `https://github.com/orgs/example-org/projects/7` | `read-issue`, `persist-decision` |

### Status

| Key | Meaning | Example | Read by |
|---|---|---|---|
| Field | Name of the single-select field that holds the state of an issue. | `Status` | `read-issue`, `persist-decision` |

Below the table, a second table maps each role to the name of an option. The roles are `backlog`, `ready`, `in progress`, `in review`, `blocked`, `needs decision` and `done`. A role with no option has the value `none`.

| Role | Option | Meaning | Example set by |
|---|---|---|---|
| `backlog` | `Backlog` | a dependency is neither in review nor merged | on creation |
| `ready` | `Todo` | can start now | the agent |
| `in progress` | `In progress` | taken | the agent that takes it |
| `in review` | `In review` | its pull request is open | the agent |
| `blocked` | `Blocked` | the latest comment says on what | the agent |
| `needs decision` | `Needs decision` | a design or a question waits for the owner | the agent |
| `done` | `Done` | closed | the project workflows |

`read-issue` reports the roles `blocked` and `needs decision` as open points. `persist-decision` moves an issue to the role `ready` when the decision unblocks it, and to the role `needs decision` when the decision leaves a question to the owner. Any other decision changes no Status.

### Size

| Key | Meaning | Example | Read by |
|---|---|---|---|
| Field | Name of the single-select field that holds the scope estimate. `none` when the project has no such field. | `Size` | `read-issue` |
| Options | The options in order, smallest first. | `XS, S, M, L, XL` | `read-issue` |

### Issue kinds

A table with the columns Kind, Label, Parent kind and Size. The first row is the top of the hierarchy. `read-issue` follows the parent links up to that row.

| Kind | Label | Parent kind | Size |
|---|---|---|---|
| epic | `epic` | none | no |
| milestone | `milestone` | epic | no |
| step | none | milestone | yes |

A kind with Size `no` carries no Size: a status change on it sets the Status only. A kind with the label `none` is any issue that has no kind label.

### Issue sections

The headings of an issue body that the skills read.

| Key | Meaning | Example | Read by |
|---|---|---|---|
| Dependencies section | Heading that lists the issues a step depends on, each as `owner/repo#n`, or `#n` for the repository of the step. | `Depends on` | `read-issue` |
| Tests section | Heading that lists the expected test cases of a step. | `Tests written first` | `read-issue` |
| Acceptance section | Heading that holds the acceptance test of a parent issue. | `Acceptance test` | `read-issue` |
| Scope section | Heading that lists the files and symbols a step changes. | `Scope` | `read-issue` |

### Labels

| Key | Meaning | Example | Read by |
|---|---|---|---|
| Type labels | The labels that state the kind of change. | `enhancement, bug, documentation, chore` | `read-issue` |

### Rules

| Key | Meaning | Example | Read by |
|---|---|---|---|
| Rules document | Path of the document that holds the binding rules of the repository. | `CLAUDE.md` | `read-issue`, `persist-decision` |
| Rule delivery | How a rule that outlasts an issue reaches the rules document or the document it governs. | `a docs: pull request that the owner approves` | `persist-decision` |

### Comments

| Key | Meaning | Example | Read by |
|---|---|---|---|
| Decision comment | The format of the comment that records a decision. | `Decision (owner, YYYY-MM-DD): <meaning>.` then `Effect: <change>.` | `persist-decision` |
| Project change comment | The comment a session writes when it cannot reach the project, and the signal that tells it so. | `Project change: Status -> In review`, when `CLAUDE_CODE_REMOTE=true` | `persist-decision` |

### Agents

Read by `take-step`, a later skill of this plugin. `read-issue` and `persist-decision` do not read it.

| Key | Meaning | Example | Read by |
|---|---|---|---|
| Orchestrator model | Alias of the model of the session that plans and reviews. | `opus` | `take-step` |
| Implementer model | Alias of the model of the subagents that write the change. | `sonnet` | `take-step` |
| Gate command | The command that must pass before a change is done. | `make check` | `take-step` |
| Brief items | The items of the brief an implementer receives, one per line. | `Location`, `Issue`, `Scope`, `Test cases`, `Mutations`, `Check`, `Report` | `take-step` |
| Codex path | Optional. The document that describes how Codex implements a labelled step, and the label. `none` without Codex. | `AGENTS.md`, label `codex` | `take-step` |

### Release

Read by `close-milestone`, a later skill of this plugin. `read-issue` and `persist-decision` do not read it.

| Key | Meaning | Example | Read by |
|---|---|---|---|
| Release flow | How a closed milestone reaches a release: the branches, the merge method and the release tool. | `develop merges into main by a merge commit, then release-please opens the release pull request` | `close-milestone` |

## Example

An invented `docs/workflow.md` of a repository `example-org/example-app`.

```markdown
# Workflow

## Project

| Key | Value |
|---|---|
| Project URL | https://github.com/orgs/example-org/projects/7 |

## Status

| Key | Value |
|---|---|
| Field | Status |

| Role | Option |
|---|---|
| backlog | Backlog |
| ready | Todo |
| in progress | In progress |
| in review | In review |
| blocked | Blocked |
| needs decision | Needs decision |
| done | Done |

## Size

| Key | Value |
|---|---|
| Field | Size |
| Options | XS, S, M, L, XL |

## Issue kinds

| Kind | Label | Parent kind | Size |
|---|---|---|---|
| epic | epic | none | no |
| milestone | milestone | epic | no |
| step | none | milestone | yes |

## Issue sections

| Key | Value |
|---|---|
| Dependencies section | Depends on |
| Tests section | Tests written first |
| Acceptance section | Acceptance test |
| Scope section | Scope |

## Labels

| Key | Value |
|---|---|
| Type labels | enhancement, bug, documentation, chore |

## Rules

| Key | Value |
|---|---|
| Rules document | CLAUDE.md |
| Rule delivery | a docs: pull request that the owner approves |

## Comments

| Key | Value |
|---|---|
| Decision comment | Decision (owner, YYYY-MM-DD): <meaning>. Effect: <change>. |
| Project change comment | Project change: Status -> In review, when CLAUDE_CODE_REMOTE=true |

## Agents

| Key | Value |
|---|---|
| Orchestrator model | opus |
| Implementer model | sonnet |
| Gate command | make check |
| Brief items | Location, Issue, Scope, Test cases, Mutations, Check, Report |
| Codex path | none |

## Release

| Key | Value |
|---|---|
| Release flow | develop merges into main by a merge commit, then release-please opens the release pull request |
```
