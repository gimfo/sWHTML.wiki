 New Concept Map

# PI_download

## pifo1.from-ma.com

## pydfo1.from-ma.com

# Raspberry

## Installation OS

### https://www.raspberrypi.org/downloads/

### https://www.raspberrypi.org/learning/software-guide/

#### Préparation de la carte SD

#### 

### Résumé procédure

#### Fomatter la carte SD

Identifier la lettre associée à votre lecteur de carte (F: par exemple)

##### Lancer ou Installer SD Formatter 4.0

###### https://www.sdcard.org/downloads/formatter_4/eula_windows/index.html

####### SDFormatterv4.zip

###### SD-Formatter.jpg

#### Télécharger votre distribution (NOOBS ici)

Certaines distributions nécessitent une procédure particulière :
- Fichier ZIP à extraire en local, puis transfert direct à la racine de la carte
- Gravure d'une image iso sur la carte (application nécessaire)
- installation d'un dossier dans un sous dossier OS pour une carte multidistribution.

#### Décompresser le fichier ZIP dans un dossier temporaire

#### Copier le contenu du dossier vers la carte SD (à la racine)

#### Pour ajouter un autre OS, il faut ajouter l'archive dans le dossier OS (exemple pour librelec)

#### Insérer la carte SD dans le raspberry

#### Selon le nombre d'OS installés, choisir ceux qui vont être actifs sur la carte

#### Modifier les options de langages, voir l'accès WIFI

#### quick-start-guide-v2.pdf

## Premier démarrage

### Choisir l'OS (si plusieurs)

### Modifier la configuration

#### Activez les services SSH et VNC

##### https://www.realvnc.com/docs/raspberry-pi.html

##### commandes démarrage et le rendre actif au boot

###### sudo systemctl start vncserver-x11-serviced.service

###### sudo systemctl enable vncserver-x11-serviced.service

#### http://www.framboise314.fr/une-mise-a-jour-de-securite-pour-raspbian/#more-20738

## http://raspbian-france.fr/media-center-raspberry-pi-osmc-xbmc/

# Domotique

## http://www.raspberrypi-france.fr/domotique-systeme-facile-installer/

## http://www.pihomeserver.fr/

# Ressources à voir

## http://raspbian-france.fr/tutoriels/

## https://github.com/adafruit/Adafruit-Pi-Finder#adafruit-raspberry-pi-finder

## https://www.riscosopen.org/content/downloads/raspberry-pi

# GPIO

## http://www.raspberrypi-france.fr/raspberry-pi-gpio/

## http://deusyss.developpez.com/tutoriels/RaspberryPi/PythonEtLeGpio/

## http://blog.selectronic.fr/tutoriels/port-gpio-raspberry-pi-3/

# Git

## http://raspbian-france.fr/introduction-versioning-git/

# Linux

## http://raspbian-france.fr/decouvrir-linux-cours-introduction-debutants/

# Serveur WEB

## 

## http://raspbian-france.fr/installer-serveur-web-raspberry/

### sudo aptitude update sudo aptitude upgrade

### sudo aptitude install apache2

#### sudo chown -R pi:www-data /var/www/html/ sudo chmod -R 770 /var/www/html/
