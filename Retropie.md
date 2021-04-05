Sur https://retropie.org.uk/ récupérer l'image qui correspond au modèle de Raspberry.

Flasher la carte SD.

```bash
$ dd bs=4M if=retropie-4.4-rpi2_rpi3.img of=/dev/sdb
```
Copier retroarch.cfg dans /opt/retropie/configs/all.

Copier es_input.cfg dans /opt/retropie/configs/all/emulationstation.

Pour retroarch.cfg, on choisit des lettres du clavier qui sont les mêmes en QWERTY et AZERTY : éviter les problèmes avec la librairie Keyboard de l'Arduino.

# Partage Samba

https://forum.projetsdiy.fr/t/activer-le-partage-de-fichier-samba-sur-retropie/53

Puis smb://retropie/ dans l'explorateur de fichiers.

