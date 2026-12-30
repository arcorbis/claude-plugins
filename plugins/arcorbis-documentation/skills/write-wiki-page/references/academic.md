# The prose of a course

A course reads like the printed notes of a university lecture (*polycopié*): an author who knows the subject reasons in front of a student. The other kinds of page keep [french.md](french.md) alone. A course follows both, and this file wins.

The skill `stop-slop-fr` holds the register of a French academic text, with its lists of phrases and structures. Three of its rules change here:

- A definition is not superfluous: a course defines every notion that it uses.
- A connector stays when it carries the reasoning: « or », « donc », « cependant », « il suffit de ». A proof needs them.
- A source is a key in brackets, `[HRRV15]`, not « Auteur (Année) ».

## Voice

- **« On » is the reader of the course, and nobody else:** « on note », « on suppose ». The administrator, the attacker, the browser and Budget have their names. « Nous » is for a choice of the author. Never « tu », « vous » or « je ». An exercise uses the infinitive: « Montrer que », « Calculer ».
- **Present tense**, also for a result of the past: « Hoang et al. démontrent ».
- **Sentences that lean on each other.** Each one takes up something of the one before. A run of short sentences without a link reads like notes.
- **Paragraphs of four to eight sentences, one argument each.** The first sentence says what is at stake, the others reason, and the last one gives the consequence or opens the next question.
- **No list in the reasoning.** A list serves an algorithm, the steps of a protocol or a set of cases. If the ideas have a logical link, the link is written.
- **No bold in the text.** Bold is for the head of a statement. A notion is in italics at its definition, and there only.
- **A title names a notion** in a few words: « Flux chiffré », not « Pourquoi découper ? ».

## The terms before the text

A section `## Vocabulaire` follows the introduction (owner, 2026-12-30): a table `| Terme | Sens |` of five to twelve terms that a developer outside the subject does not know. One sentence per term, with an example when it helps, from the simplest to the most composed: a term uses only the terms above it. The programs and the conventions of the examples come after the table.

`## Notations` comes next, for the mathematical symbols alone, and disappears when there are none.

- **A variable is the initial of the French word that it stands for** (owner, 2026-12-30): $t$ a *travail*, $T$ the set of the *travaux*, $a$ an *attente*, $c$ a *clé*. Lower case for one thing, upper case for the set or the total.
- One symbol keeps one meaning in the course. When two words share an initial, the rarer one takes an index, a prime or another letter of its word.
- The same notion has the same symbol in every course: key $c$ ($c_s$ secret, $c_p$ public), message $m$, digest $e(m)$, duration $d$, window $f$, size $t$, probability $p$, number $n$.
- These stay: $\Delta$, $\lambda$, $x$, $y$, $n$, $i$, $k$ as a rank, the names of functions, and a notation that a cited standard imposes. The notations say so when a letter is not an initial. $o$ and $l$ alone read as 0 and 1.

## Example first, then the definition

The owner asked for simple explanations by example (2026-12-29). They come in the same register as the rest, and take nothing from its rigour.

- **Each notion opens on a small instance** that the reader follows without the notion: three blocks of one word, two machines, one row of a table. Its values fit in the head. The text says what happens in it, then the definition names it.
- **The instance comes back.** The definition is read on it at once, and the case that breaks the naive construction is a case of this instance.
- **The simple example is not the worked example.** The first one makes the idea visible, in a paragraph. The second one computes the real thing, in its own section.
- **An analogy is allowed once per notion,** when the text says where it stops being true.

## A picture for each mechanism

What moves, is nested, follows an order or changes state has its figure, beside the paragraph that explains it. The text calls the figure and says what to look at. [diagrams.md](diagrams.md) chooses the tool: Mermaid for an exchange or a state, draw.io for a layout. A figure takes the values of the simple example, so that both say the same thing.

## Reasoning

