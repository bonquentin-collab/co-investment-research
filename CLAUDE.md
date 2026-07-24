# Projet : note technique sur les mécanismes de co-investissement

## Objectif final
Produire un unique fichier `output/co-investment-schemes.md` : une note technique,
précise et pédagogique (mais qui reste technique — pas de vulgarisation excessive),
sur les mécanismes de co-investissement associant investisseurs privés (business
angels, VC) et fonds publics ou semi-publics.

## Définition de « terminé » — critères de fin de tâche
La tâche n'est terminée QUE si `output/co-investment-schemes.md` remplit TOUS
les critères suivants. Vérifie explicitement chaque case avant de t'arrêter :

- [ ] Section 1 — Typologie des mécanismes : fonds de co-investissement dédiés
      (ex. Angel CoFund britannique), facilités de co-investissement de type EIF,
      schémas de matching (ex. logique TBAN), co-investissement direct État-investisseur,
      garanties vs. prise de participation directe.
- [ ] Section 2 — Logique économique : pourquoi co-investir plutôt que subventionner
      ou garantir seul (effet de levier, signal de qualité du deal-flow porté par
      l'investisseur privé, alignement d'intérêts, asymétrie d'information).
- [ ] Section 3 — Effets observés, appuyés sur des sources identifiées : volume
      d'investissement additionnel, additionnalité réelle, survie/croissance des
      entreprises bénéficiaires, effets de « crowding out » ou « crowding in » du
      capital privé.
- [ ] Section 4 — Limites et faiblesses : biais de sélection, risque de capture par
      des acteurs déjà bien connectés, difficulté de mesure de l'additionnalité,
      hétérogénéité des résultats selon les pays, limites méthodologiques des
      études elles-mêmes (causalité vs corrélation, absence de groupe de contrôle).
- [ ] Section 5 — Bibliographie : chaque source listée avec type (étude académique /
      rapport institutionnel / évaluation officielle), auteur ou institution, année,
      et un statut : [Vérifiée - recoupée] / [Vérifiée - source unique] / [Non vérifiable].

Règle absolue : toute affirmation empirique (chiffre, résultat d'étude, effet causal)
doit être rattachée à une source identifiable. Si elle n'a pas pu être recoupée par
une deuxième source, elle doit être signalée explicitement comme non confirmée
plutôt que présentée comme un fait établi. Aucune estimation inventée ne doit
apparaître sans être signalée comme telle.

## Méthode de travail
1. Décompose le sujet en sous-thèmes (par mécanisme, par pays/juridiction, ou par
   type d'effet étudié) et délègue la recherche documentaire en parallèle au
   sous-agent `chercheur-thematique`, un sous-agent par sous-thème.
2. Avant d'intégrer une affirmation chiffrée ou un résultat d'étude dans le
   document, fais-la valider par le sous-agent `verificateur-sources`.
3. Avant de considérer une section comme terminée, fais-la challenger par le
   sous-agent `critique` (angles morts, contre-arguments, limites méthodologiques).
4. Une fois les sections validées et challengées, confie l'assemblage final au
   sous-agent `redacteur-pedagogique`.
5. Style : technique mais pédagogique — définir chaque terme technique la première
   fois qu'il apparaît, illustrer chaque mécanisme abstrait par un exemple concret
   et sourcé, ne pas reléguer les limites en fin de document uniquement (les
   indiquer aussi juste après chaque mécanisme présenté).
6. N'écris `output/co-investment-schemes.md` qu'une fois tous les critères de la
   checklist ci-dessus remplis. Arrête-toi ensuite — ne poursuis pas au-delà.

## Contexte (pour information, ne pas dupliquer inutilement dans le document)
Ce travail s'inscrit dans une réflexion plus large sur le financement des
start-ups et scale-ups en Europe (accréditation des business angels, dette
venture, ETCI). Le document ne doit pas se limiter au cas européen si des
schémas pertinents existent ailleurs (ex. Enterprise Investment Scheme / SEIS
au Royaume-Uni, dispositifs asiatiques), mais doit rester centré sur le
mécanisme de co-investissement lui-même plutôt que sur la fiscalité incitative
prise isolément.
