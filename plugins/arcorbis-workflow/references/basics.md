# GitHub commands: basics

Calls run against the current repository and the project named in its `docs/workflow.md`. REST comes first. GraphQL (`gh api graphql`, and the `gh issue`, `gh pr` and `gh project` subcommands, which call it) is used only where REST has no endpoint or is rate limited. `gh run list` is REST.

## Notes

| Note | Rule |
|---|---|
| `{owner}`, `{repo}` | `gh api` fills them from the current repository. A GraphQL query writes them out as `<owner>` and `<repo>`. They are the current repository only: an issue of another repository uses `REPO`. |
| `-F key=@file` | sends a file as the value |
| `-F` | types numbers and booleans; a numeric-looking id goes with `-f` |
| `-f` | sends a string; `-f 'key[]=value'` adds an array element |
| Read with `-f` or `-F` | needs `-X GET`; without it `gh api` sends a POST |
| Scope | the project sections need the `project` scope (`gh auth status`) |
| `REPO` | `<owner>/<repo>` of the issue read. The current repository is `$(gh repo view --json nameWithOwner --jq .nameWithOwner)`. A parent or a dependency can belong to another repository of the project. |
| `OWNER`, `PROJECT` | the owner login and the number in the Project URL of `docs/workflow.md` |
| Project path | `/orgs/$OWNER/projectsV2/$PROJECT` for an organization project, `/users/$OWNER/projectsV2/$PROJECT` for a user project |

## Rate limits

Secondary limits ([REST](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api), [GraphQL](https://docs.github.com/en/graphql/overview/rate-limits-and-query-limits-for-the-graphql-api)) block the account (`API rate limit exceeded`) on a burst, on content created too fast or on a repeated request, even with budget left (`gh api rate_limit`).

| Rule | Value |
|---|---|
| GraphQL cost | Ask for the needed fields only; a mutation with no result to keep returns `clientMutationId` |
| Ids | REST ids (numeric `id`) and GraphQL node ids differ; never mix them in one call |
| Fields, items | Read the project's fields and option ids once per run, list its items once, never inside a loop |
| Writes | Status and Size of one item in one call; at least one second between writes; spread many issues, comments or pull requests over minutes |
| Rerun | Writes are not idempotent: a script that writes records what it wrote and resumes from it; a read verifies, a re-run never |
| Blocked | Stop every call, wait at least five minutes (or `Retry-After`), retry once; a loop resending the request extends the block |
