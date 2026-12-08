# Workflow

Overrides of this repository. Every other value is the default of the `arcorbis-workflow` plugin (`docs/workflow-defaults.md` of `arcorbis/claude-plugins`).

## Project

| Key | Value |
|---|---|
| Project URL | https://github.com/orgs/arcorbis/projects/2 |

## Issue sections

| Key | Value |
|---|---|
| Tests section | none: a step of this repository has no tests (owner's rule) |

## Planning

| Key | Value |
|---|---|
| Grooming | every milestone and every step is designed before the first stack starts: goal, scope table, check, done when, depends on; no tests and no mutations |

## Agents

| Key | Value |
|---|---|
| Gate command | the `ci` check: actionlint, zizmor and `claude plugin validate --strict` on the marketplace and every plugin |
| Mutation testing | none: the repository has no tests (owner's rule) |
| Brief items | location (worktree and branch), issue (read first, read-only calls), hard rules, scope, check, report |
| Report items | files, check result, deviations (`none` otherwise) |

## Step delivery

| Key | Value |
|---|---|
| Pull request body | the sections `What was wrong`, `What changed`, `Check`, `Open points` |
