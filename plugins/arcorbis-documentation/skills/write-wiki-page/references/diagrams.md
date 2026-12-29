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

- **The title says the point:** « Budget n'a aucun port ouvert sur Internet », not « Architecture de Budget ».
- **5 to 12 boxes.** More means a second diagram.
- **Each arrow has a verb** and its means: « lit, SQL ».
- **One direction:** left to right, or top to bottom.
- **Only real parts.** A file or a page proves each box and each arrow. An invented part is the most common mistake: check each one again after the drawing.
- **Color marks one thing**, such as a trust boundary, and the diagram has its key.
- **A sentence under the diagram** says what to notice.
- **The text says it too.** A reader who cannot see the image loses nothing that matters.

## Which tool

| For | Use |
|---|---|
| a sequence, a state machine, a small flow | Mermaid, with the types of [wiki-syntax.md](wiki-syntax.md) |
| a map, a network, nested zones, a timeline | draw.io, as two files: `<nom>.drawio`, the source, and `<nom>.svg`, the image that the page shows |

The wiki cleans each SVG that it receives. It drops the source that draw.io puts inside the image, and every label written in HTML. So the source is a file of its own, and the export has « Formatted Text » and « Word Wrap » off for each label: the labels are then `<text>`. A label breaks its lines by hand.

To change a drawing, take its `.drawio` from the wiki, change it in draw.io, export it again and send both files.

Look at each diagram in the wiki, on the width of a phone too. An arrow that crosses a box, a cut label or a bomb of Mermaid is a fault.
