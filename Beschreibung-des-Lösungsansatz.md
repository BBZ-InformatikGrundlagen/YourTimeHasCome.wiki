# Das Programm

## Das Programm kann:
-   Die Uhr speichert die Aktuelle Uhrzeit auf einem RTC.
-   Die Zeit kann per Taster 1 und Taster 2 eingestellt werden.
-   Es kann ein Wecker gestellt werden, welcher zur eingestellten Zeit ein Weckton über den Summer (extern) ausgegeben wird.
-   Die Aktuelle Uhrzeit kann Binär von der 5x5 Pixelmatrix des Mikrobits abgelesen werden.
-   Die Uhr Zeigt Stunden und Minuten an.
-   Eine LED zeigt das der Mikrobit eingeschaltet ist.
-   Die Zeit wird zusätzlich über ein RGB LCD Display in Dezimal ausgegeben werden.


## Komponenten

### Die RTC => $I^2C - Verbindung$
Ein RTC (Real-Time-Clock) soll für den Microbit die Zeiten verwalten. Dazu benötigt man ein geeignetes Protokoll. der Microbit braucht für seinen Kompass eine interne $I^2C$ Verbindung und hat 2 externe Pins für eine externe $I^2C$.

### Das externe Display => $SPI - Verbindung$
Als Wunsch-feature soll ein externes RGB-Display zusätzlich die Zeit im Dezimalsystem anzeigen können. Das RGB-Display wird über eine SPI-Schnittstelle angesteuert.

### Allgemein
beide Komponenten haben beim Programmieren für eine gewisse Schwierigkeit gesorgt, denn die verschiedene Dokumentationen sind unbrauchbar oder schlecht beschrieben. Zusätzlich ist das Programmieren ohne eine Debugg-Möglichkeit gewöhnungsbedürftig.


### Nicht detaillierte Funktionen
Im Programm sind Funktionen enthalten welche benötigt werden, dass die SPI-Schnittstelle funktionieren kann. Sowie die Ansteuerung des Displays. Diese Funktionen werden in dieser Dokumentation nicht im Detail beschrieben:
```
void spiSendByte(int eightbits)
void displayInit()
void displaySendChar(char Charakter, char cursor,int color)
void displaySendString(char str[15], int color)
void displayClear(void)
```
|Funktionsname| Kurzbeschreibung|
|spiSendByte | Sendet die Daten über die SPI Schnittstelle an das externe Display |
|displayInit | Initialisiert das externe Display und konfiguriert den "normalen" Zustand |
|displaySendChar | erlaubt es ASCII Zeichen auf das Display darzustellen |
|displaySendString |  Senden maximal 15 Zeichen und deren Einstellungen ans externe Display |
|displayClear |  setzt das externe Display zurück |

## Main()

### Grundbeschreibung

Im Main werden diverse Initialisierungen des Systems durchgeführt bevor es in eine Endlosschlaufe springt. In der Endlosschlaufe wird immer wieder die die Zeit auf das externe Display übertragen und es besteht die Möglichkeit in das Menü zu gelangen.

### Initalisierung
Die Initialisierung des uBit.init() wird benötigt, um diverse Grundfunktionen des Microbit brauchen zu können. 
Nach dieser Initialisierung werden die SPI-Pins definiert und initialisiert.
Am Ende werden noch Variablen initialisiert.

**Anmerkung:** uBit.sleep() werden im Initalisierungsprozess häufig gebraucht, um sicherzustellen, dass die Initialisierung vollständig abgeschlossen wurde.

### Durchführung

Mit dem Codeblock
```
clockReadData(); 
displayClear();
uBit.sleep(10);
displaySendString(uhrzeit, BLUE);
uBit.sleep(2000); 
```
werden die Daten auf dem RTC gelesen, das externe Display wird zurückgesetzt und anschliessend wird der neue String an das externe Display gesendet und angezeigt.
uBit.sleep(2000); stellt die Displaylesbarkeit sicher, indem er den Zyklus um 2s künstlich verlängert.

Nachdem das Display aktualisiert wurde, wird überprüft ob die eingestellte Weckerzeit mit der eigentlichen Zeit übereinstimmt. Wenn TRUE wird der externe Beeper eingeschaltet ansonst wird der Beeper ausgeschaltet.  der Beeperton dauert in diesem Fall c.a. 1 Minute.

Wenn man die Knöpfe A und B gleichzeitig drückt springt das Programm in die, mittels IF-Verzweigung, in das Menu.
mit uBit.display.scroll("Menu",100)
wird der Text "Menu" auf der 5x5 Pixelmatrix auf dem Microbit selbst angezeigt. und das Programm springt in die getValue() Funktion.

Nachdem die getValue()-Funktion einen Wert zurückgibt wird dieser Wert in der programm-start()-Funktion weiterverarbeitet.

## getValue(int minValue, int maxValue)

### Grundbeschreibung
Die getValue()-Funktion erlaubt es ein simples UpCount Menu mit einer Unter- und Obergrenze mit automatischem zurücksetzten des Wertes. 
Die Funktion lässt die Benützung aller Menüs sich einheitlich anzufühlen und lässt den Code sehr zu "verschlanken".

In der getValue()-Funktion ist der Knopf A (Pin 5) der Bestätigungsknopf und Knopf B (Pin 11) der Aktionsknopf, um die Werte zu erhöhen.

