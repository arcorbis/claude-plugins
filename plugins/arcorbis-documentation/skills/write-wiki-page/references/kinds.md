# The four kinds of page

| Kind | Folder | It answers | Template |
|---|---|---|---|
| Architecture | `/architecture` | Comment est-ce fait ? | `assets/architecture.md` |
| Maintenance | `/maintenance` | Comment je fais ? | `assets/maintenance.md` |
| Décision | `/decisions` | Pourquoi c'est ainsi ? | `assets/decision.md` |
| Cours | `/cours` | Comment ça marche, depuis le début ? | `assets/cours.md` |

A page explains, operates, justifies or teaches. The three others are one link away.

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

## Cours

A lecture of a university, for a developer who never studied the subject. **As long as the subject needs.**

1. **A real problem of the project**, before any theory.
2. **The prerequisites**, as links to their courses.
3. **The theory from zero**, one idea at a time, down to the exact mechanism: the messages, the fields, the algorithm, the states. No step is « magique ».
4. **A worked example** with real messages or bytes, on values made up for the page.
5. **In the project:** each file that uses it, with a link, and what each line does.
6. **What it protects and does not protect**, its limits, its failures, the known attacks.
7. **The common mistakes:** the wrong form, marked inside its block, then the right one and why.
8. **What the project could have used**, with a link to the decision.
9. **Five exercises**, from recall to reasoning, with their answers in `<details>`.
10. **The primary sources**, each with one line on what it brings.

The reader answers the exercises with the page alone.
