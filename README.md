# claude-plugins

Claude Code plugin marketplace of the arcorbis organization. It lists the agent skills shared by every repository of the organization and the third-party plugins they use, each pinned by tag and commit. The repository is public and holds no secret.

A repository enables the marketplace in its `.claude/settings.json`, pinned by release tag (`vX.Y.Z`):

```json
{
  "extraKnownMarketplaces": {
    "arcorbis": { "source": { "source": "github", "repo": "arcorbis/claude-plugins", "ref": "vX.Y.Z" } }
  },
  "enabledPlugins": {
    "arcorbis-workflow@arcorbis": true,
    "gh-stack@arcorbis": true
  }
}
```

Claude Code offers to install the enabled plugins when a person trusts the folder.
A repository that serves an HTTP API also enables `"arcorbis-api@arcorbis": true`. A repository that runs a service or a daemon also enables `"arcorbis-observability@arcorbis": true`.

## Plugins

| Plugin | Source |
|---|---|
| `arcorbis-workflow` | [`plugins/arcorbis-workflow`](plugins/arcorbis-workflow), this repository, all rights reserved |
| `arcorbis-api` | [`plugins/arcorbis-api`](plugins/arcorbis-api), this repository, all rights reserved |
| `arcorbis-observability` | [`plugins/arcorbis-observability`](plugins/arcorbis-observability), this repository, all rights reserved |
| `gh-stack` | [`github/gh-stack`](https://github.com/github/gh-stack), MIT |

`arcorbis-workflow`, `arcorbis-api` and `arcorbis-observability` follow the release tag of the marketplace. `.claude-plugin/marketplace.json` pins each third-party plugin by tag and commit. Renovate updates these pins.
