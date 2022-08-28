# cahier des charge de SEAC


Legende:
~~non disponible~~
`incomplet ou a debugger`

système d'exploitation minimaliste capable d'offrir tout les outils nécessaire pour développer des applications
pour lui même

* capable de lire disque dur et cd rom sur ide, sata, ~~nvme~~
* capable de lire les principaux système de fichier: fat, ~~ext3 et+~~, iso9660, et ~~ntfs~~
* doit tenir sur une image amorçable de moins de 1Mo avec les applications de base
* doit être paramétrable sur la langue des messages système et de la disposition des touches clavier
* toutes les applications de base doivent pouvoir rester utilisable avec/sans souris
* le réseau fonctionne avec ipv4 et ~~ipv6~~
* peut bouter sur PXE, GRUB, ~~UEFI~~, et sur son propre bootloader 
* compatible avec les contrôleurs USB `UHCI`, ~~OHCI~~, ~~EHCI~~, et ~~XHCI~~
* support clavier/ souris de type PS/2 et ~~USB~~


## applications de base:
* éditeur texte
* `éditeur binaire`
* compilateur assembleur 
* `explorateur fichier`
* décompresseur archives pkzip, gzip, et tar
* utilitaire de configuration de disques
* terminal série/tcp
* `pilote carte Ethernet`
* configurateur de carte Ethernet
* client/~~serveur~~ FTP
* ~~client~~/serveur TFTP
* client/serveur HTML


## applications optionnelles:
* `éditeur de table de caractères`
* calculatrice
* horloge
* `client IRC`
* visionneur image
* ~~éditeur d'image~~
* information sur carte pci
* ~~information sur périphérique USB~~

utilitaire réseau:
* ping
* trace route
* scanner de plage ip
* ~~scanner de port ouvert~~
* ~~info connexions (netstat)~~
* info dns/~~dns inverse~~