Zuerst werden die Funktionsinterne Variablen initialisiert und zurückgesetzt. die Bool-Variable "button_B_pressed" wird benötigt, damit nur beim loslassen des Knopfs (negative Flanken) der Wert/Aktion ausgeführt wird. 

### Durchführung

Zuerst springt das Programm in eine While-Schleife und verharrt in der Schleife bis der Bestätigungsknopf betätigt wurde.
Solange dies nicht der Fall ist wird immer wieder überprüft (IF-Verzweigung) ob eine negative Flanke beim Aktionsknopf entstanden ist. Auf dem Microbit sind die Knöpfe physikalisch NC (normally Closed) d.h. Wenn der Knopf nicht aktiv ist, ist er auf TRUE eingestellt. mit der IF-Verzweigung
```
if(!button_B_pressed)
```
negieren wir die das TRUE, wenn er betätigt ist.
Wenn das IF zutrifft wird der Wert um 1 erhöht und danach durch modulo Geltungsbereich (range) geteilt. (dies ermögliht die Zurücksetzung der Werte).
Anschliessend wird auf der 5x5 Pixelmatrix der Wert Asynchron herausgegeben.
Der Wert wird bewusst Asynchron herausgegeben damit dies als Nebenprozess unterbrochen werden kann. Wäre die Anzeige der Zahl Synchron, müsste man jedes Mal warten bis die Zahl fertig angezeigt wurde damit der Zyklus weiterlaufen würde.

Nach betätigen der Betätigungknopfs wird der eingestellte Wert zurückgegeben.

## program_start(int prog)

### Grundbeschreibung
Diese Funktion ist eine simple SWITCH-CASE-Verzweigung, um das gewählte Programm starten zu können.
Es wurde bewusst mit einem SWITCH-CASE gelöst, um bei eventueller Erweiterung das Programm möglichst nicht umstellen zu müssen. 

### Durchführung

Der übernommene Wert wird, in der Funktion überprüft und die entsprechende gewünschte Funktion wird ausgeführt / aufgerufen.

## setTime() und alarm_set()

### Grundbeschreibung
Beide Funktionen sind praktisch gleich. der Unterschied sind die Register  , welche mit Daten befüllt werden. 

Zuerst werden die Daten, mithilfe der getValue()-Funktion ermittelt und danach für den RTC aufbereitet. Anschliessend werden die Daten auf den RTC beschrieben.

### Durchführung

Mit dem Befehl "uBit.display.scroll("XXXX",100);" wird sichergestellt, ob der richtige Modus aufgerufen wurde. Mit den Befehlen "uBit.display.scroll("H",100);" und "uBit.display.scroll("M",100);" werden dem Benutzer angezeigt, welche Daten erwartet werden. mit der getValue()-Funktion und den entprechenden Grenzen, werden die Daten  (Zeiten) ermittelt.

Das RTC speichert in BCD die Einerminuten und Einerstunden in den ersten 4 Bits des jeweiligen Register und die Zehnerminuten, sowie die Zehnerstunden in die zweiten 4 Bits der jeweiligen Register.

Um dies dementsprechend aufzubereiten werden die einmal zuerst durch 10 gerechnet und danach um 4 Bits nach links verschoben => Zehnerwerte
und zum anderen nur einmal durch modulo 10 gerechnet => Einerwerte.

anschliessend werden die Daten über die $I^2C$ Verbindung auf den RTC geschrieben.


## clockReadData()

### Grundbeschreibung
Mit dieser Funktion werden die Daten aus dem RTC gelesen und für die entsprechende Anzeigemöglichkeit vorbereitet

### Durchführung
Zuerst werden alle 19 Register des RTCs ausgelesen und in ein Buffer gespeichert. 
Das RTC speichert die Stunden und die Minuten als Zehner- und Einereinheit auf verschiedene Bits ab. 

mit den Variablen minuteHigh (für die Zehnerminuten) und minuteLOW (Für die Einerminuten) wird das erste Register aufgeteilt. Dies wird folgendermassen durchgeführt:
- Verschiebe die ersten 4 Bits und 4 stellen nach rechts und speichere diesen Wert in der Zehnervariable
- Speicher die zweiten 4 Bits des Buffers und speichere diesen Wert in die Einervariable

## externes Display

dies wird mit dem Register für die Minuten und mit dem Register der Stunden durchgeführt. Das Resultat sind aufbereitete Daten im BCD Format, welche mit sprintf für das externe Display vorbereitet ist

## Mircobit 5x5 Pixelmarix
Die Einzelne Variablen werden mithilfe von FOR-Schleifen in ein Pixel-Array.
gespeichert. Die Positionen im Pixel-Array werden mit uBit.display.setDisplayMode auf die 5x5 Pixelmatrix des Microbits ausgegeben
 
## clockWriteData()

### Grundbeschreibung
Diese Funktion befüllt ein Register, welche alle vorbereitete Daten auf das RTC schreibt. Das RTC verwendet diese Datenregister um die Zeit zu speichern und zu manipulieren

### Durchführung
Es wird das Array writeRegister [20] erstellt. Jede Zeile des Arrays entspricht einem Register des RTCs. Mit den vorbereiteten Buffer werden somit die Daten im Array (writeRegister) gespeichert. mit uBit.i2c.write wird der Schreibvorgang mit dem $I^2C$-Protokoll auf das RTC geschrieben.