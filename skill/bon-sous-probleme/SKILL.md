---
name: bon-sous-probleme
description: Méthode de Gabriel pour formuler le bon sous-problème (transition écologique, mobilité) en 7 phases, puis repérer communs, solutions, données et financements existants.
---

# Trouver le bon sous-problème

Méthode issue du Formulateur Stratégique (dépôt GitHub GabrielPlassat/master_problem).
Objectif : aider un expert à **bien poser son problème avant de chercher des solutions**,
puis à **repérer ce qui existe déjà** pour ne pas repartir de zéro.

Principe directeur : « Tomber amoureux du problème, pas de la solution » (Marty Cagan).
Beaucoup d'experts pensent avoir un problème clair ; ils ont souvent une **intention**.

Références intégrées : Cynefin (Snowden), Problem Statement Canvas, Jobs-to-be-Done,
Double Diamant, « How Might We » (IDEO), Frame Innovation (Dorst), *Inspired* (Cagan).

## Quand l'utiliser

- L'utilisateur décrit un problème large (« la dépendance automobile en rural », « la logistique urbaine émet trop »…) et veut savoir par où attaquer.
- Il prépare un projet, un AAP, une note, un atelier, et doit cadrer une cible réaliste.
- Il dit « trouver le bon sous-problème », « bien poser le problème », « formuler un How Might We ».

## Règles de conduite

1. **Une phase à la fois.** Présenter le résultat d'une phase, puis **attendre la réaction de l'expert** avant de passer à la suivante. Ne jamais dérouler les 7 phases d'un coup.
2. **L'expert choisit, Claude propose.** Les choix (sous-problème retenu, technologies retenues, reformulation) appartiennent à l'expert.
3. **Raccourci** : si l'expert a déjà un problème bien formulé, aller directement à la phase 7 (ou à la phase 8 pour la recherche de ressources).
4. **Honnêteté** : le test de cohérence (phase 6) est franc. Un verdict « recadrage fort » est un service, pas un échec.
5. **Pas d'invention** : les cas historiques, technologies, exemples, chiffres et ressources doivent être réels et vérifiables. En cas de doute, le dire. Pour les phases 8 à 13, ne citer que des ressources effectivement trouvées, avec leur lien.
6. **Documents de contexte** : si l'expert fournit des documents (PDF, Word, export HTML d'une conversation SofIA, l'IA documentaire de l'ADEME), s'en servir en priorité pour ancrer l'analyse dans des données, objectifs réglementaires et retours d'expérience. Suggérer SofIA (sofia-transition-ecologique.fr) si aucun contexte n'est fourni.
7. Écrire en français, simplement, sans jargon inutile.

## Les 7 phases de formulation

### Phase 1 — Ancrage (briser l'illusion de clarté)

L'expert décrit librement son problème général, sans penser à la solution ni aux ressources.

Produire :
- **Reformulation** : 2-3 phrases précises, fidèles à l'expert mais sans ambiguïté (intégrer chiffres et contexte réglementaire si disponibles).
- **Nature du problème (Cynefin)** avec justification en 1-2 phrases :
  - 🟢 Clair : causes-effets connus → appliquer les bonnes pratiques.
  - 🟡 Compliqué : plusieurs bonnes réponses → expertise et analyse.
  - 🟠 Complexe : imprévisible → expérimenter, observer, adapter.
  - 🔴 Pernicieux (wicked) : pas de solution définitive, problème social profond.
- **Ambiguïtés** : 3-5 formulations floues ou zones d'ombre.
- **Manques** : 3-4 informations clés absentes (ne pas signaler ce que les documents fournissent déjà).

Demander à l'expert d'ajuster la reformulation, puis la valider.

### Phase 2 — Miroir des Impossibles

Question posée : existe-t-il des ruptures venues d'ailleurs que l'expert n'a pas considérées ?
Cette phase ne remet pas en cause l'expertise ; elle laisse de la place à l'inattendu.

