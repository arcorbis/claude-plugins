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

## Plugins

| Plugin | Source |
|---|---|
| `gh-stack` | [`github/gh-stack`](https://github.com/github/gh-stack), MIT |

`.claude-plugin/marketplace.json` pins each third-party plugin by tag and commit. Renovate updates these pins.
