---
name: github-actions-hardening
description: 'Security review of a GitHub Actions workflow or composite action by the rules of the arcorbis organization. Use before writing, changing or reviewing a file under .github/workflows/ or an action.yml, and for a question such as "is this workflow safe?", "why is pull_request_target dangerous here?" or "which permissions does this job need?". Covers script injection through ${{ }}, privileged triggers, permissions, pins by release tag, self-hosted runners, federation instead of stored keys, and deployments from main.'
---
# github-actions-hardening

Adapted from `github/awesome-copilot` (MIT, see `NOTICE`). Where the source and a rule below differ, the rule below wins.

GitHub replaces `${{ … }}` in a script before the shell starts. A value that an outsider writes then becomes code. This, the trigger, the token and the pins are what a review reads. actionlint and zizmor find part of it; run them first.

## 1. Read the triggers

| Trigger | Who starts it | Token and secrets |
|---|---|---|
| `push`, `workflow_dispatch`, `schedule` | a collaborator, or GitHub | full, as `permissions` allows |
| `pull_request` from the repository | a collaborator | full, as `permissions` allows |
| `pull_request` from a fork | anyone | read-only token, no secret |
| `pull_request_target`, `workflow_run`, `issue_comment`, `issues` | anyone who can open an issue or a pull request | write token possible, secrets available |

- A workflow of the last row never checks out and runs the code of a pull request. A fork needs `pull_request`; the privileged part reads its result in a second workflow and does not execute it.
- A private repository starts with one guard on its first job: the head repository of the pull request equals `github.repository`.

## 2. Look for injection

- No `${{ }}` inside `run`, nor inside `script` of `actions/github-script`. The value goes through `env`, and the script reads `"$NAME"` or `process.env.NAME`.
- Written by an outsider: the title and the body of an issue, a pull request, a comment or a review; `github.head_ref` and the head branch; a commit message; the name and the email of an author.
- A value of several lines written to `$GITHUB_ENV` or `$GITHUB_OUTPUT` can add a variable. It is JSON on one line, or it has a random delimiter.
- `github.actor`, `github.sha`, `github.repository` and an input of type `choice` or `boolean` are not outsider text. They still go through `env`.

```yaml
- name: Print the title
  env:
    TITLE: ${{ github.event.pull_request.title }}
  run: printf '%s\n' "$TITLE"
```

## 3. Reduce the token

- The workflow has `permissions: contents: read`, or `permissions: {}`. A job adds what its own steps use, nothing else.
- `id-token: write` is only on a job that signs in through federation.
- `actions/checkout` has `persist-credentials: false`. A job that pushes uses an App token.

## 4. Check the pins

- Every action has the exact release tag of its release, such as `actions/checkout@v7.0.1` or `arcorbis/actions/semgrep@semgrep-v1.2.1`. No branch, no floating major tag and no commit SHA: zizmor enforces `ref-pin`, and Renovate moves the tags.
- A new third-party action is a question to the owner. A step of a few lines, or an action of `arcorbis/actions`, comes first.
- A downloaded tool has an exact version, and its checksum comes from the release.
- `npm ci` has `--ignore-scripts`, unless a package needs its script and the workflow says why.

## 5. Check the runner

- A public repository uses GitHub runners only. A self-hosted runner would execute the code of any fork.
- A private repository uses the self-hosted classes, `[self-hosted, Linux, <size>]`, with a `timeout-minutes` on each job.

## 6. Check the credentials

- Federation comes before a stored key: Google through `google-github-actions/auth`, a GitHub App through `actions/create-github-app-token` with `client-id` and no `private-key`.
- The trust condition names the repository, the workflow file, the branch and the event. A pool or a policy that accepts any workflow of a repository is a finding.
- A secret is masked before its first use. It is never an output, an argument of a command or a line of a log. A file that holds it has the mode `0600` and is removed at the end.

## 7. Check a deployment

- It runs on `main` only, after the checks of the same run, and applies the plan that this run made.
- Two runs of one target share a `concurrency` group with `cancel-in-progress: false`.
- The group of the whole workflow does not hold two runs of `main` together: GitHub drops a waiting run when a newer one arrives, and its deployment is lost.
- A job with `if: always()` sums up the run. A skipped required check counts as passed.

## Report

One line per finding, the worst first: severity, `file:line`, what an attacker does with it, the corrected YAML. Then the list of what was checked and is right. No change is made without a request.

| Severity | Meaning |
|---|---|
| Critical | an outsider runs code with a write token or a secret |
| High | a compromised action, an unused write permission or a wide trust condition gives that access |
| Medium | the access needs one more condition, or a collaborator |
| Low | a missing protection with no direct path |

A `pull_request` run of a fork that executes the fork's code on a GitHub runner is not a finding: it has no secret and a read-only token.
