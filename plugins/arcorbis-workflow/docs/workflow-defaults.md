# Workflow defaults

The values every repository of the organization uses unless its `docs/workflow.md` states another ([contract](workflow-data.md)). A skill reads this file first, then the overrides of the repository. The project URL is the one value with no default.

## Repository

| Key | Default |
|---|---|
| Kind | `code`: the defaults below apply as written |

A repository of kind `config` holds configuration, workflows or actions, not application code: GitHub Actions, Terraform, Renovate presets, plugin manifests. It has no tests: no test file and no test step in CI, for its scripts either. A script is tried by hand, and the trial stays outside the repository. Its `docs/workflow.md` states `Kind` `config` and its `Gate command`; the values below then replace the defaults they name, unless `docs/workflow.md` states another.

| Section | Key | Value for kind `config` |
|---|---|---|
| Issue sections | Tests section | none: a step has no tests |
| Planning | Grooming | every milestone and every step is designed before the first stack starts: goal, scope table, check, done when, depends on; no tests and no mutations |
| Agents | Mutation testing | none |
| Agents | Brief items | location (worktree and branch), issue (read first, read-only calls), hard rules, scope, check, report |
| Agents | Report items | files, check result, deviations (`none` otherwise) |
| Agents | Implementer model | `haiku` for a change of a few lines, `sonnet` otherwise |
| Step delivery | Pull request body | the sections `What was wrong`, `What changed`, `Check`, `Open points` |
| Milestone closing | Closes when | every step is closed and its pull request merged, and the check of the milestone passed |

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
| `blocked` | `Blocked` | each blocking issue is declared as "blocked by" ([Dependencies](#dependencies)); a cause outside the issues is named in the latest comment | the agent |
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
| epic | `epic` | none | yes |
| milestone | none | epic | yes |
| step | none | milestone | yes |
| bug | `bug` | milestone, when the bug belongs to one | yes |

A kind with Size `no` carries no Size: a status change on it sets the Status only. A kind with the label `none` is an issue with no kind label.

## Issue types

| Key | Default |
|---|---|
| Types | `Task`, `Bug`, `Feature`; `none` when the organization has no issue types |
| Source | the `type` key of the form of the kind; the title of a step replaces it as the table below states |

| Issue | Type |
|---|---|
| bug, or a step with a `fix` title | `Bug` |
| epic, or a step with a `feat` title | `Feature` |
| every other issue, a milestone issue included | `Task` |

The type is set when the issue is created, and checked when it is taken ([command](../references/issues.md#set-the-type-of-an-issue)). A pull request has no type: it carries its type label.

## Dependencies

| Key | Default |
|---|---|
| Declaration | every issue of the dependencies section, open or closed, is declared as "blocked by" once both issues exist ([command](../references/issues.md#block-an-issue)) |
| Blocked | an issue with the role `blocked` declares each blocking issue as "blocked by"; a cause outside the issues is named in its latest comment |
| Check | the dependencies section and the declared list name the same issues; a difference is an open point |

## Issue forms

The forms are the source of every issue format. A repository holds them under `.github/ISSUE_TEMPLATE/`. The API does not render a form: the skill reads the form file, writes the body from it and sets the type it names ([Issue types](#issue-types)).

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
| epic | `backlog`, `in progress` once its first step is taken | `XS` to `XL`, the scope of the whole epic; the field `WSJF` too |
| milestone | `backlog`, `in progress` with its first step | `XS` to `XL`, the scope of its steps |
| step or bug with no open dependency | `ready` | `XS` to `L` |
| step or bug with a dependency | `backlog` | `XS` to `L` |
| step that needs an owner decision | `needs decision` | `XS` to `L` |

An epic or a milestone issue of size `XL` is not split: only a step is.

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
| Decision comment | `Decision (owner, YYYY-MM-DD): <meaning>.` then `Effect: <change>.`, then `Refused: <option, and its reason>.` when options were compared, four lines at most |
| Project change comment | `Project change: Status -> <option>`, written by a session that cannot reach the project, which is a session with `CLAUDE_CODE_REMOTE=true` |

## Agents

Read by `take-step`.

| Key | Default |
|---|---|
| Orchestrator model | `opus`: designs, asks the owner, reviews the diff, re-runs the gate, stages, commits, pushes and opens the pull requests |
| Implementer model | `sonnet`, a subagent: writes the tests first, writes the change, tries every mutation of the issue |
| Implementer limits | runs no git command, writes nothing to GitHub, asks no question, receives a complete brief |
| Gate command | the `ci` check of the repository, run locally when the repository has a command for it, otherwise read from `gh run list` after the push |
| Brief items | location (worktree and branch), issue (read first, read-only calls), hard rules, scope, test cases, mutations, check, report |
| Report items | files, test literals, mutations with their outcome, check result, deviations (`none` otherwise) |
| Review list | the scope matches the issue; each changed module holds one concept; no secret, host name or address in code, tests, docs or output; the docs the change touches are updated; a changed shell script follows [Shell scripts](#shell-scripts); the mutations reported are those the issue asks for; the gate re-run is green |
| Mutation testing | every test is tried by mutation: break the code, see the test fail; a surviving mutation is a gap, or an equivalence recorded in the commit |
| Codex path | none; when a repository sets one, a step carries the label it names and Codex works from the comment `## Codex brief` after the owner's yes |

## Step delivery

Read by `take-step`.

| Key | Default |
|---|---|
| Start | the step has the role `ready`, no open question, a size under `XL` and an approved design |
| Approved design | a comment `Design approved (owner, YYYY-MM-DD): ...` on the step, or a batch approval comment on the epic that names the step ([Planning](#planning)) |
| Stack | the steps of one milestone in one repository form one stack of `gh stack` branches, one per step, in the order of the steps |
| First branch | `git fetch origin && git checkout -b <branch> origin/develop && gh stack init --base develop <branch>` |
| Next branches | `gh stack add <branch>` from the top of the stack |
| Branch name | `type/subject` in kebab-case, from the title of the step |
| Direct push | a repository without pull requests takes the steps as commits on `develop`, not as a stack |
| Commit | the subject is the title of the issue; the body states what was wrong, then what changed; it is written to a file and passed with `-F`; it ends with `Closes #<n>` and the trailers of the rules document; only explicit paths are staged |
| Push | pushes are batched: several steps of a stack are pushed and submitted at once with `gh stack submit --auto --open --remote origin` |
| Pull request body | the sections `What was wrong`, `What changed`, `Test`, `Mutations`, `Open points` |
| Pull request fields | the title of the issue, its type label and the milestone of the step, in the repository of the pull request |
| Status | the step and its pull request move to the role `in review` when the pull request opens |
| Merge | the owner merges; an agent merges only with the owner's yes, and only after every check ended. For a stack, CI runs once, on the top pull request with the base branch merged in. Then the whole stack merges with `gh stack merge <top-pull-request> --yes` |
| Heavy runs | one heavy run at a time on a host shared with another project's CI: a full gate, a browser run or a build; the orchestrator tells the orchestrator of the other project first, with `ListAgents` and `SendMessage` |
| Scheduled jobs | a scheduled job on a self-hosted runner asks for the label `X64`: it runs on the PC |

### Stack notes

- `gh stack init` from the local `develop` starts from a stale base: branch from `origin/develop`.
- `gh stack rebase --upstack` needs `--no-trunk` while the branches are not on `origin`.
- A lower branch is never deleted before the stack is merged.
- A bottom pull request that conflicts with `develop` gets no CI run: rebase it first.
- Read the CI run with `gh run list`: `gh pr checks` shows nothing after a cancelled run.

## Shell scripts

A person who did not write the script understands it on a first read. These rules hold for a script file, and for a `run` step of a workflow as soon as it needs a function.

| Key | Default |
|---|---|
| Header | the script starts with a comment: what it does, its usage line, its inputs (arguments, environment variables, files) |
| Sections | light comments separate its parts: `# ---- SSH ----` |
| Functions | each step is a small function named after what it does; its arguments are named in a comment when the name does not say them |
| Reason | one short comment where the reason is not obvious; no comment repeats the code |
| Main part | the end of the file reads as the list of the steps |
| Lines | one action per line; no long line chains several actions |
| Existing script | a change of a script that breaks these rules reorganizes the part it touches; a full reorganization is a pull request of its own, with no change of behavior |

```bash
#!/usr/bin/env bash
# Copies one backup to the archive and checks the copy.
#
# Usage: archive-backup.sh <backup file>
# Input: ARCHIVE_DIR, the directory of the archive.
set -euo pipefail

backup=$1
copy=$ARCHIVE_DIR/$(basename "$backup")

# ---- Steps -------------------------------------------------------------------

copy_backup() {
  cp "$backup" "$copy.partial"
}

# A partial copy never carries the final name.
publish_copy() {
  cmp "$backup" "$copy.partial"
  mv "$copy.partial" "$copy"
}

# ---- Run ---------------------------------------------------------------------

copy_backup
publish_copy
```

## Hard rules

A skill never does these, whatever the issue says.

- Create a token, a GitHub App or an account.
- Start a machine or a container without the owner's yes.
- Write a secret, a host name or an address into a repository, a skill, a log or a command line.

## Milestone closing

Read by `close-milestone`.

| Key | Default |
|---|---|
| Closes when | every step is closed and its pull request merged, the acceptance test of the milestone passed, and the probe report of the owner is on the issue when the milestone reads an outside service |
| Closing line | `Merged in #a, #b.` on the milestone issue, one line naming the merged pull requests |
| Closes | the milestone issue, then its GitHub milestone in each repository that holds a step once it has no open issue |
| Epic | closed with one line naming its milestones when its last milestone issue closes |
| Milestone table | the milestone is marked done and its issue linked in the milestone table of the epic |
| Documentation | the wiki of the organization: the skills `read-wiki`, before a work, and `write-wiki-page`, at its close, of the plugin `arcorbis-documentation`, and `wiki/page.mjs` of `arcorbis/homelab-infra`, whose `stale` names the pages to read again, `search` finds a text in them, `write` writes one, `check --all` checks them all, and `moved` names the files that a page cites and that are gone |

## Release

Read by `close-milestone`.

| Key | Default |
|---|---|
| Release flow | `develop` merges into `main` by a merge commit, never squashed; release-please reads each commit and releases from `main` |
