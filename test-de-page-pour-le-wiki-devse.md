# PIT (Programmable Interval Timer)

# Introduction
Le PIT est un composant de la carte mère qui sert a piloter l'IRQ0 et le Buzzer, initialement c'est un composant dédié (8253 et 8254 chez Intel) mais aujourd'hui c'est directement intégré au chipset. ce composant de la carte mère est aujourd'hui dépassé mais reste présent pour des raisons de compatibilité, il as été remplacé par HPET

# Initialisation


## les Ports

| port | fonction                            |
|------|-------------------------------------|
| 40h  | compteur 0: déclenche l'IRQ0        |
| 41h  | compteur 1: innutilisé              |
| 42h  | compteur 2: Buzzer de la carte mère |
| 43h  | Mode Control Register               |

chaque compteur est programmé avec un valeur 16bits qui est envoyé en deux étapes, d'abord les 8bit de poids faible puis les 8bits de poid fort
```asm
mov dx,40h                  
mov ax,2983     ;valeur du compteur
out dx,al       ;(LSB en premier)
jmp $+2         ;petite pause pour laisser au PIT le temps de traiter l'information
mov al,ah       ;puis le MSB
out dx,al  
```
la valeur du compteur n'est pas la fréquence ou la période du signal que l'on veut générer mais un diviseur de la fréquence du quartz qui est branché sur le PIT (généralement 1193200Hz mais il peut y avoir des variations) pour obtenir ce diviseur il faut faire le calcul:
`diviseur = fréquence quartz / fréquence souhaité`



	│7│6│5│4│3│2│1│0│  Mode Control Register
	 │ │ │ │ │ │ │ └──── 0=16 binary counter, 1=4 decade BCD counter
	 │ │ │ │ └─┴─┴───── counter mode bits
	 │ │ └─┴────────── read/write/latch format bits
	 └─┴───────────── counter select bits (also 8254 read back command)

