<h1>SEAC</h1>

SEAC (Système d'Exploitation Approximativement Complet) est un système d'exploitation développé pour ordinateur de type "PC" par N-LG pour son usage personnel. c'est un système d'exploitation monolithique en 32bit. il n'y as pas de GUI, chaque application qui as besoin d'interfacer avec l'utilisateur utilise la totalité de l'écran. 
Le logiciel est écrit exclusivement en assembleur pour processeur x386 et compilable par le logiciel <a href="http://flatassembler.net">FASM 1.70.16</a> Cette documentation a été rédigé pour définir proprement les caractéristique du système et dans l'éventualité peu probable que quelqu'un d'autre souhaite utiliser ou modifier ce logiciel. l'intégralité du code source est en "<a href="#osef">osef</a> source" </br>
</br>
la version actuellement en cours de développement est la 0.20</br>



<h4>Installation</h4>
<a href="#prepnx">préparer le noyau</a><br>
<a href="#instal">installer</a><br>
<a href="#bid">description de la phase d'amorçage</a><br>
<a href="#insgrub">Installer Grub</a><br>


<h4>utilisation</h4>
<a href="#prez">fonctionnement</a><br>
<a href="#nav">navigation entre les applications</a><br>
<a href="#term">terminal de commande principal</a><br>
<a href="#cmdi">commande intégré</a><br>
<a href="#cmdo">commande optionnelles</a><br>
<a href="#script">Script</a><br>


<h4>Dévellopement</h4>

<a href="Fonctions-système-(Syscall)">Fonctions systèmes</a><br>
<a href="assembleur">assembleur</a><br>


<h4>Annexes</h4>
<a href="#termsp">termes Spéciaux</a><br>
<a href="#erreurs">liste des codes d'erreurs</a><br>
<a href="#services">liste des codes services</a><br>



le fonctionnement de la procédure d'amorçage est organisé en étage (comme une fusée)<br>
étage 1: charge les autres étages en mémoire<br>
étage 2: détecte la mémoire et les fonctions disponible et charge les étage 3 et 4 au bon endroit<br>
étage 3: initialise le système<br>
étage 4: les fichiers optionnel qui seront chargé en disque Ram<br>
<br>



l'étage 3 est commun as toutes les façons de démarrer le système, l'étage 4 peut être simplement remplit par le script d'action initial
l'étage 1 et 2 dépende de la façon de démarrer le système

démarrage par bios



démarrage par réseau (pxe/bootp)



démarrage par Grub
l'étage 1 est assuré par Grub
ETAGE2_IMB.ASM


démarrage par UEFI (en projet)
a suivre...<br>


<h3><a id="prepnx"></a>préparer le noyau</h3>
le noyau est une archive constitué du noyau de base et de fichiers optionnels
<br/><br/>
<h4>compiler la base du noyau</h4>
simplement compiler le fichier SYST.ASM avec la commande <kbd>fasm SYST.ASM SYST.BAZ</kbd> (<a href="https://github.com/N-LG/SEAC/raw/master/BIN/SYST.BAZ">version déjà compilé</a>)
<br/><br/>
<h4>ajouter fichier optionnels</h4>
avec l'utilitaire AJARCH (disponible uniquement pour SeaC) on peut ajouter d'autres fichier au noyau de base.
tout les fichier ajouté au noyau de base seront mis dans le disque mémoire lors de l'initialisation.
il faut veiller a ce que le noyau ne dépasse pas 256Ko car c'est la limite maximum que l'on peut utiliser durant la phase d'amorçage.


<h3><a id="instal"></a>installer</h3>
une fois le noyau prêt il faut encore l'associer a un bootloader qui se chargera de copier le noyau au bon endroit et de l’exécuter. il n’y as aucune possibilité d'installer directement le système a partir d'un autre système d'exploitation

<h4>amorçage sur disque dur partitionné en MBR</h4>
il faut copier le noyau "SYST.BAZ" comme une simple image dans une partition de type 30h et en installant le programme de mbr "MBR_BIOS.MBR" pour ça vous devez utiliser le logiciel partd (disponible uniquement pour SeaC)
Si vous effectuez une installation sur un disque amovible, mettez la partition 30h a la fin du disque car certains windows ne prennent en compte que la première partition
il faut bien sûr que le partitionnement soit de type MBR et qu'il n'y ait qu'une partition de type 30h sur le disque
<h4>amorçage par GRUB / multiboot1</h4>
on peut transformer le noyau en image multiboot 1 en utilisant le programme chargeur.asm avec la commande <kbd>fasm chargeur.asm CHARGEUR.IMB</kbd>(<a href="https://github.com/N-LG/SEAC/raw/master/BIN/SEAC_BAZ.IMB">version déjà compilé</a>), après il faudra modifier la config de grub pour ajouter une possibilité de démarrer via cette image <a href="#instgrub">(voir plus bas)</a><br>
<h4>amorçage par réseau</h4>
on peut utiliser le noyau "SYST.BAZ" tel quel pour démarrer sur le réseau par bootp/pxe et tftp, j'ai créer le programme "bootnet.asm" pour effectuer les amorçage par réseau mais actuellement je le déconseille (trop compliqué a utiliser: le paramétrage se fait dans le fichier source)
<h4>amorçage sur machine virtuel</h4>
Si on souhaite utiliser le système sur une machine virtuelle, il suffit de générer une image de disquette 1.44Mo amorçable non formaté fat en utilisant le programme disquette.asm avec la commande <kbd>fasm disquette.asm disquette.img</kbd>(<a href="https://github.com/N-LG/SEAC/raw/master/BIN/DISQUETTE.IMG">version déjà compilé</a>). et de créer une machine virtuelle qui démarre sur la disquette. fonctionne avec qemu et virtualbox

<h3><a id="insgrub"></a>Grub</h3>
<h4>Installer Grub avec Windows:</h4><br>
je recherche actuellement une méthode simple pour l'installer sous Windows mais hélas j'ai pas encore trouvé, si vous avez des suggestions contactez moi
<h4>Installer Grub avec Linux:</h4><br>
entrez la commande suivante (en administrateur) <kbd>grub2-install -v --no-floppy --boot-directory=[XXXXX] --removable --locales= --fonts= --target=i386-pc [YYYYY]</kbd> en remplaçant [XXXXX] et [YYYYY] <br/>
[XXXXX] = adresse du point de montage du dossier racine de la clef<br/>
[YYYYY] = adresse physique de la clef<br/>
<br/>
plus d'info sur <a href="https://doc.ubuntu-fr.org/tutoriel/comment_restaurer_grub">la documentation Ubuntu</a> ou <a href="https://blog.garamotte.net/posts/2015/10/18/fr-one-usb-key-to-boot-them-all.html">le site de marmotte</a> <br/><br/>
<h4>Configurer Grub</h4>
Grub utilise un fichier de configuration pour définir ce qui est présent dans le menu, celui se trouve dans le disque sur lequel est installé Grub a l'adresse "GRUB2/Grub.Cfg". 
ouvrez le fichier avec un editeur de texte pour y ajouter ces lignes:<br>
menuentry "SeaC" {<br>
multiboot /grub2/CHARGEUR.IMB<br>
}<br>
<br>
ajoutez cette ligne si vous souhaitez pouvoir Redémarrer l'ordinateur a partir de votre menu Grub:<br>
menuentry "Redémarrer" {reboot}<br>
<br>
ajoutez cette ligne si vous souhaitez pouvoir éteindre l'ordinateur a partir de votre menu Grub:<br>
menuentry "Éteindre" {halt}<br>

<br>
<br>

<h3><a id="prez"></a>fonctionnement</h3>
SeaC est un système multitâche préemptif, une tache principale est chargé de l'affichage et la gestion du TECOP (lorsque celle ci est affiché), de l’interprétation des commandes envoyé au système, de la mise a jour de l'écran, et de quelques travaux periodique (gestion moteur disquette, etc...). les autres taches sont créer lorsque que l'on exécute une commande associé a un fichier exécutable

le système utilise un journal ou chaque tache peut écrire le résultat de ces opérations

le système d'exploitation emploie le BIOS de l'ordinateur uniquement pour obtenir des informations sur les modes vidéo utilisables, pour changer le mode vidéo de la carte, et pour accéder a la mémoire vidéo en mode fenêtré par contre il s'avère que certains bios ont des effet de bord sur le fonctionnement du système, il est donc recommandé de limiter l'usage des fonction LV et MODV et de choisir des mode vidéo avec accès a la mémoire linéaire


<h3><a id="nav">navigation entres les interfaces</h3>
une fois le système initialisé, le terminal de commande principale (TECOP, voir plus loin) s'affiche. la combinaison de touche alt+tab permettent de changer d'interface, et la touche list (entre la touche win et ctrl de droite) ou le placement du curseur de la souris en haut a gauche permettent de revenir a l'affichage du TECOP


<h3><a id="term">Terminal de Commande Principal (TECOP)</h3>

le TECOP est l'interface standard entre l'utilisateur et le système, l'écran s'organise de la façon suivante:
![](https://raw.githubusercontent.com/N-LG/SEAC/master/TECOP.png)
<br/>
les première lignes sont réservé a l'affichage des interfaces disponibles (si existante)<br/>
les lignes suivante sont réservé à l'affichage du "journal"<br/>
deux lignes sont réservé a l'affichage du dossier en cours d’utilisation<br/>
deux lignes son réserve a l'affichage de la ligne de commande en cours de rédaction<br/>

<br/>
les touches réserve sont:<br/>
les flèche gauche et droite déplace le curseur dans la ligne de commande<br/>
les flèche haut et bas font défiler le journal<br/>
la touche début fait visionner le début du journal<br/>
la touche fin permet de visualiser la fin du journal<br/>
la touche inser permet de réutiliser la dernière commande envoyé au systeme<br/>
les touches F1 à F12 permettent d'acceder directement a une des interfaces listé en au du tecop
la souris permet d'acceder directement a une des interfaces listé en au du tecop simplement cliquant sur le nom de celle ci




<h3><a id="fonc"></a>fonction système</h3>



<h3><a id="cmdi"></a>démarrage du syteme d'exploitation</h3>
pour démarrer il faut charger le noyau a l'adresse 5000h:0000h et l'executer en mode réel.le noyau initalise alors le systeme (mode protégé, mémoire, périphériques de base, etc..), définis le disque mémoire comme disque de travail et systeme, puis execute 2 commande:<br/> 
-<kbd>ver</kbd> pour afficher le numéros de version en cours dans le journal<br/> 
-<kbd>ex cfg.sh</kbd> pour executer la liste de commande dans le fichier cfg.sh qui est dans le disque mémoire. si vous n'avez pas ajouté de fichier cfg.sh au noyau de base vous verrez alors un message d'erreur s'afficher<br/>



<h3><a id="cmdi"></a>commande intégré</h3>
<kbd>af XXX</kbd> ajoute le texte XXX au journal<br>
<kbd>cd</kbd> change de dossier, cd.. permet de revenir au dossier parent<br>
<kbd>ld</kbd> Liste les partitions et cdrom qui ont été détecté par le système<br>
<kbd>lm</kbd> Liste les espaces mémoires utilisé par le système<br>
<kbd>lt</kbd> Liste les Taches en cours d’exécution sur le système<br>
<kbd>lv</kbd> Liste les modes d'affichage reconnue par la carte vidéo<br>
<kbd>cop XXX YYY</kbd> copie le fichier XXX dans le dossier YYY<br>
<kbd>dir</kbd> Liste le contenue du dossier en cours d'utilisation<br>
<kbd>efj</kbd> efface le contenue du journal système<br>
<kbd>fix</kbd> fait enregistrer au système que le dossier en cours d’utilisation est le dossier système<br>
<kbd>mtt XXX YYY</kbd> fixe le temps d’exécution de la tache XXX a la valeur YYY (unité de temps 2.5ms)<br>
<kbd>ren XXX YYY</kbd> renomme le fichier XXX en YYY<br>
<kbd>sup XXX</kbd> supprime le fichier XXX <br>
<kbd>ver</kbd> affiche la version du système<br/>
<kbd>modv XXX</kbd> change le mode vidéo de l'écran pour le mode XXX<br/>
<kbd>stop XXX</kbd> arrête la tâche numéros XXX<br/>
<kbd>nd XXX</kbd> créer le dossier XXX<br/>
<kbd>def XXX</kbd> charge le fichier de définition XXX<br/>



lors de l’exécution d'une commande, le système vérifie d'abord si le premier mot de la commande correspond a une commande integré, ensuite le système cherche dans le dossier système puis dans le dossier de travail du TECOP si un fichier exécutable est du même nom que le verbe et si il est trouvé l’exécute. si aucun fichier n'est trouvé, on affiche un message d'erreur dans le journal 



<h3><a id="cmdo"></a>commande optionnelles</h3>
les commandes optionnelles sont tous les fichier exécutable rangé dans le dossier système, comme leur nom l'indique ces commande ne sont pas obligatoirement présente dans le système surtout si le dossier système n'as pas été définis (par la commande <kbd>fix</kbd>) on peut simplement considérer que les commande optionnelles sont de simple exécutable qui sont présent dans le répertoire du système



<h3>sous fonctions système</h3>
int 60h - fin de l’exécution de la tache<br>
int 61h - sous fonction général (voir SF_GEN.ASM)<br>
int 62h - déclenche la commutation de tache<br>
int 63h - sous fonction interface (voir SF_VID.ASM)<br>
int 64h - sous fonction fichier(voir SF_FICH.ASM)<br>
int 65h - sous fonction communication(voir SF_COM.ASM)<br>
int 66h - sous fonction port COM et LPT(voir SF_PORT.ASM)<br>
int 67h - sous fonction périphériques USB(voir SF_USB.ASM)<br>
int 68h à int 6Fh <em>inutilisé</em><br> 


<h2>Annexes</h2>
<h3><a id="termsp"></a>Termes "spéciaux"</h3>
UTF8Z -> chaine de caractère codé en UTF8 dont la fin est signalé par le caractère NULL (octet a zéro)<br>
TECOP -> <a href="#term">terminal de commande principal</a><br>
<a href="#osef">osef source</a> -> (osef = On S'En Fout) c'est open source et vous pouvez en faire tout ce que vous voulez avec (même l’intégrer a un projet fermé et payant) il n'y as aucunes garanties concernant son bon fonctionnement par contre l'osef source ne vous empêchera pas d'être un trou-du-cul si vous utilisez ce code pour nuire a autrui<br>
<br>
<h3><a id="erreurs"></a><h3>codes d'erreurs</h3>
<table>
<tr><td>code</td><td>signification</td></tr>
<tr><td>0</td><td>fonction exécute sans erreur</td></tr>
<tr><td>1</td><td>paramètre incorrecte</td></tr>
<tr><td>2</td><td>erreur de lecture</td></tr>
<tr><td>3</td><td>lecteur/disque/fichier non trouvé</td></tr>
<tr><td>4</td><td>erreur du système de fichier</td></tr>
<tr><td>5</td><td>erreur d'écriture</td></tr>
<tr><td>6</td><td>pas de réponse disque</td></tr>
<tr><td>7</td><td>disque occupé</td></tr>
<tr><td>8</td><td>fichier déjà ouvert</td></tr>
<tr><td>9</td><td>interdiction de lecture</td></tr>
<tr><td>10</td><td>interdiction d'ouverture</td></tr>
<tr><td>11</td><td>plus assez de mémoire</td></tr>
<tr><td>12</td><td>le fichier ouvert est un dossier</td></tr>
<tr><td>13</td><td>erreur d'origine inconnue (normalement jamais utilisé, sauf erreur)</td></tr>
<tr><td>14</td><td>nombre de couleur non reconnue</td></tr>
<tr><td>15</td><td>écran absent</td></tr>
<tr><td>16</td><td>zone tampon vide</td></tr>
<tr><td>17</td><td>zone tampon pleine</td></tr>
<tr><td>18</td><td>contrôleur ne répond pas</td></tr>
<tr><td>19</td><td>contrôleur absent</td></tr>
<tr><td>20</td><td>dossier non vide (dans le cas d'une suppression)</td></tr>
<tr><td>21</td><td>dossier non vide (dans le cas d'une suppression)</td></tr>
<tr><td>22</td><td>caractère interdit dans le nom de fichier</td></tr>
<tr><td>23</td><td>création de fichier impossible</td></tr>
</table>


<h3><a id="services"></a>codes de services</h3>
<table>
<tr><td>code</td><td>signification</td></tr>
<tr><td>0</td><td>aucun service</td></tr>
<tr><td>1</td><td>écran</td></tr>
<tr><td>2</td><td>camera</td></tr>
<tr><td>3</td><td>imprimante</td></tr>
<tr><td>4</td><td>scanner</td></tr>
<tr><td>5</td><td>son</td></tr>
<tr><td>6</td><td>réseau Ethernet</td></tr>
<tr><td>7</td><td>reseau wifi</td></tr>
<tr><td>8</td><td>service dns</td></tr>
<tr><td>9</td><td></td></tr>
<tr><td>10</td><td>aucun service</td></tr>
<tr><td>11 à 63</td><td>réservé pour les standard</td></tr>
<tr><td>64 à 255</td><td>utilisable</td></tr>
</table>








