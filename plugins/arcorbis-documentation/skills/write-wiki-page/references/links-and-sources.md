# Links and sources

## Links

- **The first mention** of a concept that has a course links to it. Later mentions on the page do not.
- **A fact lives on one page.** The others link to it, and repeat in one sentence what the reader needs to go on.
- **Both directions.** An architecture page links to the maintenance pages, the decisions and the courses of its parts, and each of them links back.
- **The text of a link names its target:** « les [copies de PostgreSQL](/maintenance/postgresql/copies) », never « ici » or a bare address.
- **An internal link is absolute** and has no extension: `/cours/cloudflare-tunnel`. An anchor is allowed: `/architecture/reseau#les-flux`.
- **A page that comes next** can be linked before it exists. `write` warns about it, and `check --all` refuses it. The reader sees plain text, which becomes a link when the page appears.
- **A path of a repository** is a link to the file on `main`. A link to a line breaks at the next change: name the function or the section instead.
- **An issue** is written `depot#123`, as a link.
- **An external link** goes to a primary source: the specification, the manual, the vendor, the paper. A blog is a source only for what its author did.

## Sources

The page starts with a comment, which the reader does not see. `stale` reads it to find the pages that a change makes old, and `moved` reads it to find the files that are gone.

```md
<!-- sources
- arcorbis/<depot>/<fichier>
- arcorbis/<depot>/<dossier>/**
- arcorbis/<depot>#<issue>
-->
```

- List each file and each issue that a claim of the page rests on, and no other. The only wildcard is `/**`, at the end.
- Cite a primary source in a footnote, where the claim is: `[^rfc]`. The section « Sources » lists them again, with one line on what each brings. A course uses references by key instead: see [academic.md](academic.md).
- Open a source before citing it. A source that could not be opened is not cited.
- When two sources disagree, the code that runs wins, and the page says so when the reader could meet the other.
- Quote a few words at most. Explain the rest in the words of the page.

## Write or link

| The reader | The page |
|---|---|
| needs it to go on, and it is short | writes it, in one sentence |
| needs it to go on, and it is long | links to the page, and says what to take from it |
| could be curious about it | links to it, with no sentence |
| finds it in the manual of the vendor | links to the manual, and writes what the project does with it |
