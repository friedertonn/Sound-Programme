# Programm AYDEMO.Z80 für den AC1-Monitor

![AYDEMO](https://github.com/friedertonn/Sound-Programme/blob/main/Fotos/AYDEMO_Z80.GIF?raw=true)

Das Programm AYDEMO.Z80 ist ein Testprogramm für Soundkarte.
AYDEMO wird im AC1-Monitor mit `J2000` oder dem Kennbuchstaben `a` gestartet.
Im Gegensatz zu den anderen Soundprogrammen wird keine USB-Karte benötigt.
Die für den Test des integrierten STC-Players benötigte Sounddatei ist im Programmcode integriert.

Folgende Änderungen am Programmcode sind in der aktuellen Version enthalten:

- Die CTC-Kanäle K0 und K1 sind kaskadiert miteinander verbunden und werden im Zählermodus betrieben.
- Der Quarzgenerator mit 3,57954 MHz auf der Soundkarte wird verwendet. Das Taktsignal wird über einen Teiler (1:8) an den Eingang von K0 geführt.
- Der Interrupt-Modus 2 wird aktiviert, da nicht alle AC1-Monitore eine entsprechende Initialisierung durchführen.
