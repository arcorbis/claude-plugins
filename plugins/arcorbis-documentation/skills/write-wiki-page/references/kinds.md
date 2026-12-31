# The kinds of page

| Kind | Folder | It holds | Template |
|---|---|---|---|
| Architecture | `/architecture` | the parts and how they fit | `assets/architecture.md` |
| Maintenance | `/maintenance` | the commands | `assets/maintenance.md` |
| Décision | `/decisions` | the choices and the refused options | `assets/decision.md` |
| Cours | `/cours` | the theory of a technology | `assets/cours.md` |
| Incident | `/incidents` | a real failure, from its sign to its rule | `assets/incident.md` |
| Guide | `/guide` | the gestures of the person who uses an application | `assets/guide.md` |

A page explains, operates, justifies, teaches, tells or accompanies. The others are one link away.

**A front page** (`/`, `/guide`, `/maintenance`, `/decisions`, `/cours`, `/incidents`) is the exception: general words, and links to the pages under it. It explains nothing.

```md
- [Réseau *Machines, adresses, pare-feu*](/architecture/reseau)
{.links-list}
```

## Architecture

What it is, in two sentences. A diagram. Each part and its role. The path of one request or one datum, from end to end. What happens when each part fails, in a table: panne, effet, signe, retour. Then the links to the decisions, the courses and the commands. The page has no command to run.

## Maintenance

One task or one symptom per page. When to use it. What it needs: the machine, the user, the access. Numbered steps, one command each, ready to paste, with the expected output in a second block. How to check the result. How to go back. What to do when a step fails, with the real message.

- Each command says on which machine and as which user it runs.
- A value to replace is written `<comme ceci>`, and the page says where to read it.
- A command that changes, stops or deletes something has a `{.is-danger}` or `{.is-warning}` quote before it.
- A command that changes something is never run to check the page. The code says what it does.
- A diagnosis that branches has a flowchart.

## Décision

One section per decision, from the oldest to the one in force: the question, the choice, its date and who took it, the reasons that were written at the time, each refused option with its reason, what was tried then dropped, what replaced it, the consequences, the sources.

- Follow a decision to its last word. A later issue often replaces an earlier one. Say at the top of the section when it is no longer in force, with a link to the one that is.
- « Raison non écrite » when no source gives the reason. « Déduit : » before an inference.
- A reason that the owner gave later is his, with the date when he gave it.
- A table compares the options when there are three or more.
- A choice that fits in a sentence is a line of the table « Petites décisions », at the end of the page, by date. A choice that another one rests on, or that somebody could want to take again, has its section.

## Incident

One real failure per page, short: the date, how long and the effect, then the sign, the cause, the correction and the rule.

- **It happened.** A defect that a review found before anyone met it is not an incident.
- **The sign comes first,** with the exact message. The reader has the same one in front of them, and does not know the cause yet.
- **The mechanism stays in its course,** and the commands in their guide. The page tells what happened, and links.
- **The facts have a source.** « Non écrite » for a duration that nobody noted, « inconnue » for a cause that nobody proved, « Déduit : » before an inference.
- **Nobody is at fault.** The page names a program, a setting or a missing check, never a person.
- Its date goes under its title on the page `/incidents`, and the guide and the architecture of the part that failed link to it.

## Guide

One situation of everyday life per page, for the person who uses an application and never opens a terminal (owner, 2026-12-30). It starts from what happened, « tu as déplacé de l'argent », not from the screen that records it. The page has no command: those are in the maintenance guide.

1. **The situation**, in one or two sentences, with an invented example that the whole page follows.
2. **Avant de commencer.** What must exist already, with a link to the page that creates it.
3. **Étapes.** Numbered, one click or one field each.
4. **Résultat.** Which figures move, by how much, and which ones do not.
5. **Corriger.** How to amend the entry, and how to take it back.
6. **À éviter.** The mistake that gives a wrong figure, when there is one.

- **Each label is the one of the screen**, in bold, letter for letter. A button that shows only an icon is described: « le bouton **+** ». Read the label in the translation file or on the screen, never in the documentation of the project, which ages.
- **Each step was played** on a demonstration of the application with invented data, never on the data of the owner. Read the figures before and after: they are the section « Résultat ». What the page says without having been played carries `<!-- à essayer -->`.
- **Every amount and every name is invented.** No real account, amount, merchant or employer.
- The front page `/guide` lists the pages by situation, not by screen.

## Cours

The notes of a university lecture, for a developer who never studied the subject, in the prose of [academic.md](academic.md). **As long as the subject needs:** several thousand words are normal, and a long subject makes several pages.

1. **Introduction.** A real problem of the project, the question that it raises, the history of the subject in a paragraph, what the reader can demonstrate or do at the end, and the prerequisites as links.
2. **Vocabulaire,** a table of the terms, then **Notations** when the course has symbols.
3. **The theory**, in as many sections as there are notions: a small example, the difficulty, the naive answer and what breaks it, the definition, the construction, its properties with their proofs and a figure, down to the messages, the fields and the states.
4. **A worked example** with real values.
5. **Étude de cas.** The files of the project that use it, read with the notions of the course: which definition each choice instantiates, and which hypothesis it relies on.
6. **Analyse.** What is guaranteed, under which hypotheses, the known attacks, the failures, the cost.
7. **Alternatives.** What the project could have used, compared on the properties of the course, with a link to the decision.
8. **Erreurs fréquentes.** Statements that look true, each one refuted.
9. **Exercices**, with their corrections.
10. **Notes** and **Références**.

The reader solves the exercises with the page alone.
