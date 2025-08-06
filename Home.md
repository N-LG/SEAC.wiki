<h1>SEAC</h1>

<a href="https://github-com.translate.goog/N-LG/SEAC/wiki?_x_tr_sl=fr&_x_tr_tl=en&_x_tr_hl=fr&_x_tr_pto=wapp">English version here</a> (translated by Google Trad)<br>


SEAC (Système d'Exploitation Approximativement Complet) est un système d'exploitation développé pour ordinateur de type "PC" par N-LG pour son usage personnel. c'est un système d'exploitation monolithique en 32bit. il n'y as pas de GUI, chaque application qui as besoin d'interfacer avec l'utilisateur utilise la totalité de l'écran. 
Le logiciel est écrit exclusivement en assembleur pour processeur x386 et compilable par le logiciel <a href="http://flatassembler.net">FASM 1.73.08</a> Cette documentation a été rédigé pour définir proprement les caractéristique du système et dans l'éventualité peu probable que quelqu'un d'autre souhaite utiliser ou modifier ce logiciel. l'intégralité du code source est en "<a href="#osef">osef source</a>" </br>
<br>
la version actuellement en cours de développement est la 0.23<br>
<a href="https://github.com/N-LG/SEAC/wiki/cahier-des-charges">cahier des charges et avancement</a><br>

<h4>Installation</h4>
<a href="#compile">Compiler le noyau</a><br>
<a href="#modedem">Modes de démarrage</a><br>
<a href="#insgrub">Installer Grub</a><br>

<h4>utilisation</h4>
<a href="#prez">fonctionnement</a><br>
<a href="#nav">navigation entre les applications</a><br>
<a href="#term">terminal de commande principal</a><br>
<a href="#disq">systeme de fichier</a><br>
<a href="#cmdi">commande de base</a><br>
<a href="#cmdo">commande optionnelles</a><br>
<a href="#script">Script</a><br>
<a href="#person">Personnalisation</a><br>

<h4>Annexes</h4>
<a href="#termsp">termes Spéciaux</a><br>
<a href="https://n-lg.github.io/seac/syscall.html">Fonctions systèmes</a><br>
<a href="assembleur">petit récapitulatif des instructions de base en assembleur x86</a><br>
<a href="#erreurs">liste des codes d'erreurs</a><br>
<a href="#services">liste des codes services</a><br>
<a href="#dispclav">Disposition clavier</a></br>

<hr>
<h3><a id="compile">Compiler le noyau</a></h3>
d'abord il faut installer sur votre système l'utilitaire AJARCH qui se trouve dans le répertoire <a href="https://github.com/N-LG/SEAC/tree/master/OUTILS">OUTILS</a>. Ensuite la compilation est simple: dans le répertoire ASM, il faut exécuter le script compilation.bat (batch pour Windows) ou compilation.sh (shell pour Gnu/Linux) 
si vous n'avez pas envie de compiler quoi que ce soit, j'upload régulièrement des version pré compilé dans le répertoire <a href="https://github.com/N-LG/SEAC/tree/master/BIN">BIN</a>

<h3><a id="modedem">Modes de démarrage</a></h3>

<h4>amorçage par GRUB / multiboot1</h4>
le fichier<a href="https://github.com/N-LG/SEAC/raw/master/BIN/SEAC.IMB">SEAC.IMB</a> est le fichier au format Multiboot1, après avoir copié ce fichier sur un disque ou se trouve Grub d'installé, il faudra modifier la config de grub pour ajouter une possibilité de démarrer via cette image <a href="#instgrub">(voir plus bas)</a></br>

<h4>amorçage sur machine virtuel</h4>
Si on souhaite utiliser le système sur une machine virtuelle, il suffit d’utiliser l'image de disquette (1.44Mo mais non formaté) <a href="https://github.com/N-LG/SEAC/raw/master/BIN/SEAC.IMG">SEAC.IMG</a>. ou l'image hybride ISO/HDD <a href="https://github.com/N-LG/SEAC/raw/master/BIN/SEAC.ISO">SEAC.ISO</a></br>

<h4>amorçage sur disque dur partitionné en MBR</h4>
il faut copier le noyau <a href="https://github.com/N-LG/SEAC/raw/master/BIN/SEAC.BAZ">SEAC.BAZ</a> comme une simple image dans une partition de type 30h et en installant le programme de mbr <a href="https://github.com/N-LG/SEAC/raw/master/BIN/MBR_BIOS.MBR">MBR_BIOS.MBR</a> pour ça vous devez utiliser le logiciel partd (disponible uniquement pour SeaC)
Si vous effectuez une installation sur un disque amovible, mettez la partition 30h a la fin du disque car certains windows ne prennent en compte que la première partition
il faut bien sûr que le partitionnement soit de type MBR et qu'il n'y ait qu'une partition de type 30h sur le disque

<h4>amorçage sur clef usb</h4>
Si on souhaite démarrer un ordinateur a partir d'une clef usb, il suffit d'y graver l'image hybride ISO/HDD<a href="https://github.com/N-LG/SEAC/raw/master/BIN/SEAC.ISO">SEAC.ISO</a></br> avec le logiciel <a href="https://rufus.ie/">Rufus</a> ou a l'aide d la commande <kbd>dd</kbd> 

<h4>amorçage par réseau</h4>
on peut utiliser le fichier <a href="https://github.com/N-LG/SEAC/raw/master/BIN/SEAC.PXE">SEAC.PXE</a> pour démarrer sur le réseau par bootp/pxe et tftp, j'ai créer le programme "bootnet.asm" pour effectuer les amorçage par réseau mais actuellement je le déconseille (trop compliqué a utiliser: le paramétrage se fait dans le fichier source)</br>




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
<code>menuentry "SeaC" {</br>
multiboot /grub2/SEAC.IMB</br> 
}</br></code>
en adaptant l'adresse du fichier si vous ne l'avez pas copié dans le répertoire grub2</br>

<italic>bonus:</italic><br>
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
![](https://raw.githubusercontent.com/N-LG/SEAC/master/IMGWIKI/tecop.png)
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
la touche inser permet de réutiliser la dernière commande envoyé au système<br/>
les touches F1 à F12 permettent d’accéder directement a une des interfaces listé en au du tecop
la souris permet d’accéder directement a une des interfaces listé en au du tecop simplement cliquant sur le nom de celle ci


<h3><a id="disq"></a>Système de fichier</h3>
les nom de lecteur commencent par le symbole #
on peut obtenir la liste des dossier installé par la commande LD
#dm disque mémoire (pas de sous dossier, contenue effacé a chaque arrêt de la machine)
#di disquette
#ddX partition de disque dur et de clef usb
#cdX cdrom ou dvdrom



<h3><a id="cmdi"></a>commandes de base</h3>
<kbd>af XXX</kbd> ajoute le texte XXX au journal<br>
<kbd>cd</kbd> change de dossier, cd.. permet de revenir au dossier parent<br>
<kbd>ld</kbd> Liste les partitions et cdrom qui ont été détecté par le système<br>
<kbd>lm</kbd> Liste les espaces mémoires utilisé par le système<br>
<kbd>lt</kbd> Liste les Taches en cours d’exécution sur le système<br>
<kbd>lv</kbd> Liste les modes d'affichage reconnue par la carte vidéo<br>
<kbd>cop XXX YYY</kbd> copie le fichier XXX dans le dossier YYY<br>
<kbd>dir</kbd> Liste le contenue du dossier en cours d'utilisation<br>
<kbd>efj</kbd> efface le contenue du journal système<br>
<kbd>fds</kbd> fait enregistrer au système que le dossier en cours d’utilisation est le dossier système<br>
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
les commandes optionnelles sont tous les fichier exécutable rangé dans le dossier système, comme leur nom l'indique ces commande ne sont pas obligatoirement présente dans le système surtout si le dossier système n'as pas été définis (par la commande <kbd>fds</kbd>) on peut simplement considérer que les commande optionnelles sont de simple exécutable qui sont présent dans le répertoire du système. utilisez la commande <kbd>man commandes</kbd> pour avoir un listing et une description des commandes

<h3><a id="script"></a>Script</h3>
la commande EX permet d’exécuter des script, les fichier script ont l'extension <kbd>.sh</kbd>. Pour l'instant on ne peut que exécuter une liste de commande 


<h3><a id="person">Personnalisation</a></h3>
<h4>langue</h4>
Les messages systèmes sont par défaut en anglais dans les release et en français dans les version de développement(dossier BIN).<br>
Pour passer a une autre langue, il faut entre les commande suivantes:<br>
anglais: <kbd>def en-txt.def</kbd><br>
français: <kbd>def en-txt.def</kbd><br>

<h4>clavier</h4>
La configuration clavier est par défaut le clavier US international dans les release et le clavier azerty français dans les version de développements(dossier BIN).<br>
Pour passer a une autre configuration, il faut entre les commande suivantes:<br>
qwerty international: <kbd>def en-qwi.def</kbd><br>
azerty belge: <kbd>def be-azs.def</kbd><br>
azerty français: <kbd>def fr-aza.def</kbd><br>
bépo français: <kbd>def fr-bpo.def</kbd><br>


<h4>polices</h4>
Le système utilise des chaines de caractère codé en UTF8 mais ne connait par défaut que les 256 premier caractères. En mode texte, le système est limité a ces 256 premier caractères<br>
Pour ajouter la possibilité d'afficher plus de caractère en mode graphique, il faut entre les commande suivantes:<br>
caractère 0 a FFh:<kbd>def 0u0.def</kbd><br>
caractère 100h a 1FFh:<kbd>def 1u0.def</kbd><br>
caractère 2500h a 25FFh:<kbd>def 25u0.def</kbd><br>
Chacun des fichiers de définition de caractères peut être édité grâce a la commande <kbd>EDG</kbd><br>

<h4>interface</h4>
...
<hr>
<h2>Annexes</h2>
<h3><a id="termsp"></a>Termes "spéciaux"</h3>
UTF8Z -> chaine de caractère codé en UTF8 dont la fin est signalé par le caractère NULL (octet a zéro)<br>
TECOP -> <a href="#term">terminal de commande principal</a><br>
<a id="osef"></a>osef source -> (osef = On S'En Fout) c'est open source et vous pouvez en faire tout ce que vous voulez avec (même l’intégrer a un projet fermé et payant) il n'y as aucunes garanties concernant son bon fonctionnement par contre l'osef source ne vous empêchera pas d'être un trou-du-cul si vous utilisez ce code pour nuire a autrui ou si vous prétendez en être l'auteur<br>
<br>


<h3><a id="dispclav"></a>Disposition clavier</h3>

![](https://raw.githubusercontent.com/N-LG/SEAC/master/IMGWIKI/clavier.png)







