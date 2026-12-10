# 🧩 Skill Claude « Trouver le bon sous-problème »

La méthode du Formulateur Stratégique, sous forme de **Skill** pour Claude :
pas besoin de déployer l'application Streamlit ni d'avoir une clé API.
Il suffit de l'ajouter à son compte Claude, puis de dire par exemple :

> *« Aide-moi à trouver le bon sous-problème sur la dépendance automobile en zone rurale. »*

Claude déroule alors la méthode **une phase à la fois**, en attendant vos réactions :

1. Ancrage (reformulation, nature du problème selon Cynefin, ambiguïtés, manques)
2. Miroir des Impossibles
3. Scout Technologique
4. Décomposition en 6 sous-problèmes, choix de 1 ou 2
5. Ressources & Contraintes
6. Test de Cohérence (score sur 100)
7. Formulation finale « Comment pourrions-nous… », indicateurs, actions J+30, risques

Puis, en option : bibliographie, politiques publiques (Parlement, Gouvernement, Europe), communs (wiki de la Fabrique des Mobilités), solutions
(France Mobilités), données ouvertes, financements, et une fiche de synthèse.

## Installer la Skill dans Claude

1. Téléchargez le fichier [`bon-sous-probleme.zip`](bon-sous-probleme.zip) (bouton « Download raw file »).
2. Dans Claude : **Personnaliser → Skills → « + » → Créer une skill → Importer une skill**,
   puis choisissez le ZIP.
3. Activez la Skill. L'exécution de code doit être activée dans les réglages de Claude.

La Skill suit le format ouvert *Agent Skills* : elle fonctionne aussi dans Claude Code
(dossier `.claude/skills/`) et dans d'autres outils compatibles.

## Skill ou application ?

| | Skill | Application Streamlit |
|---|---|---|
| Installation | 2 minutes, dans son compte Claude | Déploiement + clé API |
| Formulation (phases 1 à 7) | ✅ identique | ✅ |
| Recherche de ressources (phases 8 à 13) | Par recherche web : plus rapide, moins exhaustive | Lit les catalogues complets (France Mobilités, wiki FabMob, Aides-territoires…) |
| Sauvegarde / reprise | Dans la conversation | Fichier JSON |

## ⚠️ À savoir

- C'est une **aide à la réflexion**, pas une étude : vérifiez les cas historiques, les technologies
  et les chiffres proposés, ainsi que les conditions des aides auprès des financeurs.
- La Skill ne contient que du texte (aucun script) : vous pouvez tout lire avant de l'installer.
- Initiative personnelle de Gabriel Plassat. Les mentions de l'ADEME, de SofIA ou d'autres
  organismes renvoient à des ressources publiques et n'impliquent pas de validation de leur part.

## Licence

La Skill est sous licence [Creative Commons Attribution - Partage dans les mêmes conditions 4.0
(CC BY-SA 4.0)](LICENSE) : vous pouvez la réutiliser, l'adapter (à l'énergie, au bâtiment, à l'eau…)
et la partager, y compris commercialement, **à condition** :
- de **citer l'auteur** : *« Méthode “Trouver le bon sous-problème”, Gabriel Plassat — github.com/GabrielPlassat/master_problem »* ;
- de **diffuser vos versions modifiées sous la même licence**, pour qu'elles restent ouvertes à leur tour.

Vous l'avez adaptée ou améliorée ? Ouvrez une *issue* ou une *pull request* sur ce dépôt.
