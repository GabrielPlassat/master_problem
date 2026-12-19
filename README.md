# 🌿 Formulateur Stratégique — Transition Écologique

Outil Streamlit qui aide un expert à **bien poser son problème** avant de chercher des solutions,
puis à **repérer ce qui existe déjà** (communs, solutions, acteurs, données ouvertes) pour ne pas
repartir de zéro.

---

## 📐 Les 14 phases

| Phase | Nom | Ce qu'elle fait |
|-------|-----|-----------------|
| 1 | Ancrage | Décrire le problème, avec des documents (PDF, Word, rapport SofIA) |
| 2 | Miroir des Impossibles | Cas historiques où les experts se sont trompés |
| 3 | Scout Technologique | Technologies venues d'autres domaines |
| 4 | Décomposition | Choisir un sous-problème |
| 5 | Ressources & Contraintes | Budget, équipe, délais, objectifs |
| 6 | Test de Cohérence | Le sous-problème est-il à votre portée ? |
| 7 | Formulation Finale | « Comment pourrions-nous… », indicateurs, risques |
| 8 | Bibliographie | Synthèse bibliographique à partir de [HAL](https://hal.science) (CNRS, Cerema, Université Gustave Eiffel, INRAE…), de la [librairie ADEME](https://librairie.ademe.fr) et d'[OpenAlex](https://openalex.org) : état des connaissances, leviers efficaces, débats, lacunes, références |
| 9 | Politiques Publiques | Textes en vigueur et en discussion qui concernent le problème : Assemblée nationale, Sénat, Journal officiel, consultations du ministère, Commission européenne, via le [Radar politiques publiques](https://github.com/GabrielPlassat/radar_politique) et « Have your say ». Analyse : opportunités, contraintes, consultations et rapporteurs à suivre |
| 10 | Communs & Ressources | Communs, projets, acteurs et connaissances du [wiki de la Fabrique des Mobilités](https://wiki.lafabriquedesmobilites.fr) |
| 11 | Solutions & Acteurs | Solutions recensées par [France Mobilités](https://www.francemobilites.fr/solutions) et leurs porteurs |
| 12 | Données Ouvertes | Jeux de données et API de [data.gouv.fr](https://www.data.gouv.fr), catalogue [Melodi de l'INSEE](https://catalogue-donnees.insee.fr) |
| 13 | Financements | Aides publiques ouvertes : [Aides-territoires](https://aides-territoires.beta.gouv.fr) (≈ 3 000 aides) et [Mission Transition Écologique](https://mission-transition-ecologique.beta.gouv.fr) (aides aux entreprises), filtrées par type de porteur et territoire |
| 14 | Synthèse & Export | Le parcours réalisé (du problème exprimé aux financements), les ressources retenues, une feuille de route avec liens vers chaque ressource, et une fiche Word avec liens cliquables |

Chaque phase comporte un encadré **« ℹ️ À propos de cette étape »** : description, objectifs,
outils et ressources utilisés.

Dans les phases 8 à 13, l'outil extrait des mots-clés du problème (modifiables), présélectionne les
fiches correspondantes dans chaque source, puis Claude choisit les plus pertinentes et explique
comment s'en servir. Cochez **Retenir** pour les garder dans la fiche finale.

**Contribuer à son tour** : aux phases Bibliographie, Politiques publiques, Communs, Solutions et Données
ouvertes, un encadré « À votre tour » rappelle que ces ressources existent parce que d'autres les ont
documentées et ouvertes, et invite à faire de même pour son projet (publication sur HAL ou Zenodo,
contribution aux consultations publiques, fiche sur le wiki de la
Fabrique des Mobilités, référencement France Mobilités, données sur data.gouv.fr), avec la licence
ouverte adaptée. Les engagements cochés apparaissent dans la synthèse, la feuille de route et la fiche Word.

**Conseil** : des mots simples séparés par des virgules (*covoiturage, rural, autopartage*) donnent
les meilleurs résultats. Une expression longue est découpée automatiquement en mots.

## ✍️ Vous avez déjà un problème bien formulé ?

Dès l'accueil, le bouton **« Saisir mon problème »** mène à l'étape 7. Collez-y votre problème
(et, si vous le souhaitez, son contexte et vos indicateurs), puis lancez directement la recherche
de communs, solutions, acteurs et données ouvertes, sans passer par les phases 1 à 6.

## 🧩 Utiliser la méthode directement dans Claude (Skill)

Pas envie de déployer l'application ? La méthode existe aussi en **Skill Claude**, à installer en
2 minutes dans son compte : voir le dossier [`skill/`](skill/) (licence CC BY-SA 4.0).

## 💾 Sauvegarder et reprendre

- **💾 Sauvegarder ma progression** (en bas de chaque page et dans la barre latérale) télécharge un
  fichier `.json` avec tout votre travail.
- **📂 Reprendre un travail** (barre latérale) : déposez-y ce fichier, il vous ramène à l'étape où
  vous étiez, par exemple directement au problème formulé en phase 7.
- Le fichier **« Exporter en JSON »** de l'étape 7 est aussi accepté : vous reprenez au problème
  formulé, prêt pour la recherche de ressources.
- Les phases déjà atteintes sont cliquables dans la barre latérale pour revenir en arrière.

---

## 🚀 Déploiement sur Streamlit Cloud

1. Sur [share.streamlit.io](https://share.streamlit.io), connectez ce dépôt et choisissez `app.py`.
2. Dans **Settings → Secrets**, ajoutez la clé de l'API Claude :
   ```toml
   ANTHROPIC_API_KEY = "sk-ant-..."
   ```
3. Cliquez sur **Deploy**.

Pour la phase Financements, ajoutez aussi votre clé Aides-territoires (gratuite : créez un compte
sur aides-territoires.beta.gouv.fr, puis « Mes paramètres → Ma clé API ») :
```toml
AIDES_TERRITOIRES_API_KEY = "votre-clé"
```
Sans cette clé, seules les aides Mission Transition Écologique sont cherchées.

Option : le wiki de la Fabrique des Mobilités n'accepte que les robots autorisés. L'outil utilise
par défaut le nom autorisé 'à demander à gabriel'. S'il change, ajoutez dans les secrets :
```toml
WIKI_USER_AGENT = "nouveau-nom"
```

## 📁 Fichiers

| Fichier | Rôle |
|---------|------|
| `app.py` | L'application (toutes les phases) |
| `sources.py` | La connexion au wiki, à France Mobilités, à data.gouv.fr, à l'INSEE, à Aides-territoires et à Mission Transition Écologique |
| `requirements.txt` | Les bibliothèques Python nécessaires |

## ⚠️ Limites à connaître

- Les sources sont rechargées au plus une fois par jour (mise en cache). Le catalogue France
  Mobilités pèse environ 15 Mo : la première recherche prend quelques secondes de plus.
- La présélection repose sur des mots-clés : une fiche mal décrite peut être manquée. Ajustez les
  mots-clés si les résultats semblent incomplets.
- **France Mobilités** demande que tout site qui expose ses données indique, par une balise
  `<link rel="canonical">`, l'URL de la page d'origine sur francemobilites.fr. L'outil ajoute cette
  balise (vers https://www.francemobilites.fr/solutions) sur les pages qui affichent leurs
  solutions, et chaque solution renvoie vers sa fiche d'origine.
- **Aides-territoires** : les données sont sous Licence Ouverte 2.0 ; l'outil cite la source et la date
  de consultation. Les aides visent surtout les collectivités. Vérifiez toujours les conditions et dates
  auprès du financeur.
- **Mission Transition Écologique** : l'outil lit la liste des aides affichée sur le site, qui n'est pas
  une API officielle documentée et peut changer.
- **Bibliographie** : la synthèse est rédigée par Claude à partir des titres et résumés, en citant
  uniquement les publications trouvées. Vérifiez les publications originales avant de les citer.
  La base documentaire du Cerema (CeremaDoc) n'offre pas d'accès simple : les publications du Cerema
  sont cherchées dans sa collection HAL.
- Les pages « Connaissance » du wiki sont repérées par leur type de page (elles sont rangées dans la
  catégorie « Référentiel »).

---

## 📚 Références intégrées

Cynefin (Snowden), Problem Statement Canvas, Jobs-to-be-Done, Double Diamant, « How Might We » (IDEO),
Frame Innovation (Dorst), *Inspired* (Cagan).
