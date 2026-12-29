# What Wiki.js shows

Seen in a browser, with the official image and nothing added.

| Form | Shown |
|---|---|
| Mermaid `flowchart`, `sequenceDiagram`, `stateDiagram-v2`, `classDiagram`, `erDiagram`, `gantt`, `pie`, `gitGraph` | yes |
| Mermaid `timeline`, `mindmap`, `architecture-beta` | **no**: « Syntax error ». Use draw.io |
| `actor` in a sequence diagram | **no**: « Syntax error ». Write `participant` |
| `$...$` in a line, `$$...$$` on its own lines | yes |
| A block `math` | **no**: write `$$` |
| `> [!WARNING]` and the other alerts of GitHub | **no**: plain text. Use the quotes below |
| An image `.svg` or `.png` | yes. An SVG loses its labels in HTML and its embedded source |
| `<details>`, footnotes, tables, task lists | yes |
| Tabs, `{.tabset}` | yes |
| A comment `<!-- ... -->` | kept in the source, not shown |
| PlantUML, Kroki | off: they send the text to a public server |

## Quotes

The class goes on the line under the quote. At most three on a page, one fault or one shortcut each.

```md
> Cette commande efface la base `wiki`.
{.is-danger}
```

| Class | For |
|---|---|
| `{.is-danger}` | a loss of data, of security or of money |
| `{.is-warning}` | a trap: a failure that says nothing, a wrong result |
| `{.is-success}` | a shortcut |
| `{.is-info}` | what a reader can skip |

## Tabs

A title with `{.tabset}`, then one title of the next level per tab. The wiki does not show the title that carries the class, so the section keeps a title of its own above it. The tabs stop at the next title of a higher level.

```md
## Installer
### Systèmes {.tabset}
#### macOS
#### Debian
## La suite
```

## Formulas

LaTeX for a formula, a bound, a key size or an algorithm. Define each symbol in the sentence after it.

## Images

`page.mjs image <fichier>` sends an image, or the `.drawio` source of a drawing. Its name is in lower case, without accents or spaces. Its alternative text says what the image shows.
