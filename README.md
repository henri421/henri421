# Ingénieur en structure et développeur d'outils de calcul

Je développe des logiciels de calcul de structures en travaillant en binôme avec l'IA : je conçois, je vérifie les formules et les résultats, l'IA m'aide à écrire le code et les tests. Chaque formule cite sa source et chaque outil est vérifié sur des cas de référence.

## Aedificium : des outils de calcul aux Eurocodes

[Aedificium](https://henri421.github.io/WebAedificium/) regroupe des outils de calcul de structures selon les Eurocodes, pensés pour le bureau d'études :

- **Bases et actions (EN 1990, EN 1991)** : combinaisons d'actions, équilibre statique, neige et vent, silos.
- **Béton (EN 1992)** : sections en flexion composée, poutres continues, poteaux élancés, poinçonnement, bielles-tirants, ancrages, enrobages.
- **Acier (EN 1993)** : sections, flambement, déversement, assemblages soudés et boulonnés.
- **Géotechnique (EN 1997)** : blindages, fondations superficielles, fondations profondes, stabilité de talus.

**Pas de boîte noire.** Chaque calcul montre ses étapes : les formules, les coefficients et leur origine, les valeurs intermédiaires et l'article de la norme appliqué. Chaque outil produit une note de calcul que l'on peut relire et refaire à la main.

Tous les calculs tournent dans le navigateur et aucune donnée ne quitte le poste. Les projets se rangent par dossier et par élément. La plupart des outils traitent les deux générations d'Eurocodes : on passe de l'une à l'autre d'un clic, sans ressaisir les données.

**La suite grandit régulièrement.** De nouveaux outils arrivent, et ceux qui existent gagnent en fonctionnalités au fil des projets : export Excel et CSV, notes de calcul imprimables, gestion des projets, schémas à l'échelle, export des résultats vers d'autres logiciels…

## En parallèle : Ossature, une application de calcul aux éléments finis

Je développe aussi une application de calcul aux éléments finis pour l'analyse des structures : poutres, coques et volumes, calcul non linéaire (plasticité, grands déplacements, contact), assemblages boulonnés et soudés. Le moteur de calcul est écrit en Python et l'interface en TypeScript, React et Three.js. L'application tourne en local.

Ici non plus, pas de boîte noire : le moteur est validé sur des cas de référence publiés, et chaque formule cite sa source.

L'étape suivante est la vérification aux Eurocodes, directement sur les résultats du modèle, pour relier les deux projets.

## Comment je travaille

- Une source pour chaque formule (norme, ouvrage, page, équation).
- Des cas de référence publiés pour valider chaque élément et chaque outil.
- Aucun résultat inventé : une fonction pas encore faite est affichée comme non disponible.
