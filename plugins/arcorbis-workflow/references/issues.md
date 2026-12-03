# GitHub commands: issues

Calls on issues: reading and commenting. `REPO` is the repository of the issue ([Notes](basics.md#notes)). Limits: [Rate limits](basics.md#rate-limits).

## Read an issue

```
gh api "repos/$REPO/issues/$NUMBER" \
  --jq '{number, id, title, state, labels: [.labels[].name], milestone: .milestone.title, assignees: [.assignees[].login], body}'
gh api "repos/$REPO/issues/$NUMBER/comments" --paginate \
  --jq '.[] | "\(.user.login) \(.created_at)\n\(.body)\n"'
```

GraphQL fallback (first hundred comments):

```
gh api graphql -F number="$NUMBER" -f query='
  query($number: Int!) {
    repository(owner: "<owner>", name: "<repo>") {
      issue(number: $number) {
        id number title state body
        labels(first: 20) { nodes { name } }
        milestone { title }
        assignees(first: 10) { nodes { login } }
        comments(first: 100) { nodes { author { login } createdAt body } }
      }
    }
  }'
```

## Read the parent of an issue

```
gh api "repos/$REPO/issues/$NUMBER/parent" --jq '{number, title, state, repository_url}'
```

A 404 means no parent. The parent can belong to another repository: `repository_url` is `https://api.github.com/repos/<owner>/<repo>`. Take `REPO=${url#https://api.github.com/repos/}` and read the parent with `REPO` set to it.

GraphQL fallback (`parent` is null without one):

```
gh api graphql -F number="$NUMBER" -f query='
  query($number: Int!) {
    repository(owner: "<owner>", name: "<repo>") {
      issue(number: $number) { parent { number title state repository { nameWithOwner } } }
    }
  }'
```

## Comment on an issue

```
gh api "repos/$REPO/issues/$NUMBER/comments" -F body=@"$FILE"
```

The same endpoint comments on a pull request. The body is written to a file first.

GraphQL fallback, with `ISSUE_ID` the node id from `gh api "repos/$REPO/issues/$NUMBER" --jq .node_id`:

```
gh api graphql -f subject="$ISSUE_ID" -F body=@"$FILE" -f query='
  mutation($subject: ID!, $body: String!) {
    addComment(input: {subjectId: $subject, body: $body}) { clientMutationId }
  }'
```
