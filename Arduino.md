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

```
5V        Analog        GND
|    ____    |     _     |
+---|____|---+----° °----+
      R0          bt0
    <-----
      5V
```
+ R0=5/0,015=330Ω

```
5V        Analog               GND
|    ____    |    ____     _    |
+---|____|---+---|____|---° °---+
      R0           R1     bt1
    <-----       <-----
     3,75V        1,25V 
```
+ I=3,75/330=0,011A
+ R1=1,25/0,011=110Ω

```
5V        Analog                        GND
|    ____    |    ____     ____     _    |
+---|____|---+---|____|---|____|---° °---+
      R0           R1       R2     bt2
    <-----       <--------------
     2,5V              2,5V 
```
+ I=2,5/330=0,0075A
+ R1+R2=2,5/0,0075=330Ω
+ R2=330-110=220Ω

```
5V        Analog                                 GND
|    ____    |    ____     ____     ____     _    |
+---|____|---+---|____|---|____|---|____|---° °---+
      R0           R1       R2       R3     bt3
    <-----       <-----------------------
     1,25V                 3,75V 
```
+ I=1,25/330=0,0038A
+ R1+R2+R3=3,75/0,0038=987Ω
+ R3=987-110-220=680Ω

### Implantation sur une stripboard

![pictures/arcade_stripboard.png](https://github.com/j-fremont/arcade/blob/master/pictures/arcade_stripboard.png)

### Test de l'entrée analogique

```
Aucun    5V --- 1023 -------------- +128 --------------
             |          11 11111111        100 01111111
             |
             |          11 00000000         11 10000000
bt3   3,75V --- 767  -------------- +128 --------------
             |          10 11111111         11 01111111
             |
             |          10 00000000         10 10000000
bt2    2,5V --- 511  -------------- +128 --------------
             |          01 11111111         10 01111111
             |
             |          01 00000000         01 10000000
bt1   1,25V --- 255  -------------- +128 --------------
             |          00 11111111         01 01111111
             |
             |          00 00000001         00 10000001
bt0      0V --- 0    -------------- +128 --------------
                        00 00000000         00 10000000
```

+ (Analog+128)/256 = 0 : bouton 0 (fil orange)
+ (Analog+128)/256 = 1 : bouton 1 (fil jaune)
+ (Analog+128)/256 = 2 : bouton 2 (fil blanc)
+ (Analog+128)/256 = 3 : bouton 3 (fil noir)
+ (Analog+128)/256 = 4 : aucun bouton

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

### Téléversement du sketch

Sélectionner la carte "Arduino Leonardo", puis téléverser.

Dès l'apparition de "Téléversement...", faire un reset de l'Arduino Leonardo. Insister...








