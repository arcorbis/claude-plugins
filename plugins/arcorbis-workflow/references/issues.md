# GitHub commands: issues

Calls on issues: reading, creating, editing, typing, linking, blocking and commenting. `REPO` is the repository of the issue ([Notes](basics.md#notes)). Limits: [Rate limits](basics.md#rate-limits).

## Read an issue

```
gh api "repos/$REPO/issues/$NUMBER" \
  --jq '{number, id, title, state, type: .type.name, labels: [.labels[].name], milestone: .milestone.title, assignees: [.assignees[].login], body}'
gh api "repos/$REPO/issues/$NUMBER/comments" --paginate \
  --jq '.[] | "\(.user.login) \(.created_at)\n\(.body)\n"'
```

`type` is `null` on an issue with no type. The declared dependencies are read with [Block an issue](#block-an-issue).

GraphQL fallback (first hundred comments; it reads no type):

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

## List the sub-issues of an issue

```
gh api "repos/$REPO/issues/$NUMBER/sub_issues" --jq '.[] | {number, id, state, title, repository_url}'
```

A sub-issue can belong to another repository: `repository_url` tells which.

GraphQL fallback:

```
gh api graphql -F number="$NUMBER" -f query='
  query($number: Int!) {
    repository(owner: "<owner>", name: "<repo>") {
      issue(number: $number) { subIssues(first: 50) { nodes { number state title repository { nameWithOwner } } } }
    }
  }'
```

## Create an issue

```
AGENT=$(gh api user --jq .login)
gh api "repos/$REPO/issues" -f title="$TITLE" -F body=@"$FILE" -f type="$TYPE" \
  -f 'labels[]=enhancement' -F milestone="$MILESTONE_NUMBER" -f "assignees[]=$AGENT" \
  --jq '{number, id, node_id, html_url}'
```

| Variable | Value |
|---|---|
| `TITLE` | the title the form gives |
| `FILE` | the body, written to a file |
| `TYPE` | the issue type that the workflow values give for the issue ([Issue types](../docs/workflow-defaults.md#issue-types)); omitted when the organization has none |
| `labels[]` | one `-f` per label: the label of the kind and the type label |
| `MILESTONE_NUMBER` | the number of the GitHub milestone in `REPO` ([Find a GitHub milestone](milestones.md#find-a-github-milestone)); omitted for a kind that carries none |
| `assignees[]` | only when the issue is taken at once |

`id` is the numeric id that [Add a sub-issue](#add-a-sub-issue) needs. `node_id` is the id the GraphQL calls need.

The GraphQL fallback sets no type: set it by REST once the limit lifts ([Set the type of an issue](#set-the-type-of-an-issue)).

GraphQL fallback, with the ids read by `gh api "repos/$REPO" --jq .node_id`, the label list `gh api "repos/$REPO/labels" --paginate --jq '.[] | {name, node_id}'` and the milestone list `gh api "repos/$REPO/milestones?state=all" --paginate --jq '.[] | {number, title, node_id}'`; leave out the `-f` of what is not set:

```
gh api graphql -f repository="$REPO_ID" -f title="$TITLE" -F body=@"$FILE" \
  -f 'labels[]=LABEL_ID' -f milestone="$MILESTONE_ID" -f 'assignees[]=ASSIGNEE_ID' -f query='
  mutation($repository: ID!, $title: String!, $body: String, $labels: [ID!], $milestone: ID, $assignees: [ID!]) {
    createIssue(input: {repositoryId: $repository, title: $title, body: $body,
      labelIds: $labels, milestoneId: $milestone, assigneeIds: $assignees}) {
      issue { id number url }
    }
  }'
```

## Edit an issue

```
gh api -X PATCH "repos/$REPO/issues/$NUMBER" -F body=@"$FILE"
```

Also takes `-f title=`, `-f type=`, `-F milestone=` and `-f 'labels[]='` (the set replaces the current one). `-f state=open` opens a closed issue again.

GraphQL fallback, with `ISSUE_ID` the node id:

```
gh api graphql -f issue="$ISSUE_ID" -F body=@"$FILE" -f query='
  mutation($issue: ID!, $body: String) {
    updateIssue(input: {id: $issue, body: $body}) { clientMutationId }
  }'
```

## Set the type of an issue

```
gh api -X PATCH "repos/$REPO/issues/$NUMBER" -f type="$TYPE" --jq .type.name
```

`TYPE` is the name of an issue type of the organization, as for [Create an issue](#create-an-issue). The call returns the type set.

No GraphQL fallback is given: when REST is limited, wait as in [Rate limits](basics.md#rate-limits).

## Assign an issue

```
gh api "repos/$REPO/issues/$NUMBER/assignees" -f "assignees[]=$AGENT"
```

GraphQL fallback, with `ISSUE_ID` and `ASSIGNEE_ID` node ids:

```
gh api graphql -f issue="$ISSUE_ID" -f assignee="$ASSIGNEE_ID" -f query='
  mutation($issue: ID!, $assignee: ID!) {
    addAssigneesToAssignable(input: {assignableId: $issue, assigneeIds: [$assignee]}) { clientMutationId }
  }'
```

## Add a sub-issue

```
gh api "repos/$PARENT_REPO/issues/$PARENT/sub_issues" -F sub_issue_id="$CHILD_ID"
```

`PARENT_REPO` is the repository of the parent. `CHILD_ID` is the numeric `id` of the child from [Create an issue](#create-an-issue), not its number. The child can belong to another repository.

GraphQL fallback, with the node ids of both issues:

```
gh api graphql -f parent="$PARENT_ID" -f child="$CHILD_NODE_ID" -f query='
  mutation($parent: ID!, $child: ID!) {
    addSubIssue(input: {issueId: $parent, subIssueId: $child}) { clientMutationId }
  }'
```

## Block an issue

```
BLOCKER_ID=$(gh api "repos/$BLOCKER_REPO/issues/$BLOCKER" --jq .id)
gh api "repos/$REPO/issues/$NUMBER/dependencies/blocked_by" -F issue_id="$BLOCKER_ID"
gh api "repos/$REPO/issues/$NUMBER/dependencies/blocked_by" --jq '.[] | {number, state, html_url}'
gh api -X DELETE "repos/$REPO/issues/$NUMBER/dependencies/blocked_by/$BLOCKER_ID"
```

The second line declares the blocker, the third lists the declared blockers, the fourth removes one. `BLOCKER_REPO` and `BLOCKER` are the repository and the number of the blocking issue, which can belong to another repository of the organization. `BLOCKER_ID` is its numeric `id`, not its number. `html_url` tells the repository of each blocker.

No GraphQL fallback is given: when REST is limited, wait as in [Rate limits](basics.md#rate-limits).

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

## Close an issue

A step closes by itself when its pull request merges into the default branch. This command closes a step that did not, a milestone issue and an epic.

```
gh api "repos/$REPO/issues/$NUMBER/comments" -f body="Merged in #$PR."
gh api -X PATCH "repos/$REPO/issues/$NUMBER" -f state=closed -f state_reason=completed
```

GraphQL fallback (the closing line and the closure in one document), with `ISSUE_ID` the node id:

```
gh api graphql -f issue="$ISSUE_ID" -f body="Merged in #$PR." -f query='
  mutation($issue: ID!, $body: String!) {
    addComment(input: {subjectId: $issue, body: $body}) { clientMutationId }
    closeIssue(input: {issueId: $issue, stateReason: COMPLETED}) { clientMutationId }
  }'
```
