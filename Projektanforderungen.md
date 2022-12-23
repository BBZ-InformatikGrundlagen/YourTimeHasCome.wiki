# **Projektbeschrieb**


## Anforderungen

### Muss

#### Handhabung
- Die Uhr speichert die Aktuelle Uhrzeit auf einem RTC IC.
- Die Zeit kann per Taster 1 und Taster 2 eingestellt werden.
- Es kann ein Wecker gestellt werden, welcher zur eingestellten Zeit ein Weckton über den Summer auf dem Mikrobit ausgegeben wird.

#### Anzeige
- Die Aktuelle Uhrzeit kann Binär von der 5x5 Pixelmatrix des Mikrobits abgelesen werden.
- Die Uhr Zeigt Stunden und Minuten an.
- Eine LED zeigt das der Mikrobit eingeschaltet ist.

#### Kommunikation
Die Schnittstelle zu dem RTC IC ist mit I2C zu bewerkstelligen.

### Wunsch

#### Handhabung
Es soll zusätzlich zur Weckfunktion einen Stoppuhrfunktion beinhalten.

#### Anzeige
Die Zeit soll zusätzlich über ein RGB LCD Display ausgegeben werden.
Es soll ein String auf das Display geschrieben werden.
Es sollen alle ASCII Zeichen auf das Display ausgegeben werden können.

#### Kommunikation
Die Schnittstelle zu dem Display soll per Software SPI erfolgen.

## Zeitplan

![image](https://user-images.githubusercontent.com/118005268/206871490-16f0d3d7-3c20-47ee-abe2-949092472cbe.png)
