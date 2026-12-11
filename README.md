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

## Versions

release-please versions each first-party plugin on its own. A plugin is released only when a commit changes a file under its directory. Its release tag is `<plugin>-vX.Y.Z`, its version is written into its `.claude-plugin/plugin.json`, and its changes into its own `CHANGELOG.md`. Claude Code updates an installed plugin only when that version changes.

Every release also releases the marketplace under `vX.Y.Z`, the tag that repositories pin. The root `CHANGELOG.md` lists the changes of the whole repository.

A new first-party plugin adds its directory as a package of `.github/release-please-config.json`, with its `component` and the `extra-files` entry of its `plugin.json`. Its first release is `1.0.0`.

`.claude-plugin/marketplace.json` pins each third-party plugin by tag and commit. Renovate updates these pins.
