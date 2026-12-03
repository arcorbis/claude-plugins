# GitHub commands: project

Calls on the project that the contract resolves: its fields, its items, and the Status and Size an agent sets. `OWNER`, `PROJECT` and the project path: [Notes](basics.md#notes). Limits: [Rate limits](basics.md#rate-limits).

## Find the project of a repository

Used when `docs/workflow.md` gives no Project URL. The project is the one that a recent issue of the repository already belongs to.

```
gh api graphql -f query='
  query {
    repository(owner: "<owner>", name: "<repo>") {
      issues(first: 5, orderBy: {field: CREATED_AT, direction: DESC}) {
        nodes { number projectItems(first: 5) { nodes { project { number url owner { __typename ... on Organization { login } ... on User { login } } } } } }
      }
    }
  }' --jq '.data.repository.issues.nodes[] | {number, projects: [.projectItems.nodes[].project | {number, url, owner: .owner.login}]}'
```

Take the project that most of the issues share and that an organization owns. State the URL used and that it was read from the issues. When no issue belongs to a project, there is no project: stop.

## Read the fields of the project

```
FIELDS=$(gh api "/orgs/$OWNER/projectsV2/$PROJECT/fields")
```

REST serves the project by its number, with no project id. Field ids are numbers, option ids are strings, an option's name is `.name.raw`. Replace `/orgs/` by `/users/` for a user project.

GraphQL fallback (project id, field ids and option ids in one query; ids are node ids, an option's name is `.name`; use `user(login: ...)` for a user project):

```
FIELDS=$(gh api graphql -f owner="$OWNER" -F project="$PROJECT" -f query='
  query($owner: String!, $project: Int!) {
    organization(login: $owner) {
      projectV2(number: $project) {
        id
        fields(first: 30) { nodes { ... on ProjectV2SingleSelectField { id name options { id name } } ... on ProjectV2Field { id name } } }
      }
    }
  }')
PROJECT_ID=$(jq -r .data.organization.projectV2.id <<<"$FIELDS")
STATUS_FIELD=$(jq -r --arg field "$STATUS_NAME" '.data.organization.projectV2.fields.nodes[] | select(.name == $field) | .id' <<<"$FIELDS")
STATUS_OPTION=$(jq -r --arg field "$STATUS_NAME" --arg option "$OPTION_NAME" '.data.organization.projectV2.fields.nodes[] | select(.name == $field) | .options[] | select(.name == $option) | .id' <<<"$FIELDS")
```

`STATUS_NAME` and `OPTION_NAME` come from the sections Status and Size of the workflow values (defaults, then `docs/workflow.md`). The Size field is read the same way.

## Read the items of the project

```
gh api -X GET "/orgs/$OWNER/projectsV2/$PROJECT/items" --paginate -F per_page=100 \
  -f "fields[]=$STATUS_FIELD" -f "fields[]=$SIZE_FIELD" \
  --jq ".[] | select(.content.number == $NUMBER and .content.repository_url == \"https://api.github.com/repos/$REPO\")"
```

A project holds the issues of several repositories: the number alone matches an item of each. The filter takes the repository too.

`STATUS_FIELD` and `SIZE_FIELD` are the field ids of [Read the fields of the project](#read-the-fields-of-the-project). Run once per run; drop the `--jq` filter to keep every item and pick each by number. An item holds `id` (the item id that [Set status and size](#set-status-and-size) needs), `content_type` (`Issue` or `PullRequest`), `content.number`, `content.repository_url` and `fields`. A single-select value is read with `.fields[] | {name, value: .value.name.raw}`.

GraphQL fallback (the item is read from its issue; for a pull request replace `issue(number: $number)` by `pullRequest(number: $number)`; `project.number` tells the project's item apart from another's; `<owner>` and `<repo>` are those of the issue):

```
gh api graphql -F number="$NUMBER" -f query='
  query($number: Int!) {
    repository(owner: "<owner>", name: "<repo>") {
      issue(number: $number) {
        projectItems(first: 5) {
          nodes {
            id
            project { number }
            status: fieldValueByName(name: "<Status field>") { ... on ProjectV2ItemFieldSingleSelectValue { name } }
            size: fieldValueByName(name: "<Size field>") { ... on ProjectV2ItemFieldSingleSelectValue { name } }
          }
        }
      }
    }
  }'
```

## Add an item to the project

Only when the project does not add issues by itself.

```
gh api "/orgs/$OWNER/projectsV2/$PROJECT/items" -f type=Issue -F id="$CONTENT_ID" --jq .id
```

`CONTENT_ID` is the numeric `id` of the issue (or of the pull request, with `type=PullRequest`). The call returns the item id.

GraphQL fallback, with `PROJECT_ID` and `CONTENT_NODE_ID` node ids:

```
gh api graphql -f project="$PROJECT_ID" -f content="$CONTENT_NODE_ID" -f query='
  mutation($project: ID!, $content: ID!) {
    addProjectV2ItemById(input: {projectId: $project, contentId: $content}) { item { id } }
  }'
```

## Set status and size

```
STATUS_FIELD=$(jq --arg field "$STATUS_NAME" '.[] | select(.name == $field) | .id' <<<"$FIELDS")
STATUS_OPTION=$(jq -r --arg field "$STATUS_NAME" --arg option "$OPTION_NAME" '.[] | select(.name == $field) | .options[] | select(.name.raw == $option) | .id' <<<"$FIELDS")
jq -n --argjson statusField "$STATUS_FIELD" --arg statusOption "$STATUS_OPTION" \
  '{fields: [{id: $statusField, value: $statusOption}]}' |
  gh api -X PATCH "/orgs/$OWNER/projectsV2/$PROJECT/items/$ITEM_ID" --input -
```

| Variable | Value |
|---|---|
| `FIELDS` | result of [Read the fields of the project](#read-the-fields-of-the-project), read once per run |
| `ITEM_ID` | item id, from the items list |
| `STATUS_NAME`, `OPTION_NAME` | the Status field and the option name that the workflow values give for the wanted role |

To set the Size in the same call, add a second entry to `fields` with the Size field id and option id, read the same way: `{id: $sizeField, value: $sizeOption}`. A kind that carries no Size, per the section Issue kinds, gets the Status entry only.

GraphQL fallback, with `PROJECT_ID`, the field ids and the option ids from the GraphQL form of [Read the fields of the project](#read-the-fields-of-the-project) and `ITEM_ID` from the GraphQL form of [Read the items of the project](#read-the-items-of-the-project):

```
gh api graphql -f project="$PROJECT_ID" -f item="$ITEM_ID" \
  -f statusField="$STATUS_FIELD" -f statusOption="$STATUS_OPTION" -f query='
  mutation($project: ID!, $item: ID!, $statusField: ID!, $statusOption: String!) {
    updateProjectV2ItemFieldValue(input: {projectId: $project, itemId: $item,
      fieldId: $statusField, value: {singleSelectOptionId: $statusOption}}) { clientMutationId }
  }'
```

## Set the WSJF of an epic

```
WSJF_FIELD=$(jq '.[] | select(.name == "WSJF") | .id' <<<"$FIELDS")
jq -n --argjson field "$WSJF_FIELD" --argjson score "$SCORE" '{fields: [{id: $field, value: $score}]}' |
  gh api -X PATCH "/orgs/$OWNER/projectsV2/$PROJECT/items/$ITEM_ID" --input -
```

`SCORE` is the number the epic computes, with a dot as its decimal mark; `null` clears the field. The field name is the one the contract gives.

GraphQL fallback, with `PROJECT_ID` and `WSJF_FIELD` from the GraphQL form of [Read the fields of the project](#read-the-fields-of-the-project):

```
gh api graphql -f project="$PROJECT_ID" -f item="$ITEM_ID" -f field="$WSJF_FIELD" -F score="$SCORE" -f query='
  mutation($project: ID!, $item: ID!, $field: ID!, $score: Float!) {
    updateProjectV2ItemFieldValue(input: {projectId: $project, itemId: $item,
      fieldId: $field, value: {number: $score}}) { clientMutationId }
  }'
```
