# Bienvenue sur le wiki de Prog The Robot
## Qu'est-ce que c'est ?
Prog The Robot est un logiciel qui permet d'apprendre la programmation en mettant ensemble des blocs pour faire faire des actions à un robot.

Ce programme propose de se familiariser avec les bases de la programmation telle que les boucles et les sous-programmes.

Le robot évolue sur un terrain avec différent type d'objet pour pouvoir exécuter différentes actions. Il y a des barrières, le robot ne peut pas le franchir. Des prises qui permettent au robot de se recharger et aussi des paniers de basket avec des ballons.

## Comment l'installer
Téléchargez l'installeur [ici](https://github.com/JolanAklin/Prog-The-Robot-Installer/releases/latest) et suivez les étapes affichées à l'écran.

## Comment le télécharger et le modifier dans Unity
Ceci a été testé avec Unity 2021.1.6f1. Il ne devrait pas y avoir de problème à utiliser une version plus récente.

Cette procédure suppose que vous avez git installer et fonctionnel ainsi que Unity avec Visual Studio ou MonoDevelop.

Dans le répertoire où vous voulez télécharger le projet, fait un clic droit et ouvrez un terminal. Tapez « git clone https://github.com/JolanAklin/ProgTheRobot.git » et appuyez sur entrée.

Ouvrez Unity Hub, cliquez sur « Add » et localisez l’endroit où vous avez cloné la repository. Veuillez bien sélectionnez le dossier qui contient directement le dossier Assets.

Ouvrez le projet.

Il se peut que vous deviez naviguer au dossier Scenes et double-cliquer sur MainScene.

Il se peut aussi que les scripts ne profitent pas de l’autocomplétion. Si c’est le cas, allez dans le menu Edit -> Preferences… -> External Tools, sélectionnez Visual Studio et régénérez les fichiers du projet.
