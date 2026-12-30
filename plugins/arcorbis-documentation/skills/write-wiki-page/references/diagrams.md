# Diagrams

Adapted from `TheDivic/technical-writer`, MIT. See `NOTICE`.

## When

Draw when the subject has a shape: a topology, a sequence of three actors or more, a state machine, a trust boundary, a decision tree. A list, a table or two boxes need no diagram. In a course, each mechanism has its figure, with the values of its simple example ([academic.md](academic.md)).

## One question, one level

| Level | Shows |
|---|---|
| Context | the system as one box, its users, what it talks to |
| Containers | what is deployed: services, databases, queues |
| Components | the modules inside one of them |

A diagram has one level. A sequence diagram shows a flow, its failure included. A deployment diagram shows which machine runs what.

## Craft

- **5 to 12 boxes.** More means a second diagram.
- **Each arrow has a verb** and its means: « lit, SQL ».
- **One direction:** left to right, or top to bottom.
- **At most 720 units wide, with labels of 13 to 15.** The page is that wide: a larger drawing shrinks, and nobody reads its labels. Two rows are better than one long row.
- **Only real parts.** A file or a page proves each box and each arrow. An invented part is the most common mistake: check each one again after the drawing.
- **Color marks one thing**, such as a trust boundary, and the diagram has its key.
- **A sentence under the diagram** says what to notice: « Budget n'a aucun port ouvert sur Internet ».
- **The text says it too.** A reader who cannot see the image loses nothing that matters.

## Which tool

| For | Use |
|---|---|
| a sequence, a state machine, a small flow | Mermaid, with the types of [wiki-syntax.md](wiki-syntax.md) |
| a map, a network, nested zones, a timeline | draw.io, in the page, as a block `diagram` |

**Every drawing can be changed in the wiki** (owner, 2026-12-29). A block `diagram` holds the SVG and its source: in the editor of the wiki, **Edit Diagram** opens it in draw.io, and the save puts it back in the page.

1. Draw in draw.io, with « Formatted Text » and « Word Wrap » off for each label. A label breaks its lines by hand.
2. Export in SVG, with « Include a copy of my diagram ».
3. `page.mjs drawing <nom>.svg` prints the block. Put it in the page.

To change a drawing outside the browser, take the block with `read`, decode its line from base64 in a file `.svg`, and open the file in draw.io.

Leave the background and the text in the colours of draw.io: the wiki turns them dark.

Look at each diagram in the wiki, on the width of a phone too. An arrow that crosses a box, a cut label or a bomb of Mermaid is a fault.
