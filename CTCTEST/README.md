# Programme CTCTEST.Z80 und CTCTEST.COM für den AC1

![CTCTEST](https://github.com/friedertonn/Sound-Programme/blob/main/Fotos/CTCTEST.GIF?raw=true)

Die Programme CTCTEST.Z80 und CTCTEST.COM überprüfen die korrekte Funktion der Z80-CTC auf der Soundkarte.

CTCTEST.Z80 ist für AC1-Monitore geschrieben, während CTCTEST.COM unter den CP/M-Versionen für den AC1 läuft.

Beide Programme besitzen den gleichen Funktionskern. Lediglich die Tastaturabfrage und die Bildschirmausgabe unterscheiden sich.

In Zeile 22 der Datei CPMTEST.MAC wird festgelegt, welche Programmversion assembliert wird.

Folgende Funktionen der Z80-CTC werden geprüft:

1. **Interruptfunktion von CTC-Kanal 0:**

   Kanal 0 der CTC arbeitet im Zeitgebermodus mit einem Vorteiler von 256 und einer Zeitkonstante von 157.

   Bei einem CPU-Takt von 2 MHz wird alle 20 ms ein Interrupt ausgelöst, der ein ASCII-Zeichen auf dem Bildschirm ausgibt.

2. **Interruptfunktion von CTC-Kanal 1:**

   Die gleiche Funktion wie bei Kanal 0, jedoch mit Kanal 1.

3. **Interruptfunktion von CTC-Kanal 0 und 1:**

   Es wird geprüft, ob die Kanäle 0 und 1 kaskadiert miteinander verbunden sind.

   Kanal 0 arbeitet im Zeitgebermodus mit einem Vorteiler von 256 und einer Zeitkonstante von 4.

   Kanal 1 arbeitet im Zählermodus mit einer Zeitkonstante von 39.

   Bei einem CPU-Takt von 2 MHz wird durch Kanal 1 alle 20 ms ein Interrupt ausgelöst.

4. **Interruptfunktion von CTC-Kanal 0 und 1 mit angeschlossenem Quarzgenerator:**

   Zusätzlich zur Kaskadierung der Kanäle 0 und 1 wird geprüft, ob ein Quarzgenerator am Eingang von Kanal 0 angeschlossen ist.

   Beide Kanäle arbeiten im Zählermodus: Kanal 0 mit einer Zeitkonstante von 157 und Kanal 1 mit einer Zeitkonstante von 57.

   Bei Verwendung eines Quarzgenerators mit 3,57954 MHz und eines externen Vorteilers von 8 wird durch Kanal 1 alle 20 ms ein Interrupt ausgelöst.

Wenn alle Tests erfolgreich durchlaufen werden, sind die Konfiguration der Soundkarte sowie die IEI/IEO-Verschaltung korrekt.

Falls ein Test fehlschlägt, wird das Programm beendet und eine entsprechende Fehlermeldung auf dem Bildschirm ausgegeben.

Das Programm kann auch zum Testen von Z80-CTCs mit beliebiger I/O-Adresse eingesetzt werden. Abhängig von der Verschaltung der Kanäle werden dabei alle Tests oder nur ein Teil davon erfolgreich durchlaufen.