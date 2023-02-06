# PIT (Programmable Interval Timer)

# Introduction
Le PIT est un composant de la carte mère qui sert a piloter l'IRQ0 et le Buzzer, initialement c'est un composant dédié (8253 et 8254 chez Intel) mais aujourd'hui c'est directement intégré au chipset 

# Initialisation



| offset | action                                                                                                                                                                                      |
| ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0      | Le port Data du COM, il est utilisé pour envoyer et recevoir des données, si le bit DLAB = 1 alors c'est pour mettre le diviseur du Baud (les bits inférieurs)                              |
| 1      | Le port Interrupt du COM, il est utilisé pour activer les Interrupt du port, si le bit DLAB = 1 alors c'est pour mettre la valeur du diviseur (du Baud aussi mais pour les bits supérieurs) |
| 2      | L'identificateur d'Interrupt ou le controleur FIFO                                                                                                                                          |
| 3      | le control de ligne (Le bit le plus haut est celui pour DLAB)                                                                                                                               |
| 4      | Le control de Modem                                                                                                                                                                         |
| 5      | Le status de la ligne                                                                                                                                                                       |
| 6      | Le status de Modem                                                                                                                                                                          |
| 7      | Le scratch register                                                                                                                                                                         |

`PORT + 3  = 0x80 = 128 = 0b10000000`



## les Ports

	Port 40h, 8253 Counter 0 Time of Day Clock (normally mode 3)
	Port 41h, 8253 Counter 1 RAM Refresh Counter (normally mode 2)
	Port 42h, 8253 Counter 2 Cassette and Speaker Functions
	Port 43h, 8253 Mode Control Register, data format:

	│7│6│5│4│3│2│1│0│  Mode Control Register
	 │ │ │ │ │ │ │ └──── 0=16 binary counter, 1=4 decade BCD counter
	 │ │ │ │ └─┴─┴───── counter mode bits
	 │ │ └─┴────────── read/write/latch format bits
	 └─┴───────────── counter select bits (also 8254 read back command)


```asm
cli                         ;programme le temporisateur
mov dx,43h                  
mov al,36h                  ;paramêtres de comptage
out dx,al
jmp $+2
mov dx,40h                 ;diviseur de fréquence de l'irq 0 (LSB en premier)
mov ax,2983                ;1193200/f  ;11932: t=10ms  100Hz
out dx,al                               ;5966: t=5ms    200Hz
jmp $+2                                 ;2983: t=2.5ms  400Hz
mov al,ah                  ;puis le MSB
out dx,al                 

mov dx,42h                 ;diviseur de fréquence du buzzer (LSB en premier)
mov ax,2983                ;ax=1193200/fréquence désiré
out dx,al
jmp $+2
mov al,ah                  ;puis le MSB
out dx,al                 


mov dx,20h                  ;reprogramme les pics
mov al,11h
out dx,al
inc dx
mov al,30h                  ;nø de l'interruption de l'IRQ0
out dx,al
mov al,4
out dx,al
mov al,1
out dx,al

mov dx,0A0h
mov al,11h
out dx,al
inc dx
mov al,38h                 ;nø de l'interruption de l'IRQ8
out dx,al
mov al,2
out dx,al
mov al,1
out dx,al

mov dx,21h             ;regle le masquage des irq
mov al,0A0h            ;masque les irq 5,7
out dx,al
mov dx,0A1h
mov al,0FFh            ;masque les irq 8 à 15
out dx,al
```

## Références

- [HelpPC 2.10](https://helppc.netcore2k.net/hardware/pit)
