# Gitignore


Non, il n'est pas recommandé de pousser le dossier `node_modules` sur GitHub. Ce dossier contient toutes les dépendances de votre projet, qui peuvent être facilement installées à l'aide de la commande `npm install`. Étant donné que le dossier `node_modules` peut être volumineux et que les dépendances peuvent être installées à partir du fichier `package.json`, il est inutile d'inclure ce dossier dans votre dépôt.

Pour éviter d'inclure le dossier `node_modules` dans votre dépôt, créez un fichier `.gitignore` à la racine de votre projet, s'il n'existe pas déjà. Dans ce fichier, ajoutez la ligne suivante :

```
node_modules/
```

Cela indiquera à Git d'ignorer le dossier `node_modules` lors de l'ajout et de la validation des fichiers. Une fois que vous avez ajouté cette ligne, le dossier `node_modules` ne sera plus poussé sur GitHub.

N'oubliez pas de valider et pousser le fichier `.gitignore` lui-même pour que cette configuration soit prise en compte par Git.

En plus d'ignorer le dossier `node_modules`, vous pouvez également configurer Git pour ignorer d'autres types de fichiers ou dossiers spécifiques à votre projet ou à votre environnement de développement. Voici quelques exemples de configurations courantes à ajouter à votre fichier `.gitignore` :

1. **Fichiers de configuration de l'éditeur de texte ou de l'IDE**

   Certains éditeurs de texte ou environnements de développement intégrés (IDE) créent des fichiers de configuration spécifiques qui ne devraient pas être poussés sur le dépôt. Par exemple, pour ignorer les fichiers de configuration de Visual Studio Code, ajoutez ceci à votre `.gitignore` :

   ```
   .vscode/
   ```

2. **Fichiers temporaires et de sauvegarde**

   Certains éditeurs de texte ou systèmes d'exploitation créent des fichiers temporaires ou de sauvegarde qui ne devraient pas être poussés sur le dépôt. Pour ignorer les fichiers temporaires courants, ajoutez ceci à votre `.gitignore` :

   ```
   *~
   .*.swp
   .DS_Store
   ```

3. **Fichiers de build et de distribution**

   Les fichiers générés lors de la compilation ou de la distribution de votre projet, tels que les fichiers JavaScript compilés à partir de TypeScript ou les fichiers minifiés, ne doivent généralement pas être poussés sur le dépôt. Pour ignorer les fichiers de build et de distribution courants, ajoutez ceci à votre `.gitignore` :

   ```
   dist/
   build/
   ```

4. **Fichiers de journalisation**

   Les fichiers de journalisation générés par votre application ou votre serveur ne doivent généralement pas être poussés sur le dépôt. Pour ignorer les fichiers de journalisation courants, ajoutez ceci à votre `.gitignore` :

   ```
   *.log
   logs/
   ```

5. **Fichiers de configuration secrets**

   Les fichiers contenant des informations sensibles, telles que des clés API, des mots de passe ou des informations d'authentification, ne doivent jamais être poussés sur un dépôt. Pour ignorer les fichiers de configuration secrets, ajoutez ceci à votre `.gitignore` :

   ```
   .env
   secrets.json
   ```

Ces exemples sont des configurations courantes pour différents types de projets. Adaptez ces configurations en fonction de vos besoins et de votre environnement de développement spécifiques.

# How to push

Pour pousser votre code sur GitHub, vous devez suivre les étapes suivantes en utilisant les commandes Git. Je vais vous guider à travers chaque étape avec une explication simple de chaque commande.

1. **Vérifiez l'état de votre dépôt local**

   Utilisez la commande `git status` pour voir les fichiers qui ont été modifiés, ajoutés ou supprimés. Cette commande vous donnera également des informations sur la branche sur laquelle vous travaillez.

   ```
   git status
   ```

2. **Ajoutez les fichiers modifiés, nouveaux et/ou supprimés à l'index**

   Utilisez la commande `git add` pour ajouter les fichiers que vous souhaitez pousser sur GitHub. Pour ajouter tous les fichiers modifiés, nouveaux et supprimés, utilisez `git add .`. Le `.` signifie "tous les fichiers du répertoire courant et des sous-répertoires".

   ```
   git add .
   ```

3. **Validez les modifications**

   Utilisez la commande `git commit` pour créer un nouveau commit avec les modifications que vous avez ajoutées à l'index. Cette commande doit être suivie d'une option `-m` et d'un message de commit entre guillemets. Le message de commit devrait décrire brièvement les modifications que vous avez apportées.

   ```
   git commit -m "Description des modifications apportées"
   ```

4. **Tirez les modifications du dépôt distant**

   Avant de pousser vos modifications, il est recommandé de tirer les modifications éventuelles du dépôt distant pour éviter les conflits. Utilisez la commande `git pull` suivie du nom du dépôt distant (généralement `origin`) et du nom de la branche (généralement `main` ou `master`).

   ```
   git pull origin main
   ```

   *Si des conflits surviennent lors de cette étape, vous devrez les résoudre manuellement en éditant les fichiers concernés, puis en ajoutant et en validant à nouveau les fichiers résolus.*

5. **Poussez les modifications vers le dépôt distant**

   Utilisez la commande `git push` suivie du nom du dépôt distant (généralement `origin`) et du nom de la branche pour pousser vos modifications vers GitHub.

   ```
   git push origin main
   ```

En suivant ces étapes, vos modifications seront poussées sur GitHub. Si vous rencontrez des problèmes lors de l'exécution de ces commandes, vérifiez que vous êtes connecté à GitHub avec vos identifiants et que vous avez les autorisations nécessaires pour pousser les modifications vers le dépôt concerné.

Voici une version réécrite et étape par étape du guide sur l'utilisation de Git à partir du lien que vous avez fourni :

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