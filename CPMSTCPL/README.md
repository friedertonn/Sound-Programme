# Programm PLAYSTC.CPM für CP/M

![PLAYSTC](https://github.com/friedertonn/Sound-Programme/blob/main/Fotos/PLAYSTC_COM.GIF?raw=true)

Das Programm PLAYSTC.COM spielt STC-Sounddateien auf der Soundkarte ab.
Dazu werden neben der Soundkarte eine USB-Karte mit VDIP-Modul sowie ein USB-Stick benötigt.
Die Sounddateien müssen sich auf dem USB-Stick im Unterverzeichnis `/STC` befinden.
Sie werden zur Laufzeit geladen.

PLAYSTC wird unter CP/M mit der Eingabe `PLAYSTC` gestartet.

Folgende Änderungen am Programmcode sind in der aktuellen Version enthalten:

- Der HL-Registerwert wird bei der VDIP-Initialisierung auf `0x1600` gesetzt (für 8 MHz CPU-Takt).
- Die CTC-Kanäle K0 und K1 sind kaskadiert miteinander verbunden und werden im Zählermodus betrieben.
- Der Quarzgenerator mit 3,57954 MHz auf der Soundkarte wird verwendet. Das Taktsignal wird über einen Teiler (1:8) an den Eingang von K0 geführt.
- Der Interrupt-Modus 2 wird aktiviert, da nicht alle CP/M-Versionen eine entsprechende Initialisierung durchführen.
- Die User-Interrupt-Tabelle im BIOS von `0xFF90` bis `0xFF9F` wird verwendet.
- Der Modus zum Abspiel von STC-Sounddateien in zufälliger Reihenfolge wurde hinzugefügt.
