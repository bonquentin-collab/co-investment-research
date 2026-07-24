# Comment lancer ce projet

## Prérequis
- Claude Code installé (`npm install -g @anthropic-ai/claude-code`), et un
  compte Claude avec accès à Claude Code.
- Le dossier `co-investment-research/` copié sur votre ordinateur, avec sa
  structure intacte (le sous-dossier `.claude/agents/` doit rester à la racine
  du projet — c'est là que Claude Code va chercher les sous-agents).

## Lancement
Ouvrez un terminal, placez-vous dans le dossier, puis lancez Claude Code :

```bash
cd co-investment-research
claude
```

Une fois la session ouverte, collez le prompt suivant :

```
Lis attentivement CLAUDE.md à la racine du projet. Ta tâche est de produire
le document output/co-investment-schemes.md en respectant strictement tous
les critères de complétion qui y sont listés. Décompose le sujet en
sous-thèmes et utilise en parallèle le sous-agent chercheur-thematique pour
la recherche documentaire, verificateur-sources pour valider chaque
affirmation chiffrée, critique pour challenger chaque section avant de la
considérer comme terminée, et redacteur-pedagogique pour assembler la
version finale. Ne termine la tâche que lorsque tous les critères de la
checklist de CLAUDE.md sont remplis. Si un point ne peut être vérifié,
signale-le explicitement dans le document plutôt que de l'omettre ou de
l'inventer.
```

Claude Code devrait ensuite travailler de façon autonome (recherche web,
appels aux sous-agents, auto-critique, rédaction), en vous demandant votre
autorisation avant certaines actions (accès web, écriture de fichiers) selon
vos réglages de permissions. C'est normal et volontaire : c'est le point où
vous gardez un contrôle sur ce que fait l'agent — ne le désactivez pas pour
ce type de tâche à enjeu.

## Variante non interactive (facultatif)
Si vous préférez lancer la tâche et la laisser tourner sans repasser par le
mode conversationnel, Claude Code propose un mode non interactif (flag `-p` /
« print mode »). Vérifiez la syntaxe exacte dans votre version installée
(`claude --help`) avant de l'utiliser, car elle a pu évoluer entre versions.

## Ce que vous devez vérifier vous-même à la fin
Même avec les garde-fous intégrés (sous-agent de vérification, sous-agent
critique, règle « pas d'affirmation non sourcée »), ce dispositif réduit le
risque d'erreur mais ne l'élimine pas. Avant tout usage professionnel du
document produit :
- Contrôlez vous-même les sources marquées [Vérifiée - source unique] ou
  [Non vérifiable].
- Vérifiez les chiffres et dates cités, en particulier ceux qui vous
  serviront dans un travail officiel.
- Gardez un œil sur la section « limites » : c'est celle où un modèle a le
  plus tendance à rester trop consensuel si on ne le pousse pas à contredire
  ses propres conclusions — d'où le sous-agent `critique` dédié.

## Structure du projet
```
co-investment-research/
├── CLAUDE.md                          # Objectif, critères de fin de tâche, méthode
├── README.md                          # Ce fichier
├── .claude/
│   └── agents/
│       ├── chercheur-thematique.md    # Recherche documentaire par sous-thème
│       ├── verificateur-sources.md    # Vérification des affirmations chiffrées
│       ├── critique.md                # Contradicteur / limites méthodologiques
│       └── redacteur-pedagogique.md   # Assemblage du document final
└── output/
    └── co-investment-schemes.md       # Généré par Claude Code à la fin
```
