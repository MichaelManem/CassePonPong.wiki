# Guide d'utilisation de Git

Ce guide vous expliquera comment utiliser Git pour gérer vos projets et collaborer avec d'autres développeurs.

## Étape 1 : Installer Git

Avant de commencer, assurez-vous d'avoir installé Git sur votre ordinateur. Vous pouvez le télécharger et l'installer à partir du site Web officiel : [https://git-scm.com/downloads](https://git-scm.com/downloads)

## Étape 2 : Configurer Git

Après avoir installé Git, configurez votre nom d'utilisateur et votre adresse e-mail en utilisant les commandes suivantes :

```
git config --global user.name "Votre nom"
git config --global user.email "votre.email@example.com"
```

## Étape 3 : Cloner un dépôt existant

Pour cloner un dépôt existant sur GitHub ou tout autre hébergeur de dépôt Git, utilisez la commande `git clone` suivie de l'URL du dépôt :

```
git clone https://github.com/user/repo.git
```

Cela créera une copie locale du dépôt sur votre ordinateur.

## Étape 4 : Créer un nouveau dépôt

Pour créer un nouveau dépôt, commencez par créer un nouveau dossier pour votre projet et naviguez vers ce dossier dans le terminal. Ensuite, utilisez la commande `git init` pour initialiser un nouveau dépôt Git :

```
mkdir mon_projet
cd mon_projet
git init
```

## Étape 5 : Ajouter et valider des fichiers

Pour ajouter des fichiers à votre dépôt, utilisez la commande `git add` :

```
git add fichier1.txt fichier2.txt
```

Vous pouvez également utiliser `git add .` pour ajouter tous les fichiers du répertoire courant.

Après avoir ajouté les fichiers, créez un commit avec la commande `git commit` :

```
git commit -m "Message de commit"
```

## Étape 6 : Pousser les modifications sur un dépôt distant

Avant de pouvoir pousser vos modifications sur un dépôt distant, vous devez ajouter l'URL du dépôt distant à votre configuration Git. Utilisez la commande `git remote add` :

```
git remote add origin https://github.com/user/repo.git
```

Une fois que le dépôt distant est configuré, utilisez la commande `git push` pour pousser vos modifications :

```
git push -u origin main
```

## Étape 7 : Tirer les modifications depuis un dépôt distant

Pour mettre à jour votre dépôt local avec les modifications du dépôt distant, utilisez la commande `git pull` :

```
git pull origin main
```

## Étape 8 : Créer et changer de branche

Pour créer une nouvelle branche et basculer sur cette branche, utilisez les commandes `git branch` et `git checkout` :

```
git branch ma_nouvelle_branche
git checkout ma_nouvelle_branche
```

Vous pouvez également utiliser la commande `git checkout` avec l'option `-b` pour créer et basculer sur une nouvelle branche en une seule étape :

```
git checkout -b ma_nouvelle_branche
```

## Étape 9 : Fusionner les branches

Pour fusionner une branche dans une autre, basculez d'abord sur la branche dans laquelle vous souhaitez fusionner les modifications. Par exemple, si vous voulez fusionner la branche `ma_nouvelle_branche` dans la branche `main`, commencez par basculer sur la branche `main` :

```
git checkout main
```

Ensuite, utilisez la commande `git merge` pour fusionner la branche :

```
git merge ma_nouvelle_branche
```

Si des conflits surviennent lors de la fusion, vous devrez les résoudre manuellement en éditant les fichiers concernés, puis en ajoutant et en validant à nouveau les fichiers résolus.

## Étape 10 : Supprimer une branche

Pour supprimer une branche locale, utilisez la commande `git branch` avec l'option `-d` :

```
git branch -d ma_nouvelle_branche
```

Pour supprimer une branche distante, utilisez la commande `git push` avec l'option `--delete` :

```
git push origin --delete ma_nouvelle_branche
```

## Étape 11 : Gérer les conflits

Lorsque vous travaillez avec d'autres personnes sur un projet, il peut arriver que des conflits se produisent lors de la fusion des modifications. Lorsqu'un conflit se produit, Git marque les fichiers concernés avec des marqueurs de conflit, indiquant les sections en conflit.

Pour résoudre un conflit, ouvrez les fichiers concernés dans un éditeur de texte et recherchez les marqueurs de conflit, qui ressemblent à ceci :

```
<<<<<<< HEAD
Code dans la branche actuelle
=======
Code dans la branche en conflit
>>>>>>> ma_nouvelle_branche
```

Éditez le fichier pour résoudre le conflit, en supprimant les marqueurs de conflit et en conservant le code que vous souhaitez garder. Ensuite, ajoutez et validez les fichiers résolus :

```
git add fichier_resolu.txt
git commit -m "Conflit résolu"
```

Cela mettra à jour le commit de fusion en cours avec les modifications résolues.

## Étape 12 : Utiliser un fichier `.gitignore`

Le fichier `.gitignore` est un fichier texte utilisé pour indiquer à Git les fichiers ou dossiers qui ne doivent pas être suivis et inclus dans votre dépôt. Il est particulièrement utile pour exclure les fichiers temporaires, les fichiers de configuration spécifiques à l'environnement de développement, les fichiers de build ou les fichiers contenant des informations sensibles.

Voici comment créer et utiliser un fichier `.gitignore` :

1. Créez un fichier nommé `.gitignore` à la racine de votre dépôt (si ce n'est pas déjà fait).

2. Ouvrez le fichier `.gitignore` dans un éditeur de texte.

3. Ajoutez des règles pour les fichiers ou dossiers que vous souhaitez ignorer, en plaçant chaque règle sur une nouvelle ligne.

Voici quelques exemples de règles courantes à ajouter à un fichier `.gitignore` :

- **Fichiers temporaires et de sauvegarde**

  ```
  *~
  .*.swp
  .DS_Store
  ```

- **Fichiers de configuration de l'éditeur de texte ou de l'IDE**

  ```
  .vscode/
  .idea/
  *.suo
  *.user
  *.userprefs
  ```

- **Dossiers de dépendances et de build**

  ```
  node_modules/
  dist/
  build/
  ```

- **Fichiers de journalisation**

  ```
  *.log
  logs/
  ```

- **Fichiers de configuration secrets**

  ```
  .env
  secrets.json
  ```

Assurez-vous de personnaliser les règles en fonction des besoins spécifiques de votre projet et de votre environnement de développement.

Une fois que vous avez créé et configuré votre fichier `.gitignore`, ajoutez-le et validez-le dans votre dépôt :

```
git add .gitignore
git commit -m "Ajout du fichier .gitignore"
```

Cela permettra à Git d'ignorer les fichiers et dossiers spécifiés lors de l'ajout et de la validation des fichiers, les gardant ainsi hors de votre dépôt.

## Questions / Réponses

### Pourquoi on utilise des branches nommées main et develop ?

Sur GitHub, l'utilisation des branches `main` (des fois appelée `master`) et `develop` est une convention courante basée sur le modèle de branching appelé "Git Flow". Ce modèle a été développé pour faciliter la gestion des projets avec plusieurs développeurs et pour gérer efficacement les versions et les déploiements du code.

Voici quelques raisons pour lesquelles les gens utilisent ces deux branches :

1. **Séparation des environnements de développement et de production :** La branche `main` représente généralement l'état actuel de la production, c'est-à-dire le code qui est déployé et utilisé par les utilisateurs finaux. La branche `develop` sert de branche de développement intégrée, où les fonctionnalités et les correctifs sont développés, testés et intégrés avant d'être fusionnés dans la branche `main`.

2. **Organisation et clarté :** L'utilisation de deux branches distinctes aide à garder le code propre et organisé. Les développeurs savent que la branche `main` contient le code de production stable et que la branche `develop` est destinée au développement de nouvelles fonctionnalités et à la résolution de bugs.

3. **Simplification du processus de version :** Dans le cadre du Git Flow, lorsqu'une version doit être créée, une branche de version est créée à partir de la branche `develop`. Cette branche de version permet de préparer la prochaine version en mettant à jour les numéros de version, en corrigeant les derniers bugs et en effectuant d'autres tâches liées à la préparation de la version. Une fois la version prête, elle est fusionnée dans la branche `main` et une étiquette de version est créée.

4. **Réduction des conflits :** L'utilisation de différentes branches pour différentes parties du processus de développement permet de réduire les conflits et de faciliter la résolution des problèmes lorsque plusieurs développeurs travaillent sur le même projet.

5. **Facilitation des revues de code et des tests :** Les nouvelles fonctionnalités et les correctifs sont généralement développés dans des branches séparées basées sur la branche `develop`. Une fois qu'ils sont prêts, ils sont fusionnés dans la branche `develop` via des pull requests. Cela permet de réaliser des revues de code approfondies et des tests d'intégration avant que le code ne soit fusionné dans la branche `main`.

En résumé, l'utilisation des branches `main` et `develop` est une pratique courante car elle offre une structure claire et organisée pour la gestion des projets, en séparant les différents environnements et en facilitant la collaboration entre les développeurs.