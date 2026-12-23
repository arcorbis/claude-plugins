---
name: diagnose-ci-gate
description: 'Finds why a check of a pull request or a run on main failed, whether the change caused it, and the one action to take, by the rules of the arcorbis organization. Use when a check is red, missing or pending for a long time, when a job passes locally and fails in CI, for "is this failure mine?", and before any re-run.'
---
# diagnose-ci-gate

Adapted from `github/awesome-copilot` (MIT, see `NOTICE`). Where the source and a rule below differ, the rule below wins.

A red check says that something failed, not what. Three facts come from evidence before any change: the first error, its class, and whether this change caused it.

## 1. Get the run

```sh
gh pr checks <number>
gh run list --branch <branch> --limit 10
gh run view <run id> --log-failed
```

- `gh pr checks` shows nothing when no check run exists yet, or when the workflow did not start. `gh run list` then shows the runs of the branch: a run can be queued, wait for approval or have failed at start.
- The run belongs to the current head commit. A red run of an older commit says nothing about the present one.
- The last job, `Result` or `ci`, only sums up the others. The cause is in the job that it names.
- A job that is not listed yet is not a passed job. A pull request is green when every workflow run of its head commit has ended.

## 2. Read the first error

The first error of the step is usually the cause, and the lines after it are its effects. Quote that line, its step and its command. When the log holds only `Process completed with exit code 1`, read the output of the command above it.

## 3. Name the class

| Class | Sign | Proof |
|---|---|---|
| Bug | the same failure on each run | the same assertion fails locally with the versions of CI |
| Flaky | it passes sometimes | a green run of the same job on the same commit, or a local loop that fails sometimes |
| Environment | a version, a secret, a variable, the runner, the network, the disk | the step fails before the code of the project runs, or the version differs |
| Pipeline | the workflow is wrong | the command passes by itself, and the line of the workflow is wrong |

Signs that are common here:

| Sign | Look at |
|---|---|
| A job stays queued | the self-hosted runners: another repository may hold them all. Nothing is broken |
| An input `must be set to a non-empty string` | a secret or a variable that this repository does not have. GitHub Free gives no organization secret to a private repository |
| Google or an App refuses the token | the repository, the workflow file, the branch, the event, the actor and the attempt against the trust condition |
| The sign-in fails on a second attempt only | a pool that accepts the first attempt only. Start a new run |
| A plan on a pull request shows changes that `main` does not have | a read-only credential that cannot see some settings |

## 4. Compare with the base

```sh
gh run list --branch <base branch> --workflow <file> --limit 10
```

- The same job fails on the base: the failure is older than the change. Give the link of that run.
- The job runs on pull requests only: say that no comparison exists, and read what the change adds.
- It passes on the base: name the commit, the file and the line that broke it.

## 5. Reproduce

Run the command of the step in the same directory with the versions that the log prints. A failure that does not reproduce is a finding: list the differences.

## 6. Choose one action

- **Fix the code**, for a bug: the file, the line and the change.
- **Fix the workflow**, for a pipeline failure: the file and the line.
- **Ask the owner**, for a missing secret, variable, permission or policy: the exact name and the place.
- **Run again**, only with the proof that the failure is flaky or that its outside cause is gone.

One run per pull request at a time: a new commit replaces the run. There is no re-run without a cause, since the runners are shared.

Never do this to make a check pass: remove or weaken a test, add `continue-on-error`, add a path filter that hides the job, or call a failure unrelated without step 4.

## Report

```text
Check:       <job> of <workflow> on <commit>, <link>
First error: <quoted line>, step <name>
Class:       bug | flaky | environment | pipeline
Cause:       <commit, file:line> | older than the change (<link>)
Reproduced:  yes (<command>) | no (<differences>)
Action:      <one action>
```
