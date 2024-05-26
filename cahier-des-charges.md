# cahier des charge de SEAC
**Légende:<br>**
**☐ non fait<br>**
**☑ fait<br>**
**✎ incomplet<br>**
**⚠ a corriger<br>**
***


système d'exploitation minimaliste capable d'offrir tout les outils nécessaire pour développer des applications
pour lui même

* capable de lire disque dur et cd rom<br>
☑ ide<br>
☑ sata<br>
☐ nvme<br>
* capable de lire les principaux système de fichier<br>
☑ fat12/16/32<br>
☐ ext2/3/4<br>
☑ iso9660<br>
☐ exFat<br>
* doit tenir sur une image amorçable de moins de 1Mo avec les applications de base
* doit être paramétrable sur la langue des messages système et de la disposition des touches clavier
* toutes les applications de base doivent pouvoir rester utilisable avec/sans souris et en mode texte 80x25
* réseau<br>
☑ ipv4<br>
☐ ipv6<br>
* démarre sur:<br>
☑ PXE<br>
☑ GRUB<br>
☐ Bios UEFI<br>
☑ Bios "legacy"
* compatible avec les contrôleurs USB<br>
✎ UHCI<br>
☐ OHCI<br>
☐ EHCI<br>
☐ XHCI<br>
* support clavier & souris<br>
☑ PS/2<br>
☐ USB<br>


## applications de base:
☑ éditeur texte<br>
⚠ éditeur binaire<br>
☑ compilateur assembleur (portage de FASM)<br> 
✎ explorateur fichier<br>
☑ décompresseur archives pkzip, gzip, et tar<br>
☑ utilitaire de configuration de disques<br>
☑ terminal série/tcp<br>
⚠ pilote carte Ethernet<br>
☑ configurateur de carte Ethernet<br>
☑ client FTP<br>
☑ client HTML<br>
☐ client RFB<br>
☐ client TFTP<br>
☐ passerelle TLS 1.3<br>

## applications optionnelles:
✎ éditeur de table de caractères<br>
☑ calculatrice<br>
☑ horloge<br>
☐ installeur<br>
✎ client IRC<br>
☑ visionneur image<br>
☐ éditeur d'image<br>
☑ information sur carte pci<br>
☑ information sur périphérique USB<br>
☐ serveur FTP<br>
☑ serveur HTML<br>
☐ serveur RFB<br>
☑ serveur telnet<br>
☑ serveur TFTP<br>


## utilitaires réseau:
☑ ping<br>
☑ trace route<br>
☑ scanner de plage ip<br>
☐ scanner de port ouvert<br>
☐ info connexions (netstat)<br>
☑ info dns<br>
☑ dns inverse<br>
⚠ recherche info domaine (whois)<br>


# calendrier prévisionnel des évolution du noyau


<table>
<tr><td>version</td><td>fonction ajouté</td><td>fin prévu</td></tr>
<tr><td>0.23</td><td>support des périphérique usb clavier et souris et support complet de l'UHCI</td><td>Juillet 2024</td></tr>
<tr><td>0.24</td><td>support de l'Ext2 et 3 et application installeur</td><td>Octobre 2024</td></tr>
<tr><td>0.25</td><td>support de l'EHCI et des périphérique de type HUB</td><td>Avril 2025</td></tr>
<tr><td>0.26</td><td>démarrage en UEFI</td><td>Juillet 2025</td></tr>
<tr><td>0.27</td><td>support de l'APIC et du multiprocesseur</td><td>octobre 2026</td></tr>
<tr><td>0.28</td><td>debug des applications</td><td>décembre 2026</td></tr>
<tr><td>1.0</td><td>rien</td><td></td></tr>
<tr><td>1.1</td><td>support de l'OHCI</td><td></td></tr>
<tr><td>1.2</td><td>support de l'XHCI</td><td></td></tr>
<tr><td>1.3</td><td>support du NVME</td><td></td></tr>
<tr><td>1.4</td><td>support d'exFAt et d'ext4</td><td></td></tr>
<tr><td>1.5</td><td>support de NTFS</td><td></td></tr>
<tr><td>2.0</td><td>long mode et 64bits</td><td></td></tr>
</table>

