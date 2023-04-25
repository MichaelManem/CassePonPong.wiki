Pour empêcher les push directs sur une branche spécifique telle que develop tout en autorisant les pull requests, vous devez mettre en place des règles de protection des branches dans votre dépôt GitHub. Voici comment procéder :

Connectez-vous à votre compte GitHub et accédez au dépôt concerné.

Cliquez sur l'onglet "Settings" (Paramètres) dans la barre de navigation supérieure du dépôt.

Dans le menu latéral gauche, cliquez sur "Branches".

Sous "Branch protection rules" (Règles de protection des branches), cliquez sur "Add rule" (Ajouter une règle).

Dans le champ "Branch name pattern" (Motif de nom de branche), saisissez le nom de la branche que vous souhaitez protéger, par exemple develop.

Cochez la case "Require pull request reviews before merging" (Exiger des revues de pull request avant de fusionner). Cela empêchera les push directs et obligera les contributeurs à créer des pull requests pour apporter des modifications à la branche protégée.

Configurez d'autres options de protection de branche si nécessaire, comme "Require status checks to pass before merging" (Exiger que les vérifications de statut réussissent avant de fusionner) ou "Include administrators" (Inclure les administrateurs) pour appliquer les règles aux administrateurs du dépôt.

Cliquez sur "Create" (Créer) pour enregistrer la règle de protection de branche.

Une fois la règle de protection de branche en place, les contributeurs ne pourront plus pousser directement leurs modifications sur la branche develop. Au lieu de cela, ils devront créer des pull requests pour que leurs modifications soient examinées et fusionnées dans la branche protégée.