# Projet : analyse du problème (ou non) des scale-up en Europe

## Objectif final
Produire un unique fichier `output/scale-up-europe.md` : une analyse approfondie,
précise et pédagogique (mais qui reste technique — pas de vulgarisation excessive),
sur la question de savoir si l'Europe souffre réellement d'un problème structurel
de croissance de ses scale-up (passage de start-up à entreprise technologique de
grande taille), quelles en seraient les causes si le problème est avéré, et dans
quelle mesure ce diagnostic lui-même est solide.

## Définition de « terminé » — critères de fin de tâche
La tâche n'est terminée QUE si `output/scale-up-europe.md` remplit TOUS les
critères suivants. Vérifie explicitement chaque case avant de t'arrêter :

- [ ] Section 1 — Cadrage : définition opérationnelle de « scale-up », des
      indicateurs utilisés pour mesurer le phénomène (levées growth-stage,
      nombre de licornes/centaures, taux de maintien du siège en Europe), et
      identification des acteurs qui produisent le diagnostic dominant.
- [ ] Section 2 — Le diagnostic dominant, avec chiffres sourcés : écart de
      financement growth-stage Europe vs. États-Unis (et, si les données
      existent, Asie), évolution dans le temps, écart en nombre d'entreprises
      devenues des acteurs mondiaux.
- [ ] Section 3 — Comparaison intra-européenne : hétérogénéité entre
      Royaume-Uni, France, Allemagne, pays nordiques, Europe du Sud/Est — sur
      le financement, la fiscalité (stock-options notamment) et la mobilité
      des talents.
- [ ] Section 4 — Causes structurelles avancées : fragmentation des marchés de
      capitaux, faible participation des investisseurs institutionnels
      (fonds de pension, assureurs — contraintes réglementaires type Solvency
      II), faiblesse des marchés de sortie (IPO, absence de bourse
      technologique paneuropéenne profonde), fragmentation réglementaire et
      fiscale du marché unique. Pour chaque cause, indiquer immédiatement le
      niveau de preuve disponible (établi / plausible mais peu étayé /
      contesté).
- [ ] Section 5 — Contre-argumentaire et mise en question de la prémisse : la
      thèse du « problème des scale-up » est-elle elle-même bien établie, ou
      repose-t-elle en partie sur des sources produites par des acteurs ayant
      intérêt à la démontrer (associations de capital-risque, institutions
      publiques promouvant leurs propres dispositifs) ? Explications
      alternatives possibles (taille des marchés domestiques, préférences des
      fondateurs, culture du risque, définitions favorables aux comparaisons
      qui font ressortir un écart). Limites méthodologiques transverses
      (causalité vs corrélation, absence de groupe de contrôle, définitions
      non harmonisées de « scale-up »/« growth-stage » selon les sources).
- [ ] Section 6 — Réponses politiques existantes ou proposées (Scale-up Europe
      initiative, European Tech Champions Initiative/ETCI, InvestEU,
      recommandations des rapports Draghi et Letta de 2024, proposition de
      « 28e régime »), avec mention explicite du manque de recul disponible
      pour évaluer leurs effets à ce stade.
- [ ] Section 7 — Bibliographie : chaque source listée avec type (étude
      académique / rapport institutionnel / évaluation officielle / donnée de
      marché privée), auteur ou institution, année, et un statut :
      [Vérifiée - recoupée] / [Vérifiée - source unique] / [Non vérifiable],
      avec mention des conflits d'intérêt identifiés le cas échéant.

Règle absolue : toute affirmation empirique (chiffre, résultat d'étude, effet
causal) doit être rattachée à une source identifiable. Si elle n'a pas pu être
recoupée par une deuxième source, elle doit être signalée explicitement comme
non confirmée plutôt que présentée comme un fait établi. Aucune estimation
inventée ne doit apparaître sans être signalée comme telle. Tout point que
l'agent `critique` a maintenu comme non résolu doit apparaître comme tel dans
le document, pas comme un fait établi.

## Méthode de travail
1. Décompose le sujet en sous-thèmes (par cause structurelle, par pays/
   juridiction, ou par indicateur chiffré) et délègue la recherche en
   parallèle : `chercheur-thematique` pour les sous-thèmes thématiques,
   `comparateur-pays` pour les axes de comparaison internationale,
   `analyste-donnees` pour la réconciliation des séries chiffrées entre
   sources divergentes.
2. Avant d'intégrer une affirmation chiffrée ou un résultat d'étude dans le
   document, fais-la valider par le sous-agent `verificateur-sources`.
3. Fais intervenir le sous-agent `critique` tôt et souvent — sur les
   synthèses brutes autant que sur les sections rédigées — en commençant
   systématiquement par la remise en cause de la prémisse du sujet. Relaie
   ses objections précises vers l'agent concerné (`chercheur-thematique`,
   `comparateur-pays`, `analyste-donnees` ou `verificateur-sources`) et
   rapporte-lui la réponse pour qu'il juge si l'objection est levée ou doit
   être signalée comme non résolue dans le document.
   **Limites de la boucle (à respecter strictement) :** au plus 2 réponses
   par objection — si `critique` ne l'a pas levée après la deuxième réponse,
   elle est inscrite dans le document comme point non résolu, sans nouveau
   tour ; au plus 3 passages de `critique` par section ou synthèse ; une
   section dont plus aucune objection n'est ouverte est stable et n'est plus
   resoumise. Tiens à jour dans `output/objections.md` la liste des
   objections (agent visé, nombre de réponses, statut : levée / non résolue)
   pour savoir où en est chaque boucle.
4. Une fois les sections validées et challengées, confie l'assemblage final
   au sous-agent `redacteur-pedagogique`.
5. Style : technique mais pédagogique — définir chaque terme technique la
   première fois qu'il apparaît, illustrer chaque cause structurelle par un
   exemple concret et sourcé, ne pas reléguer les limites et contre-arguments
   en fin de document uniquement (les indiquer aussi juste après chaque
   élément du diagnostic présenté).
6. N'écris `output/scale-up-europe.md` qu'une fois tous les critères de la
   checklist ci-dessus remplis. Arrête-toi ensuite — ne poursuis pas au-delà.

## Contexte (pour information, ne pas dupliquer inutilement dans le document)
Ce travail s'inscrit dans la même réflexion que le projet co-investissement
(financement des start-ups et scale-ups en Europe, accréditation des business
angels, dette venture, ETCI), mais traite la question en amont : y a-t-il
réellement un problème de croissance des scale-up en Europe, et si oui de
quelle nature ? Le document ne doit pas se limiter au financement au sens
strict si d'autres facteurs structurels sont pertinents (fiscalité, mobilité
des talents, marchés de sortie, fragmentation réglementaire), mais doit
rester centré sur le diagnostic du problème lui-même plutôt que sur le détail
des mécanismes de financement (traités dans le projet co-investissement).
