# DoD – Développeurs R (Backend / Data / Scripts)
## Qualité du code

- [ ] Les docstrings / commentaires sont créés ou mis à jour pour toutes les fonctions impactées
- [ ] ~~Le code est formaté avec formatR et/ou styler~~
- [ ] Le code est découpé en fonctions simples, testables (TUs) et cohérentes (1 fonction = 1 tâche)
- [ ] Aucune fonction ne dépasse 150 lignes (limite à définir)
- [ ] Aucun code nouvellement créé est dupliqué (DRY)
- [ ] N’utilise pas de grepl dans un filter() pour filtrer une dataframe (préférer str_detect() ou équivalent)
- [ ] ~~Les conventions de nommage du projet sont respectées~~

## Tests & stabilité

- [ ] ~~Les tests unitaires (testthat) sont créés pour les nouvelles fonctions~~
- [ ] ~~Les tests unitaires existants sont mis à jour si nécessaire~~
- [ ] ~~Tous les tests unitaires passent (Status : PASSED)~~
- [ ] ~~Les tests fonctionnels (TF) sont créés pour les nouvelles fonctionnalités~~
- [ ] ~~Les tests fonctionnels modifiés sont mis à jour~~
- [ ] ~~Tous les tests fonctionnels passent (Status : PASSED)~~
- [ ] ~~Le coverage des tests atteint le seuil attendu (seuil à définir, 80 % par défault) ~~

## Intégration & documentation

- [ ] Le README, wiki ou manuel utilisateur est mis à jour
- [ ] Les scripts R ou packages s’exécutent sans warnings inattendus
- [ ] Les dépendances R nécessaires sont déclarées et documentées
- [ ] Les outputs (dataframes, fichiers, logs…) sont conformes aux attentes

## Git & collaboration

- [ ] Les commits respectent la convention de nommage interne (ex : Conventional Commits)
- [ ] La MR/PR ne contient pas de fichiers inutiles (data temporaire, caches, .Rhistory…)
- [ ] Le changelog est mis à jour si le projet en utilise un


# DoD – Développeurs HTML / CSS / JavaScript (Frontend)
## Fonctionnel

- [ ] Les fonctionnalités implémentées répondent à la user story et aux critères d’acceptation
- [ ] L’UI/UX respecte les maquettes (Figma, XD…)
- [ ] Le site/app est responsive (mobile / tablette / desktop)
- [ ] Le rendu est cohérent entre les navigateurs majeurs (Chrome, Firefox, Edge, Safari)

## Qualité du code

- [ ] Le code HTML est valide (W3C validator)
- [ ] Le CSS suit une méthodologie (BEM, ITCSS, Tailwind conventions…)
- [ ] Le JS est découpé en modules/fonctions cohérentes
- [ ] Aucune duplication de code (DRY)
- [ ] Aucun console.log, code mort ou variable globale non maîtrisée
- [ ] Les bonnes pratiques de performance DOM / JS sont respectées

## Tests

- [ ] Tests unitaires créés ou mis à jour (Jest, Vitest…)
- [ ] Tests E2E mis à jour si nécessaire (Cypress, Playwright)
- [ ] Tous les tests passent (Status : PASSED)

## Sécurité

- [ ] Aucun contenu dangereux injecté (XSS, innerHTML non contrôlé)
- [ ] Les entrées utilisateurs sont validées côté client
- [ ] Les dépendances npm vulnérables sont mises à jour

## Performances

- [ ] Les images sont optimisées (WebP, compression)
- [ ] Le bundling/minification fonctionne (Vite, Webpack, …)
- [ ] Aucun blocage du main thread (éviter longues boucles, DOM lourd)
- [ ] Lazy loading des assets nécessaires

## Intégration & documentation

- [ ] Le README du projet est mis à jour si la fonctionnalité le nécessite
- [ ] Les scripts npm nécessaires sont documentés
- [ ] La PR/MR contient une description claire et des screenshots si utile

## Git & collaboration

- [ ] Les commits respectent la convention interne (ex : Conventional Commits)
- [ ] Les fichiers générés (dist/, .cache, node_modules/) ne sont pas ajoutés à la PR
- [ ] La branche est à jour avec main / dev avant merge
