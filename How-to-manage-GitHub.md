# Gestion et utilisation de GitHub pour les développeurs ayant déjà configuré Git

Ce guide vous expliquera comment utiliser et gérer un projet sur GitHub pour les développeurs ayant déjà configuré Git. Vous y découvrirez les informations utiles et les bonnes pratiques à adopter pour tirer le meilleur parti de cette plateforme.

## 1. Création d'un dépôt

Un dépôt (repository) est un espace de stockage pour votre projet. Pour créer un nouveau dépôt sur GitHub, connectez-vous à votre compte, cliquez sur le bouton "+" en haut à droite et sélectionnez "New repository". Donnez un nom à votre dépôt, choisissez s'il doit être public ou privé et ajoutez éventuellement une description. Cliquez sur "Create repository" pour créer le dépôt.

## 2. Cloner un dépôt existant

Pour commencer à travailler sur un projet, vous devez cloner le dépôt sur votre machine locale. Trouvez l'URL du dépôt sur la page GitHub du projet et exécutez la commande suivante dans votre terminal ou invite de commandes :

```
git clone <URL_du_dépôt>
```

## 3. Créer et basculer entre les branches

Les branches sont utilisées pour développer des fonctionnalités isolément les unes des autres. La branche principale par défaut s'appelle généralement `main`. Pour créer une nouvelle branche et y basculer, exécutez :

```
git checkout -b <nom_de_la_branche>
```

Pour basculer entre les branches existantes, utilisez :

```
git checkout <nom_de_la_branche>
```

## 4. Commit et push de vos modifications

Après avoir effectué des modifications dans votre code, ajoutez les fichiers modifiés à l'index en utilisant :

```
git add <fichier> ou git add .
```

Ensuite, validez vos modifications avec un message de commit descriptif :

```
git commit -m "Message de commit"
```

Pour envoyer vos modifications sur GitHub, utilisez la commande `push` :

```
git push origin <nom_de_la_branche>
```

## 5. Pull request

Les pull requests sont utilisées pour proposer des modifications à un dépôt et demander leur fusion. Pour créer une pull request, allez sur la page du dépôt GitHub, cliquez sur l'onglet "Pull requests" et cliquez sur "New pull request". Sélectionnez la branche source et la branche cible, puis cliquez sur "Create pull request". Ajoutez un titre et une description pour expliquer vos modifications, puis soumettez la demande.

## 6. Fusionner les pull requests

Pour fusionner une pull request, examinez les modifications proposées, effectuez éventuellement des tests et des revues de code. Si tout est satisfaisant, cliquez sur "Merge pull request" et confirmez la fusion.

## 7. Gérer les conflits

Les conflits peuvent survenir lors de la fusion de pull requests ou en travaillant sur des branches. Résolvez les conflits en modifiant manuellement les fichiers concernés, puis ajoutez et validez les modifications résolues.

## 8. Utiliser des étiquettes et des jalons

Les étiquettes (labels) et les jalons (milestones) sont utilisés pour organiser et hiérarchiser les problèmes (issues) et les pull requests. Utilisez-les pour catégoriser et prioriser les tâches, ainsi que pour attribuer des responsabilités aux membres de l'équipe.

## 9. Collaborer avec les Issues

Les Issues sont un moyen de suivre les tâches, les bugs et les améliorations pour votre projet. Utilisez-les pour discuter des problèmes, assigner des responsabilités et planifier le travail. Pour créer une issue, allez sur la page du dépôt GitHub, cliquez sur l'onglet "Issues" et cliquez sur "New issue". Remplissez le titre et la description, ajoutez des étiquettes et des jalons, et attribuez l'issue à un ou plusieurs membres de l'équipe.

## 10. Utiliser les projets GitHub

Les projets GitHub sont un outil de gestion de projet intégré à GitHub. Utilisez-les pour organiser et prioriser les tâches en utilisant des tableaux Kanban. Pour créer un nouveau projet, allez sur la page du dépôt GitHub, cliquez sur l'onglet "Projects" et cliquez sur "New project". Donnez un nom et une description à votre projet, choisissez un modèle de tableau (ou créez un tableau vide), puis ajoutez des colonnes et des cartes pour représenter les différentes étapes de votre processus de développement.

## 11. Garder votre fork à jour

Si vous avez forké un dépôt et que vous souhaitez le maintenir à jour avec le dépôt d'origine, ajoutez le dépôt d'origine en tant que "remote" :

```
git remote add upstream <URL_du_dépôt_d'origine>
```

Pour récupérer les dernières modifications du dépôt d'origine, utilisez :

```
git fetch upstream
```

Ensuite, fusionnez les modifications dans votre branche locale :

```
git merge upstream/main
```

Enfin, poussez les modifications dans votre fork sur GitHub :

```
git push origin main
```

## 12. Bonnes pratiques

Voici quelques bonnes pratiques à adopter sur GitHub :

- Utilisez des messages de commit clairs et descriptifs.
- Gardez la taille des pull requests gérable et concentrez-vous sur une seule fonctionnalité ou correction par pull request.
- Faites régulièrement des revues de code et donnez des retours constructifs à vos collègues.
- Utilisez des branches pour isoler les fonctionnalités et les correctifs.
- Utilisez des étiquettes, des jalons et des projets pour organiser et prioriser votre travail.
- Réagissez rapidement aux Issues et aux pull requests.
- Documentez votre projet avec des fichiers README, des wikis et des commentaires dans le code.

En suivant ces conseils et en adoptant ces bonnes pratiques, vous serez en mesure de gérer et d'utiliser efficacement un projet sur GitHub.


## Questions / Réponses

### Je veux sécuriser ma branche pour que seule les pull request impact, comment faire ?

Pour empêcher les push directs sur une branche spécifique telle que `develop` tout en autorisant les pull requests, vous devez mettre en place des règles de protection des branches dans votre dépôt GitHub. Voici comment procéder :

1. Connectez-vous à votre compte GitHub et accédez au dépôt concerné.

2. Cliquez sur l'onglet "Settings" (Paramètres) dans la barre de navigation supérieure du dépôt.

3. Dans le menu latéral gauche, cliquez sur "Branches".

4. Sous "Branch protection rules" (Règles de protection des branches), cliquez sur "Add rule" (Ajouter une règle).

5. Dans le champ "Branch name pattern" (Motif de nom de branche), saisissez le nom de la branche que vous souhaitez protéger, par exemple `develop`.

6. Cochez la case "Require pull request reviews before merging" (Exiger des revues de pull request avant de fusionner). Cela empêchera les push directs et obligera les contributeurs à créer des pull requests pour apporter des modifications à la branche protégée.

7. Configurez d'autres options de protection de branche si nécessaire, comme "Require status checks to pass before merging" (Exiger que les vérifications de statut réussissent avant de fusionner) ou "Include administrators" (Inclure les administrateurs) pour appliquer les règles aux administrateurs du dépôt.

8. Cliquez sur "Create" (Créer) pour enregistrer la règle de protection de branche.

Une fois la règle de protection de branche en place, les contributeurs ne pourront plus pousser directement leurs modifications sur la branche `develop`. Au lieu de cela, ils devront créer des pull requests pour que leurs modifications soient examinées et fusionnées dans la branche protégée.