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

## Create a pull request

`gh stack submit --auto --open` creates the pull requests of a stack. For a branch outside a stack:

```
gh api "repos/$REPO/pulls" -f title="$TITLE" -F body=@"$FILE" -f head="$BRANCH" -f base="$BASE" \
  --jq '{number, id, node_id, html_url}'
```

GraphQL fallback, with `REPO_ID` the node id of the repository:

```
gh api graphql -f repository="$REPO_ID" -f title="$TITLE" -F body=@"$FILE" -f head="$BRANCH" -f base="$BASE" -f query='
  mutation($repository: ID!, $title: String!, $body: String, $head: String!, $base: String!) {
    createPullRequest(input: {repositoryId: $repository, baseRefName: $base, headRefName: $head,
      title: $title, body: $body}) {
      pullRequest { id number url }
    }
  }'
```

## Label a pull request

```
gh api -X PATCH "repos/$REPO/issues/$PR" -f 'labels[]=enhancement' -F milestone="$MILESTONE_NUMBER"
```

The label set replaces the current one. The milestone is the number of the GitHub milestone in `REPO`.

GraphQL fallback, with `PR_ID`, `LABEL_ID` and `MILESTONE_ID` node ids:

```
gh api graphql -f pr="$PR_ID" -f 'labels[]=LABEL_ID' -f milestone="$MILESTONE_ID" -f query='
  mutation($pr: ID!, $labels: [ID!], $milestone: ID) {
    updatePullRequest(input: {pullRequestId: $pr, labelIds: $labels, milestoneId: $milestone}) { clientMutationId }
  }'
```

## Edit a pull request

```
gh api -X PATCH "repos/$REPO/pulls/$PR" -f title="$TITLE" -F body=@"$FILE"
```

GraphQL fallback, with `PR_ID`:

```
gh api graphql -f pr="$PR_ID" -f title="$TITLE" -F body=@"$FILE" -f query='
  mutation($pr: ID!, $title: String, $body: String) {
    updatePullRequest(input: {pullRequestId: $pr, title: $title, body: $body}) { clientMutationId }
  }'
```

## Find the default branch

```sh
gh repo view --json defaultBranchRef --jq .defaultBranchRef.name
```

## List the pull requests merged into a branch

Breadth first, so that a stack merged step into step is found whole. `$branch` is the project branch.

```sh
queue="$branch"; seen=" $branch "
while [ -n "$queue" ]; do
  set -- $queue; base=$1; shift; queue="$*"
  gh pr list --state merged --base "$base" --limit 200 \
    --json number,title,headRefName,baseRefName,body > "pr-$(printf %s "$base" | tr / _).json"
  for head in $(jq -r '.[].headRefName' "pr-$(printf %s "$base" | tr / _).json"); do
    case "$seen" in *" $head "*) ;; *) seen="$seen$head "; queue="$queue $head";; esac
  done
done
jq -s 'add' pr-*.json
```

## List the pull requests of an epic

One `<owner>/<repo>#<number>` per line, from a file `issues.txt` with one `<owner>/<repo>#<number>` per issue of the epic. The history of an issue holds every pull request that mentions it, in every repository that the reader can open.

```sh
sed 's|^\(.*\)#\(.*\)$|repos/\1/issues/\2/timeline?per_page=100|' issues.txt |
  xargs -P 6 -I {} gh api --paginate {} --jq '
    .[] | select(.event == "cross-referenced") | .source.issue
    | select(.pull_request.merged_at) | "\(.repository.full_name)#\(.number)"' | sort -u
```

A pull request that names no issue is not in this list. When the epic had a project branch, add those that the [merge of its branch](#list-the-pull-requests-merged-into-a-branch) brought.

## List the files of a pull request

One `<owner>/<repo>/<path>` per line. A renamed file gives its two names, because a page can cite the old one.

```sh
gh api --paginate "repos/$REPO/pulls/$NUMBER/files?per_page=100" \
  --jq '.[] | (.filename, .previous_filename // empty)' | sed "s|^|$REPO/|" | sort -u
```

## Read the closing references of a body

Drop fenced code blocks first, then match the closing keywords. The result is `owner/repo#n` or `#n` for the repository of the pull request.

```sh
jq -r '.body' <<< "$pr" | awk '/^```/{f=!f; next} !f' \
  | grep -oiE '\b(close[sd]?|fix(e[sd])?|resolve[sd]?):?[[:space:]]+([A-Za-z0-9_.-]+/[A-Za-z0-9_.-]+)?#[0-9]+' \
  | grep -oE '([A-Za-z0-9_.-]+/[A-Za-z0-9_.-]+)?#[0-9]+' | sort -u
```

## Bring develop into main

The branches are those of the Release flow: `develop` and `main` by default.

```
gh api "repos/$REPO/pulls" -f title="chore: bring develop into main" -F body=@"$FILE" \
  -f head=develop -f base=main --jq '{number, html_url}'
```

The owner merges it with the merge method of the Release flow, by a merge commit by default, because release-please reads each commit and a squash leaves one `chore` and no release. `--delete-branch` is never passed: the head is `develop`.

## Read the CI run

```
gh run list --branch "$BRANCH" --limit 5
```

`gh run list` is REST. `gh pr checks` shows nothing after a cancelled run.
