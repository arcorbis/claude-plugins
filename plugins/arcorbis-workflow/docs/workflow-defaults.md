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
| bug | `bug` | milestone, when the bug belongs to one | yes |

A kind with Size `no` carries no Size: a status change on it sets the Status only. A kind with the label `none` is an issue with no kind label.

## Issue forms

The forms are the source of every issue format. A repository holds them under `.github/ISSUE_TEMPLATE/`. The API does not render a form: the skill reads the form file and writes the body from it.

| Kind | Form | Title |
|---|---|---|
| epic | `epic.yml` | `<Name>: <outcome>` |
| milestone | `milestone.yml` | `<Name> #<epic> Mn — <goal>` |
| step | `step.yml` | the commit title, `type(scope): subject` |
| bug | `bug.yml` | the commit title of the fix, `fix(scope): subject` |

| Key | Default |
|---|---|
| Forms directory | `.github/ISSUE_TEMPLATE/` of the repository that holds the issue |
| Body | one `### Label` heading per field of the form, in its order, with the field's content and without the form's intro; goal, scope and tests first; the rest folded in `<details><summary>Context for an agent</summary>` under the form's own context heading |
| Repository of a kind | any repository of the project: an epic and its milestone issues can live in one repository and the steps in others |

## Milestones

| Key | Default |
|---|---|
| Title | `<Name> #<epic> Mn — <goal>`, `<Name>` the short name of the epic, `<epic>` its issue number, `n` counted from 0 |
| Scope | a GitHub milestone belongs to one repository: it is created in each repository that holds a step of the milestone, with the same title |
| Carried by | the milestone issue and each step, in the repository that holds the issue |
| Closing step | the last step of each milestone, per the epic shape below |

| Epic shape | Last milestone | Closing step of each milestone |
|---|---|---|
| With code | `<Name> #<epic> Mn — End-to-end verification`: the whole flow, first over fakes, then against the real services | the acceptance test of the milestone, plus the owner's probe when the milestone reads an outside service |
| Documentation only | none | the link check in the first milestone, then a "Done when" that requires the check green |

## Planning

| Key | Default |
|---|---|
| WSJF | used: the field `WSJF` of the project holds the score of an epic; `none` when the repository does not rank its epics |
| WSJF components | business value, time criticality, risk reduction or opportunity, job size; each scored 1, 2, 3 or 5 with one sentence of reason |
| WSJF score | (business value + time criticality + risk reduction or opportunity) ÷ job size, to two decimals, a dot as the decimal mark |
| Grooming | every milestone and every step is designed before the first stack starts: goal, scope table, tests written first, mutations, done when, depends on |
| Questions | a question goes to the epic first, never to a step |
| Order | a step that needs an owner decision is ordered after the steps that do not, and carries the role `needs decision`, so that whole milestones run as stacks while the owner is away |
| Design approval | the owner may approve several step designs in one comment on the epic: `Design approved (owner, YYYY-MM-DD): owner/repo#a, owner/repo#b.` The agent records it on each step it names: `Design approved (owner, YYYY-MM-DD): <URL of the comment on the epic>.` The role of the step then moves to `ready` or `in progress`, as the step is waiting or taken. |
| Writes | each write is recorded in a state file outside the repository, and a run resumes from it; a run never repeats a write to check it |

| Issue | Status role on creation | Size |
|---|---|---|
| epic | `backlog`, `in progress` once its first step is taken | none; the field `WSJF` instead |
| milestone | `backlog`, `in progress` with its first step | none |
| step or bug with no open dependency | `ready` | `XS` to `L` |
| step or bug with a dependency | `backlog` | `XS` to `L` |
| step that needs an owner decision | `needs decision` | `XS` to `L` |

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
