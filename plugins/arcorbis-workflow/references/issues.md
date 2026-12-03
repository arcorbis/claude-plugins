# GitHub commands: issues

Calls on issues: reading and commenting. Limits: [Rate limits](basics.md#rate-limits).

## Read an issue

```
gh api "repos/{owner}/{repo}/issues/$NUMBER" \
  --jq '{number, id, title, state, labels: [.labels[].name], milestone: .milestone.title, assignees: [.assignees[].login], body}'
gh api "repos/{owner}/{repo}/issues/$NUMBER/comments" --paginate \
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
gh api "repos/{owner}/{repo}/issues/$NUMBER/parent" --jq '{number, title, state}'
```

A 404 means no parent.

GraphQL fallback (`parent` is null without one):

```
gh api graphql -F number="$NUMBER" -f query='
  query($number: Int!) {
    repository(owner: "<owner>", name: "<repo>") {
      issue(number: $number) { parent { number title state } }
    }
  }'
```

## Comment on an issue

```
gh api "repos/{owner}/{repo}/issues/$NUMBER/comments" -F body=@"$FILE"
```

The same endpoint comments on a pull request. The body is written to a file first.

GraphQL fallback, with `ISSUE_ID` the node id from `gh api "repos/{owner}/{repo}/issues/$NUMBER" --jq .node_id`:

```
gh api graphql -f subject="$ISSUE_ID" -F body=@"$FILE" -f query='
  mutation($subject: ID!, $body: String!) {
    addComment(input: {subjectId: $subject, body: $body}) { clientMutationId }
  }'
```
