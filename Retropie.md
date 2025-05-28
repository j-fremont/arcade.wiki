Sur https://retropie.org.uk/ récupérer l'image qui correspond au modèle de Raspberry.

Flasher la carte SD.

```bash
$ dd bs=4M if=retropie-4.4-rpi2_rpi3.img of=/dev/sdb
```

EmulationStation est l'interface graphique de Retropie. Sa configuration est dans :
+ ~/.emulationstation
+ /opt/emulationstation

On peut configurer les inputs de EmulationStation depuis le menu. C'est ce qui a été fait avec un joypad Logitech et le clavier. Ils seront écrits dans ~/.emulationstation/es_input.cfg avec le code ASCII correspondant à chaque touche.

RetroArch est l'interface de Libretro qui gère les émulateurs commençant par "lr". Sa configuration est dans :
+ /opt/retropie/configs

On prend les mêmes touches pour les contrôles de EmulationStation et de RetroArch. Ce sont des mêmes touches en qwerty et azerty car pas trouvé comment configurer EmulationStation en azerty.
+ f (ASCII 102) : A player 1
+ d (ASCII 100) : B player 1
+ r (ASCII 114) : X player 1
+ e (ASCII 101) : Y player 1
+ c : L player 1
+ v : R player 1
+ left : LEFT player 1
+ right : RIGHT player 1
+ up : UP player 1
+ down : DOWN player 1
+ space (ASCII 32) : SELECT player 1
+ enter (ASCII 13) : START player 1
+ h : A player 2
+ g : B player 2
+ y : X player 2
+ t : Y player 2
+ u : LEFT player 2
+ p : RIGHT player 2
+ o : UP player 2
+ i : DOWN player 2
+ b : L player 2
+ n : R player 2
+ j : SELECT player 2
+ k : START player 2














# Son

Si le Raspberry ne produit aucun son, il faut configurer Retropie.

Dans le menu principal (défilement des émulateurs) aller dans Retropie.
+ Puis aller dans Retropie setup.
+ Dans le menu Retropie-Setup Script, aller dans C - Configuration / tools.
+ Puis dans 194 - audiosettings.
+ Puis sélectionner I - Headphones.

Rebooter le Raspberry.

Il y a un menu Sound settings dans Emulation station également, accessible via Start, où on peut régler le volume et choisir HMDI, Headphones... Mais sans effet apparemment.

# Clavier

Pour configurer Retropie en clavier Azerty.

Dans le menu principal (défilement des émulateurs) aller dans Retropie.
+ Puis aller dans Raspi-config.
+ Puis dans 4 - Localisation options.
+ Puis Keyboard.
+ Choisir un clavier Generic 105-key et un layout French.
+ Retourner dans 4 - Localisation options.
+ Puis dans Locale.
+ Désélectionner en_GB.UTF-8 et sélectionner fr_FR.UTF-8 (touche Espace).

Redémarrer.

# Commandes

Copier retroarch.cfg dans /opt/retropie/configs/all.

```
input_player1_a = "u"
input_player1_b = "h"
input_player1_y = "g"
input_player1_x = "y"
input_player1_start = "enter"
input_player1_select = "space"
input_player1_l = ""
input_player1_r = ""
input_player1_left = "left"
input_player1_right = "right"
input_player1_up = "up"
input_player1_down = "down"
input_player1_l2 = ""
input_player1_r2 = ""
input_player1_l3 = ""
input_player1_r3 = ""
input_player2_a = "e"
input_player2_b = "s"
input_player2_y = "q"
input_player2_x = "z"
input_player2_start = "x"
input_player2_select = "w"
input_player2_l = ""
input_player2_r = ""
input_player2_left = "j"
input_player2_right = "l"
input_player2_up = "i"
input_player2_down = "k"
input_player2_l2 = ""
input_player2_r2 = ""
input_player2_l3 = ""
input_player2_r3 = ""
input_enable_hotkey = "space"
input_exit_emulator = "enter"
input_save_state = "u"
input_load_state = "h"
input_menu_toggle = "g"
input_state_slot_increase_axis = "up"
input_state_slot_decrease_axis = "down"
```

Copier es_input.cfg dans /opt/retropie/configs/all/emulationstation.

Pour retroarch.cfg, on choisit des lettres du clavier qui sont les mêmes en QWERTY et AZERTY : éviter les problèmes avec la librairie Keyboard de l'Arduino.

# Partage Samba

https://forum.projetsdiy.fr/t/activer-le-partage-de-fichier-samba-sur-retropie/53

Puis smb://retropie/ dans l'explorateur de fichiers.

