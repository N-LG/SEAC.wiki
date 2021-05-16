voici le sommaire concernant les articles relatif a la programmation en assembleur disponible sur ce site.
Ces articles ont pour but d'être que de simple résumé et pense bête, il n'ont pas été initialement pensé pour être lu par quelqu'un d'autre que moi  et si vous avez une question, je vous conseil de la poser sur le forum dédié a l'assembleur sur le site de <a href="http://www.developpez.net/forums/f20/autres-langages/assembleur">devellopez.com</a>

<a href="?art=28">instructions de base</a>
<a href="?art=15">instruction conditionnelles</a>
<a href="?art=27">instruction de décalage</a>
<span style="color:red;">directives FASM</span>(projet)
<span style="color:red;">directives NASM</span>(projet)
<span style="color:red;">Sous fonctions disponible sous linux</span>(projet)


je suis désolé pour vous si vous debarquez ici via un quelconque moteur de recherche dans l'espoir de trouver un cours pour débutant sur le langage de programmation de nos bons vieux processeur 386. comme je ne suis pas trop méchant je vais vous indiquer ceux qui me semble bien foutu (et dans la langue de molière)
<a href="http://asm.developpez.com/intro">cours par Haypo</a> (j'ai debuté avec celui la)
<a href="http://benoit-m.developpez.com/assembleur/tutoriel/index.php">cours par Benoit-M</a>(j'ai continué sur celui la) 
<a href="http://asm.developpez.com/cours/noteworthy">cours par Lord Noteworthy</a>
<a href="http://asm.developpez.com/cours/gas"> cours par Issam Abdallah (compilateur GAS/linux)</a>
<a href="http://www.les-sauvages.fr/Assembleur">cours par Etienne Sauvage (compilateur NASM)</a>









pour finir voici une liste des site sur lequels trouver de la documentations sur les composants des pc et sur le fonctionnement du reseau
<a href="http://www.stanislavs.org/helppc">Helppc</a>
<a href="?art=12">commandes pour modem serie</a>
<a href="http://www.frameip.com">frameip un bon site qui explique les protocoles de bas niveau</a>
<a href="http://abcdrfc.free.fr">beaucoups de "request for comment" traduite en français</a>
<a href="http://www.rfc-archive.org"> et les autres RFC (en anglais)</a>




En assembleur x86 j'ai parlé des <a href="/?art=15">instructions contitionnels</a> et des <a href="/?art=27">instructions de décalage</a> mais j'ai oublié de parler des instructions de base! je corrige donc le tir en vous décrivant ici celles qui sont principalement uttilisé


<hr>
<h2>déplacement de données</h2>

<strong>mov</strong> <em>dest</em>,<em>scr</em>
deplace les données de <em>scr</em> vers <em>dest</em>. <em>dest</em> peut être un registre processeur ou un emplacement mémoire, <em>scr</em> peut être aussi une constante. <em>dest</em> et <em>scr</em> doit avoir la même taille (octet, mot ou double mot). si on déplace une constante a un emplacement mémoire il faut préciser de quel type est l'emlacement mémoire, par exemple:
<code>mov byte[0],42 ;enregistre 42 dans l'octet d'adresse 0</code>

rep movsb

in

out

<hr>
<h2>saut dans le programme</h2>

<strong>jmp</strong> <em>label</em>
saute vers <em>label</em>, par exemple:
<code>jmp blabla  ;saute par dessus les instruction qui suivent
...
blabla: ;une destination de saut est sinalé par deux point a la fin du nom</code> 

pour les sauts conditionnels <a href="/?art=15">ici</a>

<hr>
<h2>opération arithmétiques</h2>

<strong>add</strong> <em>dest</em>,<em>scr</em>
additionne <em>scr</em> a <em>dest</em>

<strong>sub</strong> <em>dest</em>,<em>scr</em>
soustrait <em>scr</em> a <em>dest</em>

<strong>inc/dec</strong> <em>dest</em>
incrémente/décremente  <em>dest</em>

<strong>neg</strong> <em>dest</em>
inverse le nombre signé dans <em>dest</em>

mul/imul

div/idiv



<hr>
<h2>opération booléene</h2>


<strong>and</strong> <em>dest</em>,<em>scr</em>
effectue un ET logique entre <em>dest</em> et <em>scr</em>, le résultat est sauvé dans <em>dest</em>

<strong>or</strong> <em>dest</em>,<em>scr</em>
effectue un OU logique entre <em>dest</em> et <em>scr</em>, le résultat est sauvé dans <em>dest</em>

<strong>xor</strong> <em>dest</em>,<em>scr</em>
effectue un OU exclusif logique entre <em>dest</em> et <em>scr</em>, le résultat est sauvé dans <em>dest</em>

<strong>not</strong> <em>dest</em>
inverse tout les bit dans <em>dest</em>



<hr>
<h2>appel de sous fonctions</h2>

<strong>call</strong> <em>label</em>
appel une sous fonction dans le même segment de code situé a l'adresse <em>label</em> cette sous fonction devrat être terminé par l'instruction <strong>ret</strong>
équivalent à:
<code>push eip
jmp label

<em>note: la valeur de eip correspond a l'adresse de l'instruction immédiatement après l'instruction int</em></code>


<strong>call</strong> <em>segment:label</em>
appel une sous fonction dans un autre segment de code situé a l'adresse <em>segment:label</em> cette sous fonction devrat être terminé par l'instruction <strong>retf</strong>
équivalent à:
<code>push cs
push eip  
jmp segment:label</code>

<em>note: la valeur de eip correspond a l'adresse de l'instruction immédiatement après l'instruction call</em></code>

<strong>ret/retf</strong>
termine un sous fonction dans un programme et retourne immédiatement après ou a été applé la fonction

<strong>int</strong> <em>num</em>
déclenche l'interruption N°<em>num</em>
équivalent à:
<code>pushf
push cs
push eip  
jmp segment:label ;l'adresse du saut est contenue dans un table

<em>note: la valeur de eip correspond a l'adresse de l'instruction immédiatement après l'instruction int</em></code>

<strong>iret</strong>
termine une interruption et retourne immédiatement après ou a été déclenché l'interruption

<hr>
<h2>opération sur la pile</h2>

<strong>push</strong> <em>scr</em>
empile <em>scr</em> qui est un registre/emplacement mémoire/constante de 16 ou 32 bits
équivalent à:
<code>sub esp,4 ;si <em>scr</em> fait 32 bits
mov ss:[esp],<em>scr</em> ;en mode 32 bits</code>

<strong>pop</strong> <em>dest</em>
dépile <em>dest</em> qui est un registre/emplacement mémoire/constante de 16 ou 32 bits
équivalent à:
<code>mov <em>dest</em>,ss:[esp] ;en mode 32 bits
add esp,4 ;si <em>dest</em> fait 32 bits</code>

<em>(pour les instruction suivante le <strong>d</strong> a la fin de l'instruction signifie que ce sont les registres 32bits qui sont uttilisé)</em>

<strong>pusha/pushad</strong>
empile tout les registres généraux 16/32 bits.

équivalent à:
<code>push eax
push ecx
pusg edx
push ebx
push esp
push ebp
push esi
push edi</code>
 
<strong>popa/popad</strong>
dépile tout les registres généraux 16/32 bits.

<strong>pushf/pushfd</strong>
empile le registre des drapeaux 16/32 bits.

<strong>popf/popfd</strong>
dépile le registre des drapeaux 16/32 bits.


<h2>instructions conditionnels</h2>

il y a a ma conaissance 4 type d'instruction conditionnels:
les saut conditionnel (Jccc) p271v2
les monvement conditionnel (CMOVccc)  p87v2
les changements d'etat de bit conditionnel (SETccc) p455v2
et les boucles conditionnel (LOOPccc) p308v2




chaque instruction conditionnelles se base sur l'état des drapeaux processeur pour définir si l'action est a effectué ou non, ces drapeaux (ou flag) sont les suivant

flag de signe (SF), contient le bit de poids fort du dernier résultat d'une opération (donc le bit de signe si c'est une opération signé)

flag de débordement (OF), mis a 1 lorsque le résultat d'une opération est trop grand ou trop petit 

flag de zéro (ZF), mis a 1 lorsque le résultat d'une opération est nulle

flag de retenue (CF), mis a 1 lorsque 

flag de parité (PF), mis a 1 si l'octet de poids faible du résultat de la dernière opération contient un nombre paire de bit


code des conditions

<table cellspacing=no border=2><tr><td>code</td><td>condition</td><td>état requis</td></tr><tr><td>G/NLE</td><td>plus grand(nombres signé)</td><td> SF=OF et ZF=0</td></tr><tr><td>GE/NL</td><td>plus grand ou égale(nombres signé)</td><td>ZF=1 ou SF=OF</td></tr><tr><td>LE/NG</td><td>plus petit ou égale(nombres signé)</td><td>ZF=1 ou SF<>OF</td></tr><tr><td>L/NGE</td><td>plus petit(nombres signé)</td><td>SF<>OF</td></tr><tr><td>A/NBE</td><td>plus grand(nombres non signé)</td><td>CF=0 et ZF=0</td></tr><tr><td>NB/AE/NC</td><td>plus grand ou égale(nombres non signé)</td><td>CF=0</td></tr><tr><td>NA/BE</td><td>plus petit ou égale(nombres non signé)</td><td>CF=1 ou ZF=1</td></tr><tr><td>B/NAE/C</td><td>plus petit(nombres non signé)</td><td>CF=1</td></tr><tr><td>E/Z</td><td>égale</td><td>ZF=1</td></tr><tr><td>NE/NZ</td><td> différent</td><td>ZF=0</td></tr><tr><td>NS</td><td>résultat positif</td><td>SF=0</td></tr><tr><td>S</td><td>résultat négatif</td><td>SF=1</td></tr><tr><td>NO</td><td>*</td><td>OF=0</td></tr><tr><td>O</td><td>*</td><td>OF=1</td></tr><tr><td>P/PE</td><td>*</td><td>PF=1</td></tr><tr><td>NP/PO</td><td>*</td><td>PF=0</td></tr></table>


de nombreuse opérations modifient les bits spéciaux du processeur mais certaines sont plus uttilisé que d'autre:

<h2>opération de test</h2>

<strong>cmp</strong> <em>dest</em>,<em>scr</em><br/>
compare dest par rapport a scr, pour cela le processeur execute l'instruction sub dest,scr mais sans sauvegarter le résultat dans dest


<strong>test</strong> <em>dest</em>,<em>scr</em><br/> 
effectue un "and dest,scr" mais sans sauvegarder le resultat dans dest

<strong>bt</strong> <em>dest</em>,<em>x</em><br/>
charge le bit x dans le bit spécial CF

<strong>btr</strong> <em>dest</em>,<em>x</em><br/>
fait la même chose que l'instruction bt et met a 0 le bit x de dest

<strong>bts</strong> <em>dest</em>,<em>x</em><br/>
fait la même chose que l'instruction bt et met a 1 le bit x de dest

<strong>btc</strong> <em>dest</em>,<em>x</em><br/>
fait la même chose que l'instruction bt et inverse le bit x de dest

<strong>clc</strong><br/>
clear carry flag

<strong>stc</strong><br/>
set carry flag

<strong>cmc</strong><br/>
inverse carry flag

<strong>bswap</strong><br/> 
byte swap
Cette instruction échange l'ordre des octets de son opérande qui est obligatoirement un registre 32 bits. Les 4 octets sont permutés de telle façon que les bits 0-7 sont  échangés avec les bits de 24-31, et les bits 8-15 avec les bits 16-23. Cette instruction permet de convertir une valeur 32 bits entre bigendian et little endian.


<strong>std</strong><br/> 
set direction flag

<strong>cld</strong><br/>
clear direction flag


<strong>sti</strong><br/>
set interruption flag
(autorise les irq)

<strong>cli</strong><br/>
interdit les irq


<h2>instruction de décalage de bit dans un mot</h2>

<strong>sor</strong> <em>dest</em>,<em>scr</em><br/>
<strong>rol</strong> <em>dest</em>,<em>scr</em><br/>
décale les bit <em>scr</em> fois les bit de <em>scr</em> et réinjecte le bit sortie de l'autre coté, CF contient le dernier bit réinjecté<br/>
![](https://raw.githubusercontent.com/N-LG/SEAC/master/IMGWIKI/rorl.png)

<strong>rcr</strong> <em>dest</em>,<em>scr</em><br/>
<strong>rcl</strong> <em>dest</em>,<em>scr</em><br/>
décale les bit <em>scr</em> fois les bit de <em>scr</em> et réinjecte le bit sortie dans CF l'ancienne valeur de CF est alors injecté de l'autre coté<br/>
![](https://raw.githubusercontent.com/N-LG/SEAC/master/IMGWIKI/rcrl.png)


<strong>shr</strong> <em>dest</em>,<em>scr</em><br/>
décale les bit <em>scr</em> fois les bit de <em>scr</em> a droite, les LSB qui sortent sont perdu, les MSB qui sont injecté sont nul. cette instruction reviens a diviser par 2 puissance n un nombre non signé<br/>
![](https://raw.githubusercontent.com/N-LG/SEAC/master/IMGWIKI/shr.png)

shl/sal

<strong>shl</strong> <em>dest</em>,<em>scr</em><br/>
<strong>sal</strong> <em>dest</em>,<em>scr</em><br/>
décale les bit <em>scr</em> fois les bit de <em>scr</em> a gauche, les MSB qui sortent sont perdu, les LSB qui sont injecté sont nul. ces instruction reviennennt a multiplier par 2 puissance n un nombre (signé ou non) a la compilation les deux instruction sont identique<br/>
![](https://raw.githubusercontent.com/N-LG/SEAC/master/IMGWIKI/shal.png)

<strong>sar</strong> <em>dest</em>,<em>scr</em><br/>
décale les bit <em>scr</em> fois les bit de <em>scr</em> a droite, les LSB qui sortent sont perdu, les MSB qui sont injecté on la valeur du MSB d'origine. cette instruction reviens a diviser par 2 puissance n un nombre signé<br/>
![](https://raw.githubusercontent.com/N-LG/SEAC/master/IMGWIKI/sar.png)




<hr/>si jamais vous trouvez une ânerie ou un oubli dans ce petit pense bête n'hesitez pas a laisser un commentaire et je corrigerais





