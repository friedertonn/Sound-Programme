# Programm PLAYSTC.Z80 für den AC1-Monitor

![PLAYSTC](https://github.com/friedertonn/Sound-Programme/blob/main/Fotos/PLAYSTC_Z80.GIF?raw=true)

Das Programm PLAYSTC.Z80 spielt STC-Sounddateien auf der Soundkarte ab.
Dazu werden neben der Soundkarte eine USB-Karte mit VDIP-Modul sowie ein USB-Stick benötigt.
Die Sounddateien müssen sich auf dem USB-Stick im Unterverzeichnis `/STC` befinden.
Sie werden zur Laufzeit geladen.

PLAYSTC wird im AC1-Monitor mit `J2000` oder dem Kennbuchstaben `x` gestartet.

Folgende Änderungen am Programmcode sind in der aktuellen Version enthalten:

- Der HL-Registerwert wird bei der VDIP-Initialisierung auf `0x1600` gesetzt (für 8 MHz CPU-Takt).
- Die CTC-Kanäle K0 und K1 sind kaskadiert miteinander verbunden und werden im Zählermodus betrieben.
- Der Quarzgenerator mit 3,57954 MHz auf der Soundkarte wird verwendet. Das Taktsignal wird über einen Teiler (1:8) an den Eingang von K0 geführt.
- Der Interrupt-Modus 2 wird aktiviert, da nicht alle AC1-Monitore eine entsprechende Initialisierung durchführen.
