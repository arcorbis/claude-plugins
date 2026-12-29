# The prose of a course

A course reads like the printed notes of a university lecture (*polycopié*): an author who knows the subject reasons in front of a student. The other kinds of page keep [french.md](french.md) alone. A course follows both, and this file wins.

The skill `stop-slop-fr` holds the register of a French academic text, with its lists of phrases and structures. Three of its rules change here:

- A definition is not superfluous: a course defines every notion that it uses.
- A connector stays when it carries the reasoning: « or », « donc », « cependant », « il suffit de ». A proof needs them.
- A source is a number in brackets, `[4]`, not « Auteur (Année) ».

## Voice

- **« On » for the reasoning, « nous » for a choice of the author.** Never « tu », « vous » or « je ». An exercise uses the infinitive: « Montrer que », « Calculer ».
- **Present tense**, also for a result of the past: « Hoang et al. démontrent ».
- **Sentences that lean on each other.** Each one takes up something of the one before. A run of short sentences without a link reads like notes.
- **Paragraphs of four to eight sentences, one argument each.** The first sentence says what is at stake, the others reason, and the last one gives the consequence or opens the next question.
- **No list in the reasoning.** A list serves an algorithm, the steps of a protocol or a set of cases. If the ideas have a logical link, the link is written.
- **No bold in the text.** Bold is for the head of a numbered statement. A notion is in italics at its definition, and there only.
- **A title names a notion:** « Le chiffrement d'un flux », not « Pourquoi découper ? ».

## Reasoning

- **A difficulty comes before its solution.** The reader sees the naive construction, then the attack or the case that breaks it, then the construction in use. No mechanism falls from the sky.
- **What is assumed is written.** A property rests on a hypothesis, which has a name, and the text says where the proof uses it.
- **A claim is proved, computed, observed or cited.** « Il est évident que » hides a missing step.
- **The intuition does not replace the exact statement.** Both are there, and the text says which is which.
- **A limit is stated with the result:** what the proposition does not say.

## Numbered statements

`**Définition 4.1** (flux chiffré).` The number is the section, then the rank. All kinds share one count, so 4.2 follows 4.1 whatever their kinds. The text calls each one by its number: « d'après la proposition 4.2 ».

| Kind | Holds |
|---|---|
| Définition | the notion in italics, its exact conditions, its limit cases |
| Hypothèse | what the security or the correctness rests on |
| Proposition, théorème, lemme | a statement that can be proved, with its hypotheses. *Théorème* is for the main result |
| Preuve | right after, and it ends with □. A proof too long is replaced by its idea and the reference of the full one |
| Algorithme | inputs, outputs, numbered steps. Its correctness, then its cost |
| Exemple | an instance with values |
| Remarque | what the statement does not say, or a frequent confusion |

Notations have a section of their own before their first use, and one symbol keeps one meaning in the whole course. `$...$` holds every symbol, in the text too.

## The worked example

The skill `worked-example-fading-designer` gives the method.

- The values are real: a program computed them, and the page says which. The secret ones are made up and look made up.
- Each step has its result and its reason. The reader can do the computation again.
- The example goes back to the statements: which one applies, and where a hypothesis would fail.
- A second instance leaves steps to the reader, as the first exercise.

## The exercises

The skill `practice-problem-sequence-designer` gives the order, and `erroneous-example-designer` the wrong solutions to correct.

From four to eight, each with its kind: application directe, raisonnement, démonstration, critique d'une solution fausse, ouverture. The page alone is enough to solve them, except the last one. The correction is written out like the course, folded in `<details>`, and says why the likely wrong answer is wrong.

## The references

Numbered in the order of their first citation: authors, title in italics, place, year, and the section that was read. The number is a link to the list: `[[4]](#références)`. Only what the text cites, and only what was opened. Each one is the original: the paper, the standard, the manual. A course has no footnote for a source.

A « Notes bibliographiques » section says where each idea comes from, who found it, what came before, and what to read next.

## Before the write

- [ ] Read three paragraphs aloud. If they sound like a slide or like a manual, write them again.
- [ ] Take out the headings and the statements. The text that is left still reasons from its start to its end.
- [ ] Every notion is defined before it is used, and every symbol is in the notations.
- [ ] Every statement has its proof, its idea of proof or its reference.
- [ ] The values of the example come from a run, and an other session finds them again.
- [ ] `humanizer-fr`, then `stop-slop-fr`, find nothing left to change.
