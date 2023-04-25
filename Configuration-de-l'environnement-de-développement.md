Dans cette section, vous apprendrez comment configurer votre environnement de développement pour travailler sur le projet CassePonPong. Suivez les étapes ci-dessous pour installer les outils requis, cloner le dépôt et configurer le projet.

## 1. Installer Node.js et npm

CassePonPong est développé en TypeScript et utilise Phaser comme framework de développement de jeux. Pour travailler sur ce projet, vous devez d'abord installer Node.js et npm (Node Package Manager) sur votre machine.

- Téléchargez et installez la dernière version LTS (Long Term Support) de Node.js à partir du site officiel : https://nodejs.org/.
- Vérifiez que Node.js et npm sont correctement installés en ouvrant une invite de commandes ou un terminal et en exécutant les commandes suivantes :

```
node -v
npm -v
```

Ces commandes doivent afficher les versions installées de Node.js et npm.

## 2. Installer TypeScript

TypeScript est un langage de programmation qui étend JavaScript en ajoutant des types. Pour travailler sur CassePonPong, vous devez installer TypeScript globalement sur votre machine. Exécutez la commande suivante dans votre terminal ou invite de commandes :

```
npm install -g typescript
```

Vérifiez que TypeScript est correctement installé en exécutant :

```
tsc -v
```

Cette commande doit afficher la version installée de TypeScript.

## 3. Cloner le dépôt

Pour cloner le dépôt CassePonPong sur votre machine locale, exécutez la commande suivante dans votre terminal ou invite de commandes :

```
git clone https://github.com/MichaelManem/CassePonPong.git
```

Cela créera un dossier nommé `CassePonPong` contenant les fichiers du projet.

## 4. Installer les dépendances du projet

Accédez au dossier `CassePonPong` et installez les dépendances requises pour le projet en exécutant la commande suivante :

```
cd CassePonPong
npm install
```

Cela installera Phaser et d'autres dépendances nécessaires pour le développement.

## 5. Installer un éditeur de code

Il est recommandé d'utiliser un éditeur de code avec un bon support pour TypeScript, comme Visual Studio Code. Téléchargez et installez Visual Studio Code à partir du site officiel : https://code.visualstudio.com/.

## 6. Extensions recommandées pour Visual Studio Code

Pour faciliter le développement avec TypeScript et Phaser, il est recommandé d'installer les extensions suivantes pour Visual Studio Code :

- **TypeScript** : Support amélioré pour le langage TypeScript.
- **Prettier** : Formatage automatique du code pour une meilleure lisibilité.
- **ESLint** : Analyse statique du code pour détecter les problèmes et les erreurs de style.
- **Phaser Snippets** : Snippets de code pour le développement avec Phaser.

## 7. Lancer le projet

Pour lancer le projet en mode développement, exécutez la commande suivante dans votre terminal ou invite de commandes :

```
npm run dev
```

Cela lancera un serveur de développement local et ouvrira votre navigateur par défaut à l'adresse `http://localhost:8080/`. Vous dev