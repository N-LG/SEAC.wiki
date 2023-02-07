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
