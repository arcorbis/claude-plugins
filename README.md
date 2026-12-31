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
    "gh-stack@arcorbis": true,
    "gh-pr-artifact@arcorbis": true,
    "arcorbis-github@arcorbis": true
  }
}
```

Claude Code offers to install the enabled plugins when a person trusts the folder.
`gh-pr-artifact` needs the extension on the machine: `gh extension install github/gh-pr-artifact --pin v0.5.1`. Pull request artifacts are in preview; GitHub grants access per user.
A repository that serves an HTTP API also enables `"arcorbis-api@arcorbis": true`. A repository that runs a service or a daemon also enables `"arcorbis-observability@arcorbis": true`.

## Architecture

```mermaid
flowchart LR
  subgraph repository["claude-plugins"]
    marketplace[".claude-plugin/<br/>marketplace.json"]
    workflow["arcorbis-workflow<br/>read-issue, persist-decision,<br/>create-issue, plan-epic, take-step,<br/>merge-project-branch, close-milestone"]
    api["arcorbis-api<br/>api-design"]
    observability["arcorbis-observability<br/>logging"]
    githubSkills["arcorbis-github<br/>github-actions-hardening,<br/>diagnose-ci-gate, secret-scanning"]
    documentation["arcorbis-documentation<br/>read-wiki, write-wiki-page"]
    defaults["workflow-defaults.md"]
    references["references/<br/>gh calls"]
  end

  ghStack["gh-stack<br/>github/gh-stack"]
  ghPrArtifact["gh-pr-artifact<br/>github/gh-pr-artifact"]
  unslop["unslop<br/>heydamir/unslop"]
  writing["developer-docs, humanizer-fr, stop-slop-fr<br/>and three skills for courses"]
  consumer["Repository of the organization<br/>.claude/settings.json"]
  overrides["docs/workflow.md<br/>of that repository"]
  github[("GitHub<br/>issues, project, pull requests")]

  consumer -- "pins vX.Y.Z" --> marketplace
  marketplace --> workflow
  marketplace --> api
  marketplace --> observability
  marketplace --> githubSkills
  marketplace --> documentation
  marketplace -- "tag and commit" --> ghStack
  marketplace -- "tag and commit" --> ghPrArtifact
  marketplace -- "commit" --> unslop
  marketplace -- "tag and commit" --> writing
  workflow -- "reads first" --> defaults
  workflow -- "then reads" --> overrides
  workflow -- "runs" --> references
  references --> github

  classDef sharedNode fill:#ECE8FD,stroke:#4B2BD6,color:#14233D
  classDef appNode fill:#F8EDD3,stroke:#B98A3C,color:#14233D
  classDef platformNode fill:#E3E8F1,stroke:#14233D,color:#14233D
  class marketplace,workflow,api,observability,githubSkills,documentation,defaults,references sharedNode
  class consumer,overrides appNode
  class ghStack,ghPrArtifact,unslop,writing,github platformNode
  style repository fill:#4B2BD61A,stroke:#4B2BD6
```

- A skill holds a workflow. The facts of a repository (project, fields, labels, issue forms) stay in that repository's `docs/workflow.md`.
- `arcorbis-github` holds skills adapted from `github/awesome-copilot`, whose MIT license is in its `NOTICE`.
- `read-wiki` of `arcorbis-documentation` reads the wiki before a work, and `write-wiki-page` keeps it up to date. The second works with the six third-party skills on writing. `developer-docs` gives the structure of a page, `humanizer-fr` and `stop-slop-fr` correct its French, and the three skills for courses give its examples and its exercises. Its rules on diagrams are adapted from `TheDivic/technical-writer`, whose MIT license is in its `NOTICE`.
- The skills of `arcorbis-workflow` call GitHub through the `gh` commands of `references/`, REST first.

### Release

```mermaid
flowchart LR
  develop(["develop"]) -- "merge commit" --> main(["main"])
  main --> releasePlease["release-please"]
  releasePlease -- "a plugin directory changed" --> pluginTag["#lt;plugin#gt;-vX.Y.Z<br/>plugin.json and its CHANGELOG.md"]
  releasePlease -- "every release" --> marketplaceTag["vX.Y.Z<br/>root CHANGELOG.md"]
  marketplaceTag -- "Renovate" --> consumers["Repositories of the organization"]

  classDef sharedNode fill:#ECE8FD,stroke:#4B2BD6,color:#14233D
  classDef platformNode fill:#E3E8F1,stroke:#14233D,color:#14233D
  class develop,main,pluginTag,marketplaceTag sharedNode
  class releasePlease,consumers platformNode
```

## Plugins

| Plugin | Source |
|---|---|
| `arcorbis-workflow` | [`plugins/arcorbis-workflow`](plugins/arcorbis-workflow), this repository, all rights reserved |
| `arcorbis-api` | [`plugins/arcorbis-api`](plugins/arcorbis-api), this repository, all rights reserved |
| `arcorbis-observability` | [`plugins/arcorbis-observability`](plugins/arcorbis-observability), this repository, all rights reserved |
| `arcorbis-documentation` | [`plugins/arcorbis-documentation`](plugins/arcorbis-documentation), this repository, all rights reserved |
| `gh-stack` | [`github/gh-stack`](https://github.com/github/gh-stack), MIT |
| `gh-pr-artifact` | [`github/gh-pr-artifact`](https://github.com/github/gh-pr-artifact), MIT |
| `unslop` | [`heydamir/unslop`](https://github.com/heydamir/unslop) by Damir Sokolovsky, CC BY 4.0. It has no release, so its pin is a commit of `main` |
| `developer-docs` | [`Kerrick/technical-writing-agent-skills`](https://github.com/Kerrick/technical-writing-agent-skills) by Kerrick Long, CC0 1.0. The plugin takes one folder of `skills/`, and leaves the other skills of that repository out |
| `humanizer-fr` | [`ferr079/humanizer-fr`](https://github.com/ferr079/humanizer-fr) by Stéphane Ferreira, MIT |
| `stop-slop-fr` | [`Whitemes/stop-slop-fr`](https://github.com/Whitemes/stop-slop-fr) by Johnny Ramananjatovo, MIT |
| `worked-example-fading-designer`, `practice-problem-sequence-designer`, `erroneous-example-designer` | [`GarethManning/education-agent-skills`](https://github.com/GarethManning/education-agent-skills) by Gareth Manning, CC BY-SA 4.0. Each plugin takes one of its 165 skills |

## Versions

release-please versions each first-party plugin on its own. A plugin is released only when a commit changes a file under its directory. Its release tag is `<plugin>-vX.Y.Z`, its version is written into its `.claude-plugin/plugin.json`, and its changes into its own `CHANGELOG.md`. Claude Code updates an installed plugin only when that version changes.

Every release also releases the marketplace under `vX.Y.Z`, the tag that repositories pin. The root `CHANGELOG.md` lists the changes of the whole repository.

A new first-party plugin adds its directory as a package of `.github/release-please-config.json`, with its `component` and the `extra-files` entry of its `plugin.json`. Its first release is `1.0.0`.

`.claude-plugin/marketplace.json` pins each third-party plugin by tag and commit. Renovate updates these pins.
