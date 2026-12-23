---
name: secret-scanning
description: 'How the arcorbis organization keeps secrets out of its repositories, and what to do when one is found. Use when gitleaks, GitHub secret scanning or push protection reports a secret, when a push is blocked, when a false positive needs an allowlist, when a repository needs its scan, and before writing a test value that looks like a key.'
---
# secret-scanning

Adapted from `github/awesome-copilot` (MIT, see `NOTICE`). Where the source and a rule below differ, the rule below wins.

A secret that reached GitHub is compromised, also on a private repository and also after a force push. The owner revokes it first. The history comes second.

## 1. Which scan runs where

| Repository | Scan of the organization | GitHub secret scanning |
|---|---|---|
| Public | `arcorbis/actions/public-gitleaks`, on each pull request and each push | on, with push protection, when `secret_scanning` is set in its Terraform file |
| Private | `arcorbis/actions/scan-for-secrets` or `public-gitleaks`, the same way | not available on GitHub Free |

- The job is `Scan for secrets`. It checks out with `fetch-depth: 0`, because it reads the whole history.
- The settings of a repository are in `arcorbis/arcorbis-repos`. Nobody changes them in the web interface.
- A private repository has no push protection: the scan finds the secret after the push. The check of the diff before the push is the only barrier.

## 2. Before a push

- Read `git diff --staged` for a key, a token, a password, a private key, an address or a host name.
- A real value never goes into a file, a commit message, an issue, a pull request, a log or an argument of a command. A page that shows it, such as a terminal capture, counts too.
- A test value is visibly invented, such as `invented-token`. It never has the prefix of a real provider.

## 3. When a scan or a person finds a secret

1. Stop. Do not print the value again, and do not copy it into the report. Name the file, the line, the commit and the kind of secret.
2. Tell the owner at once. Only the owner revokes a token and creates the new one.
3. State where the secret worked and since when, from the date of the commit.
4. After the revocation, remove the value from the code. The new value goes to Doppler, or to Secret Manager when a CI job reads it through federation.
5. The history is rewritten only when the owner asks for it. A revoked value in an old commit is harmless, and a rewrite breaks every clone.
6. The scan reads the history, so it still reports the old commit. Its fingerprint goes into `.gitleaksignore`, with the owner's yes and the reason.

## 4. When push protection blocks a push

- The secret is real and only in local commits: amend or rebase to take it out of each commit, then push. It did not leave the machine, and the owner decides whether to revoke it.
- The secret is a false positive: change the invented value. A bypass is the owner's decision. An agent never opens the bypass link.

## 5. When the report is a false positive

- Change the value first: most false positives are test values that copy a real format.
- Otherwise add an allowlist to `.gitleaks.toml`, with a `description` and the narrowest rule: an exact expression, or one path with one rule. `useDefault = true` stays.
- Never exclude a whole directory of code, and never remove the job.
- On GitHub, the owner closes the alert with its reason.

```toml
[[allowlists]]
description = "Names of TLS key exchange groups"
regexes = ['''^X25519MLKEM768$''']
```

## Report

```text
Found:   <kind of secret> in <file:line>, commit <commit>, never the value
Reach:   <public or private>, pushed <yes or no>, since <date>
Class:   real | false positive | unknown
Owner:   revoke <name of the token> | nothing
Next:    <one action>
```
