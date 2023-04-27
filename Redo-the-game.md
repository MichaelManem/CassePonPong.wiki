Pour recréer le jeu décrit dans [l'article](https://iamschulz.com/writing-a-game-in-typescript/) en utilisant Phaser, vous pouvez suivre les étapes ci-dessous. Nous nous concentrerons sur les parties spécifiques au jeu, en supposant que vous avez déjà configuré un projet TypeScript avec Phaser comme décrit précédemment.

Le jeu consiste en un personnage (joueur) qui saute pour éviter les obstacles venant de la droite de l'écran. Voici les étapes pour créer ce jeu avec Phaser :

1. **Chargement des ressources**

   Dans la méthode `preload` de la classe `MainScene`, chargez les images pour le personnage et l'obstacle :

   ```typescript
   preload() {
     this.load.image('player', 'assets/player.png');
     this.load.image('obstacle', 'assets/obstacle.png');
   }
   ```

2. **Création des objets du jeu**

   Dans la méthode `create` de la classe `MainScene`, créez le personnage (joueur) et les obstacles en utilisant les images chargées précédemment. Ajoutez également la physique et les contrôles pour le joueur :

   ```typescript
   private player: Phaser.Physics.Arcade.Sprite;
   private obstacles: Phaser.Physics.Arcade.Group;

   create() {
     this.player = this.physics.add.sprite(100, 450, 'player');
     this.player.setCollideWorldBounds(true);

     this.obstacles = this.physics.add.group();

     // Contrôles
     this.input.keyboard.on('keydown-SPACE', () => {
       if (this.player.body.touching.down) {
         this.player.setVelocityY(-400);
       }
     });
   }
   ```

3. **Gestion des obstacles**

   Dans la méthode `update` de la classe `MainScene`, ajoutez la logique pour faire apparaître les obstacles de manière aléatoire et les déplacer vers la gauche. Supprimez les obstacles lorsqu'ils sont hors de l'écran :

   ```typescript
   private lastObstacleSpawnTime: number = 0;

   update(time: number, delta: number) {
     // Gérer les obstacles
     if (time - this.lastObstacleSpawnTime > 1500) {
       const obstacle = this.physics.add.sprite(800, 450, 'obstacle');
       this.obstacles.add(obstacle);
       obstacle.setVelocityX(-200);

       this.lastObstacleSpawnTime = time;
     }

     this.obstacles.getChildren().forEach((obstacle) => {
       if (obstacle.x < -obstacle.width) {
         this.obstacles.remove(obstacle);
         obstacle.destroy();
       }
     });
   }
   ```

4. **Détection des collisions**

   Pour détecter les collisions entre le joueur et les obstacles, ajoutez le code suivant à la fin de la méthode `create` :

   ```typescript
   this.physics.add.collider(this.player, this.obstacles, () => {
     // Logique de fin de jeu (par exemple, redémarrer la scène)
     this.scene.restart();
   });
   ```

En suivant ces étapes, vous devriez être en mesure de recréer le jeu décrit dans l'article en utilisant Phaser. Phaser simplifie certaines tâches, telles que la gestion des collisions et des entrées utilisateur, grâce à ses fonctionnalités intégrées.




---

# **ASSETS**

Here are some resources you could use for your TypeScript with Phaser game:

Player Assets

OpenGameArt.org - Platformer Assets: https://opengameart.org/content/platformer-art-deluxe
Kenney Assets - Platformer Characters: https://kenney.nl/assets/platformer-characters-1
itch.io - Game Assets: https://itch.io/game-assets/tag-2d
Enemy Assets

OpenGameArt.org - Enemy Assets: https://opengameart.org/content/enemy-collection-2d
Kenney Assets - Platformer Enemies: https://kenney.nl/assets/platformer-enemies
itch.io - Game Assets: https://itch.io/game-assets/tag-2d
Background Assets

OpenGameArt.org - 2D Game Backgrounds: https://opengameart.org/content/2d-game-backgrounds
Kenney Assets - Platformer Backgrounds: https://kenney.nl/assets/platformer-pack-redux
itch.io - Game Assets: https://itch.io/game-assets/tag-2d
Music and Sound Effects

Free Music Archive: https://freemusicarchive.org/
FreeSound: https://freesound.org/
Bensound: https://www.bensound.com/
Zapsplat: https://www.zapsplat.com/
Please note that while these resources offer free assets, make sure to check the licensing agreements for each resource to ensure that the assets can be used in your project without any legal issues.

---
# **CREATE GAME MENU**

To create a game menu in Phaser 3 using TypeScript, you can create a new scene that handles the menu UI and transitions to other game scenes.

First, you need to create a new TypeScript file for the menu scene, and define a new `MenuScene` class that extends the `Phaser.Scene` class:

```typescript
export class MenuScene extends Phaser.Scene {
    constructor() {
        super({ key: 'MenuScene' });
    }

    create() {
        // Add menu UI elements here
    }
}
```

In this code, we define a new `MenuScene` class that extends the `Phaser.Scene` class, and sets its key to `'MenuScene'`. We also define a `create` method that is called when the scene is created, and where we can add menu UI elements.

Next, you can add menu UI elements to the scene using Phaser's built-in UI components, such as buttons and text:

```typescript
create() {
    // Add background image
    this.add.image(0, 0, 'menu-background').setOrigin(0);

    // Add title text
    let title = this.add.text(this.cameras.main.width / 2, 100, 'My Game', { fontSize: '64px', color: '#fff' });
    title.setOrigin(0.5);

    // Add play button
    let playButton = this.add.text(this.cameras.main.width / 2, 300, 'Play', { fontSize: '32px', color: '#fff' });
    playButton.setOrigin(0.5);
    playButton.setInteractive();
    playButton.on('pointerdown', () => {
        this.scene.start('GameScene');
    });
}
```

In this code, we add a background image to the scene, create a title text element, and add a play button that transitions to the `GameScene` when clicked.

Finally, you can create a new game instance and add the `MenuScene` and other game scenes to the game's scene manager:

```typescript
let config: Phaser.Types.Core.GameConfig = {
    // Set game dimensions and rendering options here
    // ...

    scene: [MenuScene, GameScene, OtherScene]
};

let game = new Phaser.Game(config);
```

In this code, we create a new game instance using the `Phaser.Game` class, and define a game configuration object that includes the `MenuScene`, `GameScene`, and other game scenes. We pass this configuration object to the game instance's constructor to start the game.

Note that you will need to define and implement the `GameScene` and other game scenes separately, and transition to them from the menu scene as needed. Additionally, you can customize the menu UI and add other UI elements as desired.

---

# Whats best between launch or start Scene

In terms of optimization, using the `launch` or `start` method in Phaser depends on your specific use case and requirements. Let's take a closer look at each method:

1. `launch` method:
   - The `launch` method is used to start a Scene that doesn't pause any other active Scenes.
   - It allows you to add a new Scene to the Scene Manager and start it without interrupting or pausing any currently running Scenes.
   - This method is useful when you want to add an additional Scene to the game without affecting the flow of existing Scenes.
   - It can be beneficial for adding overlay menus, modal dialogs, or temporary Scenes that run concurrently with the main gameplay.
   - The `launch` method is typically used for Scenes that don't require exclusive control over the game flow.

2. `start` method:
   - The `start` method is used to start a Scene and pause all other currently running Scenes.
   - It allows you to start a Scene as the active and visible Scene while pausing all other running Scenes.
   - This method is suitable for scenarios where you want to switch to a new Scene as the primary focus of the game, such as transitioning from a menu to the gameplay scene.
   - When using the `start` method, the previously running Scene will be paused and won't update or render until it becomes active again.

To determine which method is better for optimization in your specific case, consider the nature and purpose of the Scenes you're working with:

- If you have a menu or overlay that should run concurrently with the main gameplay, using `launch` can be a more efficient approach as it allows multiple Scenes to be active simultaneously.
- If you're transitioning between different primary Scenes (e.g., menu to gameplay), using `start` ensures that only one Scene is actively running at a time, potentially reducing unnecessary calculations and rendering for paused Scenes.

In summary, choosing between `launch` and `start` depends on how you want your Scenes to interact and the specific needs of your game. Consider the flow and purpose of each Scene and choose the method that best suits your requirements for optimization and functionality.
