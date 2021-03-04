![pictures/DSCN7054.JPG](https://github.com/j-fremont/arcade/blob/master/pictures/DSCN7054.JPG)

### Branchement Raspberry

![pictures/DSCN7059.JPG](https://github.com/j-fremont/arcade/blob/master/pictures/DSCN7059.JPG)

### Branchement des commandes

![pictures/DSCN7060.JPG](https://github.com/j-fremont/arcade/blob/master/pictures/DSCN7060.JPG)

### Arduino Leonardo

![pictures/DSCN7071.JPG](https://github.com/j-fremont/arcade/blob/master/pictures/DSCN7071.JPG)

### Fixation écran

![pictures/DSCN7073.JPG](https://github.com/j-fremont/arcade/blob/master/pictures/DSCN7073.JPG)

### Son

![pictures/DSCN7076.JPG](https://github.com/j-fremont/arcade/blob/master/pictures/DSCN7076.JPG)

Commande pour pivoter la photo.

```bash
$ sudo apt-get install imagemagick
```

```bash
$ convert -rotate 90 DSCN7054_origin.JPG DSCN7054_rotate.JPG
```

Commande pour retailler la photo.

```bash
$ convert DSCN7054_rotate.JPG -resize 15% DSCN7054.JPG
```

