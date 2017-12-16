# SeLG
SeLG est un système d'exploitation dévellopé pour ordinateur de type "PC" par Nicolas Leprince Granger pour son usage personnel. Le logiciel est ecrit exclusivement en assembleur pour processeur x386 et compilable par le logiciel FASM 1.70.16 Cette documentation a été rédigé pour definir proprement les caractéristique du système et dans l'éventualité peu probable que quelqu'un d'autre souhaite utiliser ou modifier ce logiciel. 

la version actuellement en cours de dévellopement est la 0.5
`bloup`
* uttilisation
* fonctionnement
* navigation entre les applications
* terminal de commande principal
* ``commande integré
* commande optionnelles

devellopement d'applications
commandes système accesible par interruption
format du fichier executable

devellopement du noyau
description de la phase d'amorçage
organisation mémoire
variables utillisé par le noyau

## fonctionnement
SeLG est un système multitache préemptif, une tache principale est chargé de l'affichage et la gestion du TECOP (lorsque celle ci est affiché), de l'interpretation des commandes envoyé au système, de la mise a jour de l'écran, et de quelques travaux periodique (gestion moteur disquette, etc...). les autres taches sont créer lorsque que l'on execute une commande associé a un fichier executable le système utilise un journal ou chaque tache peut ecrire le résultat de ces le système d'exploitation emploie le BIOS de l'ordinateur uniquement pour obtenir des informations sur les modes vidéo utillisables, pour changer le mode vidéo de la carte, et pour accèder a la mémoire vidéo en mode fenêtré par contre il s'avère que certains bios ont des effet de bord sur le fonctionnement du système, il est donc recommandé de limiter l'usage des fonction LV et MODV et de choisir des mode vidéo avec accès a la mémoire linéaire 
navigation entres les interfaces

