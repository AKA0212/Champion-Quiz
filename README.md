# Le Grand Plateau

Un jeu de quiz façon plateau télé pour **s'entraîner seul** sur ses cours. Chacun y charge ses propres questions.

Le candidat a **une minute** pour valider **cinq blocs**. Chaque bonne réponse allume un bloc, et une erreur ne fait pas perdre les blocs déjà gagnés. Si les cinq blocs sont allumés avant la fin du temps, c'est gagné. Sinon, le résultat est le nombre de blocs validés.

Le grand écran affiche la question dans un bandeau, le score cumulé, les blocs, le chrono et le nombre de questions restantes.

**▶ Jouer en ligne : https://aka0212.github.io/Champion-Quiz/**

Le jeu tient en un seul fichier, `index.html`. Il n'y a rien à installer.

## Lancer le jeu chez soi

**Sur votre ordinateur :** téléchargez le dépôt (bouton vert « Code » puis « Download ZIP »), décompressez-le et ouvrez `index.html` dans votre navigateur (Chrome, Firefox, Edge ou Safari).

**Votre propre copie en ligne avec GitHub Pages :** faites un *fork* du dépôt, allez dans *Settings*, puis *Pages*. Choisissez *Deploy from a branch*, puis la branche `main` et le dossier `/ (root)`. Le jeu sera ensuite accessible à l'adresse `https://<votre-compte>.github.io/Champion-Quiz/`.

Une connexion Internet sert seulement à charger les polices. Le jeu fonctionne aussi sans connexion, avec une police de secours.

## Comment jouer

1. Dans l'écran de réglages, entrez le nom du candidat.
2. Chargez vos questions : importez un fichier CSV ou JSON, ou collez-les dans la zone de texte. Quelques questions d'exemple sont chargées au départ pour essayer le jeu.
3. Cliquez sur **Lancer la manche**, puis sur **Top départ !** (ou appuyez sur Espace).

Il existe trois sortes de questions :

| Sorte de question | Comment répondre |
|---|---|
| À choix (A, B, C, D, ou Vrai/Faux) | Cliquez la réponse, ou tapez 1 à 4 ou A à D |
| À réponse courte | Tapez la réponse, puis Entrée. Les accents, majuscules, articles et petites fautes de frappe sont tolérés. |
| À développer (2 ou 3 phrases) | Réfléchissez, puis appuyez sur Entrée pour voir la réponse modèle. Le chrono se met en pause, et vous dites vous-même si vous l'aviez : **O** (oui) ou **F** (non). |

**P** passe la question. Le bouton **Plein écran** est utile pour projeter le jeu.

### Réglages

- **Temps** : 60 secondes par défaut. Augmentez-le si vos questions demandent de longues réponses.
- **Blocs à valider** : 5 par défaut, de 1 à 10.
- **Points par bonne réponse** : 10 par défaut. Chaque question peut aussi avoir ses propres points.
- **Entraînement sans présentateur** : case cochée par défaut. Décochez-la si un présentateur valide les réponses ouvertes à voix haute (touches O et F).
- **Mélanger l'ordre des questions** et **Effets sonores**.

Les réglages et les questions sont gardés dans le navigateur d'une visite à l'autre.

## Ajouter ses propres questions

Le dépôt ne contient pas de questions : chacun prépare les siennes, en **CSV** (tableur) ou en **JSON**. Les boutons « Copier le modèle CSV » et « Copier le modèle JSON » de l'écran de réglages donnent un point de départ.

### En CSV (Excel, LibreOffice, Google Sheets)

Une ligne d'en-tête, puis une question par ligne. Le séparateur peut être `;` ou `,`.

```csv
theme;question;A;B;C;D;reponse;points
Géographie;Capitale du Canada ?;Toronto;Ottawa;Montréal;Québec;B;10
Histoire;Année de la prise de la Bastille ?;;;;;1789;20
Génie logiciel;Technique pour remanier le code sans changer son comportement ?;;;;;Refactorisation|Refactoring;
```

| Colonne | Rôle |
|---|---|
| `theme` | Affiché au-dessus de la question (facultatif) |
| `question` | Le texte de la question |
| `A` à `D` | Les choix. Laissez-les vides pour une question ouverte. |
| `reponse` | Une lettre (A à D), un numéro (1 à 4), ou le texte de la réponse |
| `points` | Facultatif. Sinon, les points par défaut s'appliquent. |
| `explication` | Facultatif. Affichée après la réponse. |
| `type` | Facultatif. Mettez `long` pour forcer une question à développer. |

Depuis Excel, enregistrez au format **CSV UTF-8** pour garder les accents.

### En JSON

```json
[
  {
    "theme": "Vrai ou faux",
    "question": "Il existe un processus logiciel idéal pour tous les projets.",
    "choix": ["Vrai", "Faux"],
    "reponse": "Faux",
    "explication": "Le bon processus dépend du contexte."
  },
  {
    "question": "Auteur de l'article sur le modèle en cascade ?",
    "reponse": "Winston Royce|Royce"
  },
  {
    "theme": "Trois phrases",
    "question": "Expliquez pourquoi un changement d'exigence coûte cher en cascade.",
    "reponse": "Chaque phase s'appuie sur la précédente...",
    "type": "long"
  }
]
```

### Conseils

- **Plusieurs réponses acceptées :** séparez-les par `|`, par exemple `Refactorisation|Refactoring`. La première est celle qui s'affiche.
- **Réponses numériques** (années, nombres) : elles doivent être exactes, aucune faute n'est tolérée.
- **Questions à développer :** une réponse de plus de 60 caractères, ou qui contient un retour à la ligne, devient automatiquement une question à développer.
- Dans l'écran de réglages, le jeu indique combien de questions sont prêtes et signale les erreurs, comme une réponse introuvable parmi les choix.

## Contribuer

Les suggestions et corrections du jeu sont les bienvenues : ouvrez une issue ou proposez une pull request.
