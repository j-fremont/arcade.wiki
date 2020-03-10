Il faut 19 entrées pour les commandes :
+ 2 joysticks 4 direction (8),
+ 4 boutons de tir pour 2 joueurs (8),
+ bouton un joueur, bouton deux joueurs et bouton start (3).

Seulement 13 entrées digitales sur l'Arduino.

La solution utilisée est ici : http://modelleisenbahn.triskell.org/spip.php?article59.

![pictures/diviseur.png](https://github.com/j-fremont/arcade/blob/master/pictures/diviseur.png)

Une autre solution non testée : https://eskimon.fr/tuto-arduino-901-ajouter-des-sorties-num%C3%A9riques-%C3%A0-larduino-le-74hc595.

### Calcul des valeurs de resistance.

*Nous allons donc choisir un courant maximum d’environ 15mA, soit une résistance de R0=330Ω.*

```mermaid
graph TD
A[Christmas] -->|Get money| B(Go shopping)
B --> C{Let me think}
C -->|One| D[Laptop]
C -->|Two| E[iPhone]
C -->|Three| F[Car]
```

+ R1=110Ω
+ R2=220Ω
+ R3=680Ω

### Branchement des bornes

| Borne | Commande | retroarch.cfg |
|---|---|---|
| Digital 0 | Joueur 1 Haut | input_player1_up |
| Digital 1 | Joueur 1 Bas | input_player1_down |
| Digital 2 | Joueur 1 Gauche | input_player1_left |
| Digital 3 | Joueur 1 Droite | input_player1_right |
| Digital 4 | Joueur 1 Bouton Jaune | input_player1_a |
| Digital 5 | Joueur 1 Bouton Vert | input_player1_b |
| Digital 6 | Joueur 2 Haut | input_player2_up |
| Digital 7 | Joueur 2 Bas | input_player2_down |
| Digital 8 | Joueur 2 Gauche | input_player2_left |
| Digital 9 | Joueur 2 Droite | input_player2_right |
| Digital 10 | Joueur 2 Bouton Jaune | input_player2_a |
| Digital 11 | Joueur 2 Bouton Vert | input_player2_b |
| Digital 12 | Bouton Coins | input_player1_select |
| Digital 13 | Non utilisé | |
| Analog 0 Pont 1 | Joueur 1 Bouton Orange | input_player1_x |
| Analog 0 Pont 2 | Joueur 1 Bouton Bleu | input_player1_y |
| Analog 0 Pont 3 | Bouton 1 joueur | input_player1_start |
| Analog 0 Pont 4 | Bouton 2 joueurs | input_player2_start |
| Analog 1 Pont 1 | Joueur 2 Bouton Orange | input_player2_x |
| Analog 1 Pont 2 | Joueur 2 Bouton Bleu | input_player2_y |
| Analog 1 Pont 3 | Non utilisé | |
| Analog 1 Pont 4 | Non utilisé | |
