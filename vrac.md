
le fonctionnement de la procédure d'amorçage est organisé en étage (comme une fusée)<br>
étage 1: charge les autres étages en mémoire<br>
étage 2: détecte la mémoire et les fonctions disponible et charge les étage 3 et 4 au bon endroit<br>
étage 3: initialise le système<br>
étage 4: les fichiers optionnel qui seront chargé en disque Ram<br>
<br>




<h3><a id="prepnx"></a>préparer le noyau</h3>
le noyau est une archive constitué du noyau de base et de fichiers optionnels
<br/><br/>
<h4>compiler la base du noyau</h4>
simplement compiler le fichier SYST.ASM avec la commande <kbd>fasm SYST.ASM SYST.BAZ</kbd> (<a href="https://github.com/N-LG/SEAC/raw/master/BIN/SYST.BAZ">version déjà compilé</a>)
<br/><br/>
<h4>ajouter fichier optionnels</h4>
avec l'utilitaire AJARCH (disponible dans le repertoire OUTIL) on peut ajouter d'autres fichier au noyau de base.
tout les fichier ajouté au noyau de base seront mis dans le disque mémoire lors de l'initialisation.
il faut veiller a ce que le noyau ne dépasse pas 256Ko car c'est la limite maximum que l'on peut utiliser durant la phase d'amorçage.



<h3><a id="instal"></a>installer</h3>
une fois le noyau prêt il faut encore l'associer a un bootloader qui se chargera de copier le noyau au bon endroit et de l’exécuter. il n’y as aucune possibilité d'installer directement le système a partir d'un autre système d'exploitation