- **A difficulty comes before its solution.** The reader sees the naive construction, then the attack or the case that breaks it, then the construction in use. No mechanism falls from the sky.
- **What is assumed is written.** A property rests on a hypothesis, which has a name, and the text says where the proof uses it.
- **A claim is proved, computed, observed or cited.** « Il est évident que » hides a missing step.
- **The intuition does not replace the exact statement.** Both are there, and the text says which is which.
- **A limit is stated with the result:** what the proposition does not say.

## Named statements

`**Définition** (flux chiffré).` Each statement has a name, unique in the course, and no number: a number goes stale at the first change of order, and so does a section or an exercise with one (owner, 2026-12-29). **The text says the fact again, then names the statement** (owner, 2026-12-30): « les octets qui n'entrent pas dans le tampon sont jetés ([fenêtre sûre](#fenêtre-et-tampon)) », and not « la proposition sur la fenêtre sûre le prévoit ». A proof can use the name alone, with half a sentence on what it states. After a formal statement, one plain sentence, « Autrement dit », says it with the values of the example.

| Kind | Holds |
|---|---|
| Définition | the notion in italics, its exact conditions, its limit cases |
| Hypothèse | what the security or the correctness rests on |
| Proposition, théorème, lemme | a statement that can be proved, with its hypotheses. *Théorème* is for the main result |
| Preuve | right after, and it ends with □. A proof too long is replaced by its idea and the reference of the full one |
| Algorithme | inputs, outputs, steps in an ordered list. Its correctness, then its cost |
| Exemple | an instance with values. It is a statement, and never a section `### Exemple` |
| Remarque | what the statement does not say, or a frequent confusion |

The wiki puts each statement in a box: the paragraph that starts with its kind in bold, and the block that this paragraph announces with a colon. A statement of several paragraphs is a quote, each line with `> `. A proof is set apart from `*Preuve.*` to its □. A real quotation is a quote too. The wiki also makes the summary at the top of the page, from its titles: do not write one. `check` refuses a course without its vocabulary, a statement without a name, a proof without □ and bold at the start of an ordinary paragraph.

`$...$` holds every symbol, in the text too.

## The worked example

The skill `worked-example-fading-designer` gives the method.

- The values are real: a program computed them, and the page says which. The secret ones are made up and look made up.
- Each step has its result and its reason. The reader can do the computation again.
- The example goes back to the statements: which one applies, and where a hypothesis would fail.
- A second instance leaves steps to the reader, as the first exercise.

## The exercises

The skill `practice-problem-sequence-designer` gives the order, and `erroneous-example-designer` the wrong solutions to correct.

From four to eight, each with a name and its kind, `**Exercice** (la taille d'une copie, application directe).` The kinds: application directe, raisonnement, démonstration, critique d'une solution fausse, ouverture. The page alone is enough to solve them, except the last one. The correction is written out like the course, folded in `<details>`, and says why the likely wrong answer is wrong.

## The references

A list in the order of the keys: key, authors, title in italics, place, year, and the section that was read. The key is the name that specialists use, `[RFC 8439]` or `[age]`, or the initials of the authors and the year, `[HRRV15]`. In the text it is a link to the list: `[[HRRV15]](#références)`. Only what the text cites, and only what was opened. Each one is the original: the paper, the standard, the manual. A course has no footnote for a source.

A « Notes » section says where each idea comes from, who found it, what came before, and what to read next.

## Before the write

- [ ] Read three paragraphs aloud. If they sound like a slide or like a manual, write them again.
- [ ] Take out the headings and the statements. The text that is left still reasons from its start to its end.
- [ ] Every notion has its simple example before its definition, and every mechanism its figure.
- [ ] No number in a title, a statement, an exercise or a reference.
- [ ] Every term is in the vocabulary or defined before it is used, and every symbol is in the notations, with the initial of its French word.
- [ ] At each pronoun, its noun is the subject of the sentence before.
- [ ] Open three sections in the middle: each one is clear to somebody who did not read the ones above.
- [ ] Every statement has its proof, its idea of proof or its reference.
- [ ] The values of the example come from a run, and an other session finds them again.
- [ ] `humanizer-fr`, then `stop-slop-fr`, find nothing left to change.