Bits
	 76 Counter Select Bits
	 00  select counter 0
	 01  select counter 1
	 10  select counter 2
	 11  read back command (8254 only, illegal on 8253, see below)

	Bits
	 54  Read/Write/Latch Format Bits
	 00  latch present counter value
	 01  read/write of MSB only
	 10  read/write of LSB only
	 11  read/write LSB, followed by write of MSB

	Bits
	321  Counter Mode Bits
	000  mode 0, interrupt on terminal count;  countdown, interrupt,
	     then wait for a new mode or count; loading a new count in the
	     middle of a count stops the countdown
	001  mode 1, programmable one-shot; countdown with optional
	     restart; reloading the counter will not affect the countdown
	     until after the following trigger
	010  mode 2, rate generator; generate one pulse after 'count' CLK
	     cycles; output remains high until after the new countdown has
	     begun; reloading the count mid-period does not take affect
	     until after the period
	011  mode 3, square wave rate generator; generate one pulse after
	     'count' CLK cycles; output remains high until 1/2 of the next
	     countdown; it does this by decrementing by 2 until zero, at
	     which time it lowers the output signal, reloads the counter
	     and counts down again until interrupting at 0; reloading the
	     count mid-period does not take affect until after the period
	100  mode 4, software triggered strobe; countdown with output high
	     until counter zero;  at zero output goes low for one CLK
	     period;  countdown is triggered by loading counter;  reloading
	     counter takes effect on next CLK pulse
	101  mode 5, hardware triggered strobe; countdown after triggering
	     with output high until counter zero; at zero output goes low
	     for one CLK period

	Read Back Command Format  (8254 only)

	│7│6│5│4│3│2│1│0│ Read Back Command (written to Mode Control Reg)
	 │ │ │ │ │ │ │ └─── must be zero
	 │ │ │ │ │ │ └──── select counter 0
	 │ │ │ │ │ └───── select counter 1
	 │ │ │ │ └────── select counter 2
	 │ │ │ └─────── 0 = latch status of selected counters
	 │ │ └──────── 0 = latch count of selected counters
	 └─┴───────── 11 = read back command

	Read Back Command Status (8254 only, read from counter register)

	│7│6│5│4│3│2│1│0│  Read Back Command Status
	 │ │ │ │ │ │ │ └─── 0=16 binary counter, 1=4 decade BCD counter
	 │ │ │ │ └─┴─┴──── counter mode bits (see Mode Control Reg above)
	 │ │ └─┴───────── read/write/latch format (see Mode Control Reg)
	 │ └──────────── 1=null count (no count set), 0=count available
	 └───────────── state of OUT pin (1=high, 0=low)


	- the 8253 is used on the PC & XT, while the 8254 is used on the AT+
	- all counters are decrementing and fully independent
	- the PIT is tied to 3 clock lines all generating 1.19318 MHz.
	- the value of 1.19318MHz is derived from (4.77/4 MHz) and has it's
	  roots based on NTSC frequencies
	- counters are 16 bit quantities which are decremented and then
	  tested against zero.	Valid range is (0-65535).  To get a value
	  of 65536 clocks you must specify 0 as the default count since
	  65536 is a 17 bit value.
	- reading by latching the count doesn't disturb the countdown but
	  reading the port directly does; except when using the 8254 Read
	  Back Command
	- counter 0 is the time of day interrupt and is generated
	  approximately 18.2 times per sec.  The value 18.2 is derived from
	  the frequency 1.10318/65536 (the normal default count).
	- counter 1 is normally set to 18 (dec.) and signals the 8237 to do
	  a RAM refresh approximately every 15µs
	- counter 2 is normally used to generate tones from the speaker
	  but can be used as a regular counter when used in conjunction
	  with the 8255
	- newly loaded counters don't take effect until after a an output
	  pulse or input CLK cycle depending on the mode
	- the 8253 has a max input clock rate of 2.6MHz, the 8254 has max
	  input clock rate of 10MHz

	Programming considerations:

	  1.  load Mode Control Register
	  2.  let bus settle (jmp $+2)
	  3.  write counter value
	  4.  if counter 0 is modified, an INT 8 handler must be written to
	      call the original INT 8 handler every 18.2 seconds.  When it
	      does call the original INT 8 handler it must NOT send and EOI
	      to the [8259](https://helppc.netcore2k.net/hardware/8259) for the timer interrupt, since the original INT 8
	      handler will send the EOI also.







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



# PIC programmable interrupt controleur
(ne pas confondre avec la gamme de microcontroleurs fabriqué par Microchip)

le pic est un composant de la carte mère chargé de gerer les signaux d'IRQ pour le processeur, initialement c'est un composant dédié (le 8259 chez intel) mais aujourd'hui c'est directement intégré au chipset de la carte mère.
Il y as en réalité 2 PIC installé sur les pc récents, un pour gerer les irq de 0 a 7 et un autre pour les irq de 8 à 15. le deuxième PIC est monté en cascade du premier, c'est a dire que la broche du signal de sortie du PIC2 est branché sur la l'IRQ1 du PIC1
(inserer schéma)
ce composant de la carte mère est dépassé mais reste présent pour des raison de compatibilité, il as été remplacé par L'APIC mais comme les 2 systemes cohabites, il faut penser a desactiver les PIC si on veux se servir de l'APIC proprement


le pic est configuré par 7 registres et 2 pour les status
OCW1/IMR
OCW2/ICR
OCW3
ICW1
ICW2
ICW3
ICW4
IRR
ISR


|port PIC1|portPIC2|fonction en ecriture|fonction en lecture|
|---------|--------|--------|---------|
|20h|A0h|ICW1 OCW2/ICR OCW3 | IRR ou ISR (dépend du dernier OCW3 écrit)|
|21h|A1h| ICW2 ICW3 ICW4 OCW1/IMR| OCW1/IMR|





les pic sont configuré via les ICW(Initialisation control word) et les OCW(Operation Control Word),les ICW doivent être écrite dans le bon ordre, les OCW peuvent être écrite dans le désordre


3 chose a faire avec les pic
-configurer les interruptions associé
via les ICWx

-activer/desactiver les irq
via l'OCW1

/!\ attention a ne pas desactiver l'IRQ1 sur le PIC1 sinon les IRQ géré par le PIC2 ne seront plus prise en compte

-aquitter les irq
cela se fait simplement en envoyant la commande EOI aux pic correspondant, lorsqu'il faut aquitter un irq du deuxième PIC, il faut aussi aquiter le premier PIC car le 

si on ne signale pas la fin d'une IRQ au PIC, celuis ci ne déclenchera pas les autres IRQ

via l'OCW2/ICR


8259 Programmable Interrupt Controller (PIC)

	Initialization Command Word 1 at Port 20h and A0h

	│7│6│5│4│3│2│1│0│  ICW1
	 │ │ │ │ │ │ │ └──── 1=ICW4 is needed, 0=no ICW4 needed
	 │ │ │ │ │ │ └───── 1=single 8259, 0=cascading 8259's
	 │ │ │ │ │ └────── 1=4 byte interrupt vectors, 0=8 byte int vectors
	 │ │ │ │ └─────── 1=level triggered mode, 0=edge triggered mode
	 │ │ │ └──────── must be 1 for ICW1 (port must also be 20h or A0h)
	 └─┴─┴───────── must be zero for PC systems

	Initialization Command Word 2 at Port 21h and A1h

	│7│6│5│4│3│2│1│0│  ICW2
	 │ │ │ │ │ └─┴─┴──── 000= on 80x86 systems
	 └─┴─┴─┴─┴───────── A7-A3 of 80x86 interrupt vector

	Initialization Command Word 3 at Port 21h and A1h

	│7│6│5│4│3│2│1│0│  ICW3 for Master Device
	 │ │ │ │ │ │ │ └──── 1=interrupt request 0 has slave, 0=no slave
	 │ │ │ │ │ │ └───── 1=interrupt request 1 has slave, 0=no slave
	 │ │ │ │ │ └────── 1=interrupt request 2 has slave, 0=no slave
	 │ │ │ │ └─────── 1=interrupt request 3 has slave, 0=no slave
	 │ │ │ └──────── 1=interrupt request 4 has slave, 0=no slave
	 │ │ └───────── 1=interrupt request 5 has slave, 0=no slave
	 │ └────────── 1=interrupt request 6 has slave, 0=no slave
	 └─────────── 1=interrupt request 7 has slave, 0=no slave

	│7│6│5│4│3│2│1│0│  ICW3 for Slave Device
	 │ │ │ │ │ └─┴─┴──── master interrupt request slave is attached to
	 └─┴─┴─┴─┴───────── must be zero

	Initialization Command Word 4 at Port 21h and A1h

	│7│6│5│4│3│2│1│0│  ICW4
	 │ │ │ │ │ │ │ └──── 1 for 80x86 mode, 0 = MCS 80/85 mode
	 │ │ │ │ │ │ └───── 1 = auto EOI, 0=normal EOI
	 │ │ │ │ └─┴────── slave/master buffered mode (see below)
	 │ │ │ └───────── 1 = special fully nested mode (SFNM), 0=sequential
	 └─┴─┴────────── unused (set to zero)

	Bits
	 32	Buffering Mode
	 00	not buffered
	 01	not buffered
	 10	buffered mode slave (PC mode)
	 11	buffered mode master (PC mode)

	Operation Control Word 1 / Interrupt Mask Reg.	(Ports 21h & A1h)

	│7│6│5│4│3│2│1│0│  OCW1 - IMR Interrupt Mask Register
	 │ │ │ │ │ │ │ └──── 0 = service IRQ0, 1 = mask off
	 │ │ │ │ │ │ └───── 0 = service IRQ1, 1 = mask off
	 │ │ │ │ │ └────── 0 = service IRQ2, 1 = mask off
	 │ │ │ │ └─────── 0 = service IRQ3, 1 = mask off
	 │ │ │ └──────── 0 = service IRQ4, 1 = mask off
	 │ │ └───────── 0 = service IRQ5, 1 = mask off
	 │ └────────── 0 = service IRQ6, 1 = mask off
	 └─────────── 0 = service IRQ7, 1 = mask off

	Operation Control Word 2 / Interrupt Command Reg. (Ports 20h & A0h)

	│7│6│5│4│3│2│1│0│  OCW2 - ICR Interrupt Command Register
	 │ │ │ │ │ └─┴─┴──── interrupt request level to act upon
	 │ │ │ │ └───────── must be 0 for OCW2
	 │ │ │ └────────── must be 0 for OCW2
	 └─┴─┴─────────── EOI type (see table)

	Bits
	765  EOI - End Of Interrupt code (PC specific)
	001  non-specific EOI command
	010  NOP
	011  specific EOI command
	100  rotate in automatic EOI mode
	101  rotate on non-specific EOI command
	110  set priority command  (uses bits 2-0)
	111  rotate on specific EOI command

	Operation Control Word 3   (Ports 20h & A0h)

	│7│6│5│4│3│2│1│0│  OCW3
	 │ │ │ │ │ │ │ └─── 1=read IRR on next read, 0=read ISR on next read
	 │ │ │ │ │ │ └──── 1=act on value of bit 0, 0=no action if bit 0 set
	 │ │ │ │ │ └───── 1=poll command issued, 0=no poll command issued
	 │ │ │ │ └────── must be 1 for OCW3
	 │ │ │ └─────── must be 0 for OCW3
	 │ │ └──────── 1=set special mask, 0=reset special mask
	 │ └───────── 1=act on value of bit 5, 0=no action if bit 5 set
	 └────────── not used (zero)

	Other Registers

	IRR - Interrupt Request Register, maintains a bit vector indicating
	      which IRQ hardware events are awaiting service.	Highest
	      level interrupt is reset when the CPU acknowledges interrupt.
	ISR - In Service Register, tracks IRQ line currently being serviced.
	      Updated by EOI command.


Hardware Interrupt Sequence of Events:

	1. 8259 [IRQ](https://helppc.netcore2k.net/interrupt/irq) signal is raised high by hardware setting the
	   corresponding IRR bits true.

	2. PIC evaluates the interrupt requests and signals the CPU
	   where appropriate.

	3. CPU acknowledges the INT by pulsing INTA (inverted)

	4. INTA signal from CPU is received by the PIC, which then sets the
	   highest priority ISR bit, and clears the corresponding IRR bit

	5. CPU sends a second INTA pulse which causes the PIC to send the
	   interrupt ID byte onto the bus.  CPU begins interrupt processing.

	6. Interrupts of lower and equal priority are blocked until a
	   Non-Specific EOI (20h) is sent to the command port.


Initialization Procedure

	Initialization
	 1. write ICW1 to port 20h
	 2. write ICW2 to port 21h
	 3. if ICW1 bit D1=1  do nothing
	    if ICW1 bit D1=0  write ICW3 to port 20h
	 4. write ICW4 to port 21h
	 5. OCW's can follow in any order


8259 Programmable Interrupt Controller Notes

	- Operation Command Word (OCW), commands that set the 8259 in
	  various interrupt modes.  These can be written to the 8259
	  anytime after initialization.
	- The 8259 differentiates between the OCW1, OCW2 and OCW3 by the
	  port address and the value of the data bits D4 and D3.  ICW2
	  through ICW4 are order related and must follow ICW1.	ICW1 is
	  identified by an even port number and data bit D4 set to 1.
	- PCs operate in fully nested mode, where a Non-Specific EOI resets
	  the interrupt identified by the highest bit value in the ISR
	- 8259s can be chained together where the INT pin (output) of a
	  slave 8259 can be used as the input to an IRQ line allowing up
	  to 64 priority vectored interrupts.  AT level machines use two
	  8259's for a total of 16 hardware interrupt levels
	- the first 8259 ports are located at 20h and 21h
	- the second 8259 ports are located at A0h and A1h
	- PC and AT interrupts are Edge Triggered while PS/2's are Level
	  Triggered
	- some ASIC chips designed for Tandy 1000 Systems malfunction if
	  specific and non-specific EOIs are mixed
	- for a more in-depth discussion of the 8259, see Intel's "Micro-
	  processor and Peripherals Handbook, Volume I"