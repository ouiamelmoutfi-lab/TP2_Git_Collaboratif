# DevOps — Lab 2 · Workflow Git collaboratif

Copie de consultation du [projet publié](https://github.com/KOSYSH/mon-projet-collaboratif). Les captures proviennent de la démonstration de ce projet.

[Énoncé MLIAEdu](https://mliaedu.toubkalit.com/student/courses/16/labs/420) · [Dépôt GitHub](https://github.com/KOSYSH/mon-projet-collaboratif)

Deux copies locales simulent deux développeurs sur la même application JavaScript. Les captures du terminal intégré de VS Code rejouent les étapes à partir des commits du lab.

## 1 à 4 — Préparer le projet et publier `main`

Créer le dépôt GitHub avec un README, relier la copie locale à `origin`, puis récupérer `main` avant de publier le premier `app.js`.

**Figure 01 — Configuration Git et historique initial dans le terminal intégré de VS Code.** Dans le terminal VS Code, le lien vers le dépôt distant apparaît avec les deux premiers commits, l’un pour le README et l’autre pour l’application.

![Configuration Git et historique initial dans le terminal intégré de VS Code](captures/01-vscode-initial.png)

**Figure 02 — Dépôt GitHub avant les branches de fonctionnalité.** La page GitHub montre la branche `main` et les deux fichiers de départ.

![Dépôt GitHub avant les branches de fonctionnalité](captures/02-github-main-initial.png)

## 5 à 7 — Créer les branches et simuler deux développeurs

Dév 1 ajoute `saluer(nom)` sur `feature/salutation`. Dév 2 clone le dépôt dans un dossier distinct et ajoute `compterMots(texte)` sur `feature/compteur`.

**Figure 03 — Deuxième copie locale et exécution du compteur de mots dans VS Code.** Le terminal du second clone affiche sa branche et confirme que « Bonjour le monde » contient trois mots.

![Deuxième copie locale et exécution du compteur de mots dans VS Code](captures/03-vscode-dev2.png)

**Figure 04 — Branches locales et distantes dans le terminal intégré de VS Code.** Après `git fetch origin`, Dév 1 peut voir `origin/feature/compteur`. Le graphe montre que les deux fonctionnalités ont été développées à partir du même commit de `main`.

![Branches locales et distantes dans le terminal intégré de VS Code](captures/04-vscode-branches.png)

## 8 — Provoquer et résoudre un conflit de fusion

La [PR du compteur](https://github.com/KOSYSH/mon-projet-collaboratif/pull/1) est fusionnée en premier afin que `main` contienne une modification concurrente. Dév 1 met à jour `main` avec `git pull --ff-only`, revient sur `feature/salutation` et lance `git merge main`.

**Figure 05 — Commandes git merge, git status et git diff montrant le conflit dans le terminal de VS Code.** Le statut `UU` et les marqueurs dans le diff signalent un conflit dans `app.js`. Les deux branches ont touché les mêmes lignes.

![Commandes git merge, git status et git diff montrant le conflit dans le terminal de VS Code](captures/05-vscode-conflit.png)

## 9 à 11 — Ouvrir, relire et fusionner les pull requests

La [PR de la salutation](https://github.com/KOSYSH/mon-projet-collaboratif/pull/2) cible `main` depuis `feature/salutation`. Les différences sont relues et les sorties sont vérifiées avec Node.js. Les deux clones sont simulés avec un seul compte GitHub. La revue est donc une auto-revue sans approbation indépendante.

**Figure 06 — Onglet Files changed de la pull request de salutation dans Chrome.** La différence montre la fonction `saluer` ajoutée et le compteur conservé après la résolution.

![Onglet Files changed de la pull request de salutation dans Chrome](captures/06-github-revue.png)

**Figure 07 — Pull request de salutation fusionnée sur GitHub dans Chrome.** GitHub confirme l’intégration dans `main` par un commit de fusion. L’historique du lab conserve les branches et leurs commits.

![Pull request de salutation fusionnée sur GitHub dans Chrome](captures/07-github-pr-fusionnee.png)

## 12 et 13 — Nettoyer et valider le résultat

Après vérification des fusions, supprimer uniquement les branches intégrées et synchroniser les deux copies avec `main`.

**Figure 08 — Historique Git final et résultat de node app.js dans VS Code.** L’historique affiche les deux commits de fusion. Le programme affiche les salutations d’Alice et de Bob ainsi que `Nombre de mots : 3`. La vérification finale confirme que les deux fonctionnalités sont présentes sur `main`.

![Historique Git final et résultat de node app.js dans VS Code](captures/08-vscode-validation.png)
