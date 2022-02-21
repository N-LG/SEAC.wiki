<h1>Fonctions système</h1>
les fonctions système sont appelé avec les interruptions 60h à 6Fh <br>
si il y as plusieurs fonction disponible, le numéros de la fonction sera dans le registre al<br>

<a href="#int60">int 60h</a> termine la tache en cours<br>
<a href="#int61">int 61h</a> fonctions générales<br>
<a href="#int62">int 62h</a> force la commutation de tâche<br>
<a href="#int63">int 63h</a> fonctions d'interface<br>
<a href="#int64">int 64h</a> fonctions fichier<br>
<a href="#int65">int 65h</a> fonction de communication inter-tâche<br>
<a href="#int66">int 66h</a> fonctions port série et parallèles<br>
<a href="#int67">int 67h</a> inutilisé<br>
<a href="#int68">int 68h</a> fonctions périphériques usb<br>
<a href="#int69">int 69h</a> inutilisé<br>
<a href="#int6a">int 6Ah</a> inutilisé<br>
<a href="#int6b">int 6Bh</a> inutilisé<br>
<a href="#int6c">int 6Ch</a> inutilisé<br>
<a href="#int6d">int 6Dh</a> inutilisé<br>
<a href="#int6e">int 6Eh</a> inutilisé<br>
<a href="#int6f">int 6Fh</a> inutilisé<br>



<h3><a id="int60"></a>int 60h</h3>
termine la tache en cours (pas d'argument)<br>

<hr>
<h2><a id="int61"></a>int 61h</h2>
fonctions générales<br>
<a href="#int61_0">envoyer une commande au système</a><br>
<a href="#int61_1">mettre en veille la tache</a><br>
<a href="#int61_2">obtenir ID</a><br>
<a href="#int61_3">obtenir commande</a><br>
<a href="#int61_4">obtenir option dans commande (par n°)</a><br>
<a href="#int61_5">obtenir option dans commande (par lettre)</a><br>
<a href="#int61_6">écrire une ligne dans le journal</a><br>
<a href="#int61_7">modifier descriptif de la tache</a><br>
<a href="#int61_8">modifier taille d'un segment de la tache</a><br>
<a href="#int61_9">lire la date et l'heure actuelle</a><br>
<a href="#int61_10">déclarer son type de service</a><br>
<a href="#int61_11">rechercher un service</a><br>
<a href="#int61_12">lire compteur temps</a><br>
<a href="#int61_13">obtenir message système</a><br>
<a href="#int61_14">lire le journal</a><br>
<a href="#int61_15">copier des données dans la zone de copier/coller</a><br>
<a href="#int61_16">lire les données dans la zone de copier/coller</a><br>
<a href="#int61_17">effacer la zone de copier/coller</a><br>
<a href="#int61_18">lire le dossier de travail en cours</a><br>
<a href="#int61_100">convertir chaine décimale asciiz en entier 32bits</a><br>
<a href="#int61_101">convertir chaine hexadécimale en entier 32bits</a><br>
<a href="#int61_102">convertir entier 32bits en chaine décimale asciiz</a><br>
<a href="#int61_103">convertir entier 32bits en chaine hexadécimale asciiz</a><br>
<a href="#int61_104">convertir entier 16bits en chaine hexadécimale asciiz</a><br>
<a href="#int61_105">convertir entier 8bits en chaine hexadécimale asciiz</a><br>
<a href="#int61_108">convertir chaine asciiz en adresse Ethernet</a><br> 
<a href="#int61_109">convertir chaine asciiz en adresse ipv4</a><br>
<a href="#int61_110">convertir chaine asciiz en adresse ipv6</a><br>
<a href="#int61_111">convertir adresse Ethernet en chaine asciiz</a><br>
<a href="#int61_112">convertir adresse ipv4 en chaine asciiz</a><br>
<a href="#int61_113">convertir adresse ipv6 en chaine asciiz</a><br>
<a href="#int61_114">convertir chaine asciiz en GUID/UUID</a><br>
<a href="#int61_115">convertir GUID/UUID en chaine asciiz</a><br>
<a href="#int61_116">convertir données base64 en données binaires</a><br>
<a href="#int61_117">convertir données binaires en base64</a><br> 
<a href="#int61_118">convertir données binaires en base64url</a><br>
<a href="#int61_150">calcul un crc16</a><br>
<a href="#int61_151">calcul un crc32</a><br>
<a href="#int61_152">décompresse une zone compressé par deflate</a><br>





<hr>
<h3><a id="int61_0"></a>envouyer une commande au systeme</h3>
<span>entrées:</span>
<span>al = 0<br>ds:edx = pointeur vers la commande a envoyer sous la forme d'une chaine utf8Z</span><br>
<span>sorties:</span>
<span>eax = code d'erreur</span><br>











<h3><a id="int62"></a>int 62h</h3>
force la commutation de tâche (pas d'argument)<br>

<h3><a id="int63"></a>int 63h</h3>
fonctions d'interface<br>

<h3><a id="int64"></a>int 64h</h3>
fonctions fichier<br>

<h3><a id="int65"></a>int 65h</h3>
fonction de communication inter-tâche<br>

<h3><a id="int66"></a>int 66h</h3>
fonctions port série et parallèles<br>

<h3><a id="int67"></a>int 67h</h3>
inutilisé<br>

<h3><a id="int68"></a>int 68h</h3>
fonctions périphériques usb

<h3><a id="int69"></a>int 69h</h3>
inutilisé<br>
<h3><a id="int6a"></a>int 6Ah</h3>
inutilisé<br>
<h3><a id="int6b"></a>int 6Bh</h3>
inutilisé<br>
<h3><a id="int6c"></a>int 6Ch</h3>
inutilisé<br>
<h3><a id="int6d"></a>int 6Dh</h3>
inutilisé<br>
<h3><a id="int6e"></a>int 6Eh</h3>
inutilisé<br>
<h3><a id="int6f"></a>int 6Fh</h3>
inutilisé<br>



