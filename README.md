# Sound-Programme für den AC1

![Soundkarte](https://github.com/friedertonn/Sound-Programme/blob/main/Fotos/Soundkarte.jpg?raw=true)

Soundkarte für den AC1-2010 und den picoAC1.

## Hintergrund

Auf der Website [sites.google.com/view/robotron](https://sites.google.com/view/robotron) wird eine Soundkarte für K1520-Systeme vorgestellt.

Der zugehörige Diskussionsthread zum Aufbau der Soundkarte befindet sich im [Robotrontechnik-Forum (Thread #14846)](https://www.robotrontechnik.de/html/forum/thwb/showtopic.php?threadid=14846).

Das Leiterplattenlayout wurde modifiziert, sodass die Soundkarte am AC1-2010 und am picoAC1 betrieben werden kann.

## Funktionsweise

Herzstück der Soundkarte ist der Soundchip AY-3-8910, der in den 1980er-Jahren unter anderem in Heimcomputern wie dem Sinclair ZX Spectrum zum Einsatz kam.

Für die zeitgesteuerte Ausgabe der Sounddaten wird eine Z80-CTC verwendet, die im Interruptbetrieb arbeitet. Dadurch wird der Soundchip alle 20 ms mit neuen Sounddaten versorgt. Die Aktualisierungsfrequenz beträgt damit 50 Hz.

In der ursprünglichen Software wird die CTC über die I/O-Adresse `0x00` angesprochen. Die Interruptfrequenz wird dabei aus dem CPU-Takt abgeleitet.

## Anpassungen für AC1-2010 und picoAC1

Für den Einsatz der Soundkarte am AC1-2010 und am picoAC1 waren Anpassungen der Software erforderlich, da diese Systeme mit einem umschaltbaren CPU-Takt von 2, 4, 6, 8 oder 12 MHz betrieben werden können.

Für die Interrupt-Erzeugung wird deshalb die auf der Soundkarte vorhandene Z80-CTC über die I/O-Adresse `0x3C` angesprochen.

Da die Soundkarte über einen eigenen Quarzgenerator mit 3,57954 MHz verfügt, wird dessen Signal mithilfe eines programmierbaren Teilers zur Erzeugung der Interrupts genutzt. Die Interruptfrequenz ist dadurch unabhängig vom CPU-Takt.

Hierzu werden die CTC-Kanäle K0 und K1 kaskadiert. Als Taktquelle dient der Quarzgenerator der Soundkarte. 
Ein aus 74LS74-Flipflops aufgebauter Vorteiler teilt die Quarzfrequenz zunächst durch 8. 
Anschließend erfolgt die weitere Frequenzteilung durch die CTC-Kanäle K0 und K1 mit den Teilungsfaktoren 157 bzw. 57.

Damit ergibt sich folgende Gesamtteilung:

`3.579.540 Hz / (8 × 157 × 57) ≈ 50 Hz`

Der Interrupt wird somit unabhängig vom eingestellten CPU-Takt des AC1-2010 bzw. picoAC1 mit einer Frequenz von 50 Hz erzeugt.

Bei den PT3- und STC-Playern muss außerdem die Initialisierung des VDIP1-Moduls an den jeweils verwendeten CPU-Takt angepasst werden. Dadurch wird sichergestellt, dass der USB-Stick korrekt initialisiert werden kann.

## Durchgeführte Änderungen

Folgende Anpassungen wurden an der Sound-Software vorgenommen:

- Kaskadierung der CTC-Kanäle K0 und K1, um den 3,57954-MHz-Quarz für die Interrupt-Erzeugung zu nutzen.
- Anpassung des HL-Registerwertes bei der VDIP1-Initialisierung auf `0x1600`.
- Anpassung der CP/M-Programme: Verwendung der User-Interrupt-Tabelle im Adressbereich `0xFF90` bis `0xFF9F`.

## Voraussetzungen und Erstellung

Zum Erzeugen der Binärdateien aus den Assembler-Quelldateien wird der **ASIDE-Assembler** benötigt.

Zum Testen der Interruptfähigkeit sowie der korrekten IEI/IEO-Verschaltung der Z80-CTC befindet sich im Verzeichnis `CTCTEST` ein entsprechendes Programm.