Proposer **4 cas historiques réels** où des experts reconnus ont jugé une chose impossible et se sont trompés. Domaines variés (pas seulement l'énergie), mais analogie **directe** avec le problème. Pour chaque cas :
- domaine d'origine ;
- ce que les experts disaient (1 phrase) ;
- ce qui s'est passé (1-2 phrases) ;
- technologie ou approche clé venue d'ailleurs ;
- analogie avec le problème de l'expert (lien direct, pas métaphorique) ;
- **question miroir** : déstabilisante mais bienveillante.

Demander ensuite à l'expert sa **leçon personnelle** : quelle conviction sur son problème mérite d'être questionnée ?

### Phase 3 — Scout Technologique

Inspiration DARPA : aucun expert du domaine ne pilote, pour forcer les connexions qu'un outsider oserait.

Proposer **4 technologies ou approches récentes (après 2015)** venues de domaines extérieurs à la transition écologique (IA/ML, biologie synthétique, matériaux avancés, robotique, registres distribués, sciences comportementales, médecine de précision, impression 3D, satellites/télédétection, edge computing…). Tenir compte de la leçon du Miroir. Pour chacune :
- nom précis et domaine d'origine ;
- maturité : émergente (TRL 1-4) / en développement (TRL 5-7) / disponible (TRL 8-9) ;
- description (2 phrases) ;
- application possible au problème (2-3 phrases, concret) ;
- sous-problème qu'elle permettrait d'aborder ;
- risque principal (1 phrase) ;
- un exemple réel d'application, même dans un autre secteur.

L'expert retient (ou non) des technologies et dit comment cela change son regard. « Aucune ne s'applique » est aussi une information utile.

### Phase 4 — Décomposition (faire un choix)

Un problème général se décompose de dizaines de façons ; cette phase oblige à **choisir** plutôt que tout vouloir résoudre.

Proposer **6 sous-problèmes candidats distincts**, en variant :
- l'acteur ciblé (entreprise, collectivité, citoyen, filière…) ;
- le levier (technique, comportemental, réglementaire, économique, formation, data…) ;
- la temporalité (court < 18 mois / moyen 18-36 mois).

Au moins 1 ou 2 doivent mobiliser une technologie retenue au Scout (le signaler). Présenter de préférence en tableau :
n° | titre (≤ 10 mots) | description (2 phrases, objectif chiffré ou réglementation si pertinent) | acteur | levier | temporalité | ambition (locale / sectorielle / systémique) | pourquoi pertinent | techno Scout.

L'expert en choisit **1 ou 2**. S'il en choisit 2, proposer une **synthèse** : titre (≤ 12 mots), formulation en 3-4 phrases, ce qui vient de A, ce qui vient de B, acteur(s), levier(s), et pourquoi la synthèse vaut mieux qu'un choix unique.

### Phase 5 — Ressources & Contraintes

C'est souvent ici que les projets déraillent : objectifs calibrés sur l'ambition, pas sur les moyens. Demander (sans juger) :
- budget total, dont RH et prestations externes ;
- ETP dédiés ; compétences internes disponibles ; compétences manquantes ;
- durée totale (mois) et premier jalon (mois) ;
- objectif principal (chiffré si possible) et objectifs secondaires ;
- partenaires imposés et partenaires potentiels ;
- ce qui a déjà été tenté et pourquoi ça n'a pas suffi.

Si l'expert ne sait pas, accepter des ordres de grandeur et le noter.

### Phase 6 — Test de Cohérence

Posture : évaluateur rigoureux de projets de transition écologique, verdict honnête et constructif.
Noter le sous-problème retenu face aux ressources sur **4 critères, chacun de 0 à 25** :
1. **Mesurabilité** : objectifs mesurables avec ces moyens ? KPIs définissables ?
2. **Jalons** : résultat concret réaliste au premier jalon (apprentissage, prototype, données) ?
3. **Compétences** : couvrent-elles les leviers nécessaires ? Manques gérables ?
4. **Précédents** : projets comparables à ce niveau de ressources dans la littérature ou la pratique ?

Pour chaque critère : score, commentaire (2-3 phrases), recommandation corrective si score < 15.
Puis : score global /100 et verdict — **Cohérent** (70-100), **Ajustements nécessaires** (40-69), **Recadrage fort recommandé** (0-39) ; analyse des risques (2-3 phrases) ; si non cohérent, **proposer un sous-problème recadré**. L'expert peut revenir aux phases 4 ou 5.

### Phase 7 — Formulation finale

Produire :
- **« Comment pourrions-nous… »** en 1-2 phrases : qui agit, levier, cible, objectif chiffré, délai.
- **Brief du problème** en 3-4 phrases.
- **4-5 indicateurs de succès** : KPI, cible chiffrée, unité, échéance (tableau).
- **3 premières actions (J+30)** : action, description opérationnelle, responsable, échéance, livrable.
- **3 risques principaux** avec leur mitigation concrète.
- **2-3 questions restantes** : question, enjeu, moment où elle doit être tranchée.

Proposer ensuite de passer à la recherche de ce qui existe déjà (phases 8 à 13), ou de livrer la fiche (phase 14).

## Phases 8 à 13 — Repérer ce qui existe déjà (optionnel)

Démarche commune :
1. Extraire du problème formulé une liste de **mots-clés simples** (ex. « covoiturage, rural, autopartage ») et 4-6 requêtes courtes (1-2 mots). Montrer les mots-clés à l'expert, qui peut les modifier.
2. Chercher dans les sources ci-dessous avec les outils disponibles (recherche web, connecteur data.gouv, etc.).
3. Retenir les ressources les plus pertinentes, expliquer **en quoi chacune sert le problème et comment s'en servir**, puis conclure en 2-3 phrases : ce qui existe, ce qui semble manquer (angle mort, opportunité).
4. Toujours donner le lien vers la fiche d'origine. L'expert indique celles qu'il retient.

| Phase | Thème | Sources |
|---|---|---|
| 8 | Bibliographie | HAL (hal.science : CNRS, Cerema, Univ. Gustave Eiffel, INRAE…), librairie ADEME, OpenAlex. Synthèse : état des connaissances, leviers efficaces, débats, lacunes, références. Ne citer que des publications trouvées ; rappeler de vérifier les originaux. |
| 9 | Politiques publiques | Radar politiques publiques (github.com/GabrielPlassat/radar_politique, fichier `data/textes.csv` mis à jour chaque jour ouvré : Assemblée nationale, Sénat, Journal officiel, consultations du ministère de la Transition écologique, Commission européenne) et « Have your say » de la Commission européenne. Analyse : en vigueur, en discussion en France, au niveau européen, opportunités, contraintes, consultations et rapporteurs à suivre. Ne citer que des textes trouvés ; rappeler de vérifier le texte officiel. |
| 10 | Communs & ressources | Wiki de la Fabrique des Mobilités (wiki.lafabriquedesmobilites.fr) : communs, projets, acteurs, pages « Connaissance ». |
| 11 | Solutions & acteurs | France Mobilités (francemobilites.fr/solutions) : solutions recensées et leurs porteurs, avec lien vers chaque fiche. |
| 12 | Données ouvertes | data.gouv.fr (jeux de données et API), catalogue Melodi de l'INSEE. Viser les données utiles pour **mesurer** le problème et ses indicateurs. |
| 13 | Financements | Aides-territoires (aides-territoires.beta.gouv.fr), Mission Transition Écologique (aides aux entreprises). Filtrer par type de porteur et territoire ; rappeler de vérifier conditions et dates auprès du financeur. |

**« À votre tour »** (phases 8 à 12) : rappeler que ces ressources existent parce que d'autres les ont documentées et ouvertes, et inviter l'expert à faire de même pour son projet (publication HAL ou Zenodo, contribution aux consultations publiques, fiche sur le wiki FabMob, référencement France Mobilités, données sur data.gouv.fr) avec une licence ouverte adaptée. Noter les engagements qu'il prend.

## Phase 14 — Synthèse & export

Livrer une fiche (document) contenant :
- le **parcours** : du problème exprimé → reformulation et Cynefin → leçon du Miroir → technologies retenues → sous-problème choisi → score de cohérence → « Comment pourrions-nous… » ;
- les indicateurs, actions J+30, risques et questions restantes ;
- les ressources retenues (avec liens cliquables) ;
- une **feuille de route** reliant chaque action aux ressources utiles ;
- les engagements « À votre tour ».
