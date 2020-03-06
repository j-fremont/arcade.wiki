Il faut 19 entrées pour les commandes :
+ 2 joysticks 4 direction (8),
+ 4 boutons de tir pour 2 joueurs (8),
+ bouton un joueur, bouton deux joueurs et bouton start (3).

Seulement 13 entrées digitales sur l'Arduino.

La solution utilisée est ici : http://modelleisenbahn.triskell.org/spip.php?article59.

![pictures/diviseur.png](https://github.com/j-fremont/arcade/blob/master/pictures/diviseur.png)

Une autre solution non testée : https://eskimon.fr/tuto-arduino-901-ajouter-des-sorties-num%C3%A9riques-%C3%A0-larduino-le-74hc595.

Calcul des valeurs de resistance.

### Branchement des bornes

| Borne | Commande | retroarch.cfg |
|---|---|---|
| Digital 0 | Joueur 1 Haut |
| Digital 1 | Joueur 1 Bas |
| Digital 2 | Joueur 1 Gauche |
| Digital 3 | Joueur 1 Droite |
| Digital 4 | Joueur 1 Bouton Jaune |
| Digital 5 | Joueur 1 Bouton Vert |
| Digital 6 | Joueur 2 Haut |
| Digital 7 | Joueur 2 Bas |
| Digital 8 | Joueur 2 Gauche |
| Digital 9 | Joueur 2 Droite |
| Digital 10 | Joueur 2 Bouton Jaune |
| Digital 11 | Joueur 2 Bouton Vert |
| Digital 12 | Bouton Coins |
| Digital 13 | Non utilisé |
| Analog 0 Pont 1 | Joueur 1 Bouton Orange |
| Analog 0 Pont 2 | Joueur 1 Bouton Bleu |
| Analog 0 Pont 3 | Joueur 1 Bouton 1 joueur |
| Analog 0 Pont 4 | Joueur 1 Bouton 2 joueurs |
| Analog 1 Pont 1 | Joueur 2 Bouton Orange |
| Analog 1 Pont 2 | Joueur 2 Bouton Bleu |
| Analog 1 Pont 3 | Non utilisé |
| Analog 1 Pont 4 | Non utilisé |
