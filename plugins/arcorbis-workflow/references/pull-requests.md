# GitHub commands: pull requests

Calls on pull requests. `REPO` is the repository of the issue ([Notes](basics.md#notes)). Limits: [Rate limits](basics.md#rate-limits).

## Find the pull requests of an issue

```
gh api -X GET search/issues -f q="repo:$REPO is:pr \"Closes #$NUMBER\"" \
  --jq '.items[] | {number, state, merged_at: .pull_request.merged_at}'
```

Search the repository of the dependency, not the current one: a pull request that closes `owner/repo#n` is in `owner/repo` unless its body says otherwise.

GraphQL fallback:

```
gh api graphql -f q="repo:$REPO is:pr \"Closes #$NUMBER\"" -f query='
  query($q: String!) {
    search(query: $q, type: ISSUE, first: 20) {
      nodes { ... on PullRequest { id number state merged } }
    }
  }'
```

Pull requests linked by a closing keyword, GraphQL only:

```
gh api graphql -F number="$NUMBER" -f query='
  query($number: Int!) {
    repository(owner: "<owner>", name: "<repo>") {
      issue(number: $number) {
        closedByPullRequestsReferences(first: 10, includeClosedPrs: true) { nodes { number state merged } }
      }
    }
  }'
```
