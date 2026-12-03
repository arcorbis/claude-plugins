# GitHub commands: milestones

Calls on GitHub milestones, the groups that issues are filed under. A milestone belongs to one repository: `REPO` is the repository that holds the issues ([Notes](basics.md#notes)). Limits: [Rate limits](basics.md#rate-limits).

## Find a GitHub milestone

```
gh api "repos/$REPO/milestones?state=all" --paginate \
  --jq ".[] | select(.title == \"$TITLE\") | {number, state, open_issues}"
```

Without the filter the call lists every milestone: `{number, title, state, open_issues, closed_issues}`.

GraphQL fallback (`id` is the node id that [Create an issue](issues.md#create-an-issue) needs):

```
gh api graphql -f query='
  query {
    repository(owner: "<owner>", name: "<repo>") {
      milestones(first: 100, states: [OPEN, CLOSED]) {
        nodes { id number title state issues(states: OPEN) { totalCount } }
      }
    }
  }' --jq ".data.repository.milestones.nodes[] | select(.title == \"$TITLE\")"
```

## Create a GitHub milestone

```
gh api "repos/$REPO/milestones" -f title="$TITLE" --jq .number
```

REST only: GraphQL has no mutation for it. When REST is limited, wait as in [Rate limits](basics.md#rate-limits). Create it once per repository: a repeated call creates no second milestone but fails with a validation error, and the state file of the plan records the number.

## Close a GitHub milestone

```
gh api -X PATCH "repos/$REPO/milestones/$MILESTONE_NUMBER" -f state=closed
```

Close it once `open_issues` from [Find a GitHub milestone](#find-a-github-milestone) is 0, in each repository that holds a step of the milestone. REST only: GraphQL has no mutation for it. When REST is limited, wait as in [Rate limits](basics.md#rate-limits).
