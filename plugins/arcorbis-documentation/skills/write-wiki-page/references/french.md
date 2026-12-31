# French prose

This file is for every page. A course also follows [academic.md](academic.md), which wins.

- **Present tense, active voice, sentences that follow from each other.** A sentence of ten words after another, without a link, reads like notes: join the cause and its effect.
- **Paragraphs for an explanation, a list for steps or for things of one kind.** No bold to underline an idea.
- **Tutoiement in a maintenance guide and in a user guide only:** « Lance la commande », « tu vois ». An architecture page and a decision are impersonal.
- **Every sentence has a sure subject** (owner, 2026-12-30). A pronoun takes up the subject of the sentence before, and only when no other noun of its gender and number stands between them. Otherwise write the noun again: the repetition is wanted.

  | Write | Not |
  |---|---|
  | Un nom de domaine s'écrit de la feuille vers la racine. Les parties de ce nom s'appellent des étiquettes, et un point sépare deux étiquettes. | Un nom s'écrit de la feuille vers la racine, et ses parties, les étiquettes, sont séparées par des points. |
  | Les programmes omettent souvent le point final. | On l'omet souvent, et il existe toujours. |
  | Rien n'annonçait la panne. | Rien ne le disait. |

- **« Ce », « cela » and « rien » do not carry a sentence alone:** « cette règle », « ce retard ». « On » is not a way to hide who acts.
- **No sentence to guess:** « Le prix se lit au même endroit », « Le reste suit ». State the fact.
- **A passage is clear without going back up the page** (owner, 2026-12-30). A reader opens a section in the middle, on a phone. Tell the events in their order: who does what, then what follows from it. Say again in a few words what a term of another section means.

  | Write | Not |
  |---|---|
  | La réponse passe en 10 ms sur une connexion ouverte depuis un moment. Elle est lente seulement quand la connexion vient de s'ouvrir. Linux donne alors à cette connexion une petite zone d'attente de 16 Ko, le tampon. La réponse remplit ce tampon, et les octets qui n'y entrent pas sont jetés. | C'est la rencontre de la réponse avec une connexion neuve qui coûte, et la proposition sur la fenêtre sûre la prévoit. |

- **Name the actor.** A person or a running program acts. A file, a setting or a document contains, lists or describes: « Terraform lit le fichier et crée la zone », not « le fichier crée la zone ».
- **Plain words.** « pour », not « afin de » ; « utiliser », not « tirer parti de ». No metaphor, no image, no praise: « puissant », « robuste », « simplement » go away.
- **No filler.** « Il est important de noter que », « en effet », « bien évidemment », a conclusion that repeats the page.
- **No mark of generated text.** The skill `humanizer-fr` lists them: « ce n'est pas X, c'est Y », a last line that repeats, three items by habit, a dash as a link. Run it on the text before the write.
- **State facts.** Give the number, the name, the message. « rapide » becomes « 40 ms ».
- **One term per concept**, on every page. Define it where it first appears.
- **English stays** for identifiers, commands, messages of a program and terms without a common French word: *runner*, *rebase*, *tunnel*, *commit*. Put the term in italics once, with its meaning, then write it plain.

| Write | Not |
|---|---|
| dépôt | repository, repo |
| conteneur | container |
| clé d'accès (*passkey*) | passkey alone |
| sauvegarde | backup |
| restauration | restore |
| jeton | token |
| pare-feu | firewall |
| serveur mandataire (*proxy*) | proxy alone, at the first use |
| condensat (*hash*) | hash alone, at the first use |
| mise à jour | update, upgrade |

- **Typography.** « guillemets français », a space before `:`, `;`, `?` and `!`, accents on capital letters, sentence case in titles. Straight quotes in code.
- **Titles** are what a reader searches: « Restaurer une copie », not « La résurrection des données ».
- **Numbers** in French form: `1 234,5`, `40 %`, `10 Gio`.
