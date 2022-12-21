# **Projektbeschrieb**


## Anforderungen

### Muss

Die Uhr speichert die Aktuelle Uhrzeit auf einem RTC IC.
Die Zeit kann per Taster 1 und Taster 2 eingestellt werden.
Es kann ein Wecker gestellt werden, welcher zur eingestellten Zeit ein Weckton über den Summer auf dem Mikrobit ausgegeben wird.

Die Aktuelle Uhrzeit kann Binär von der Pixelmatrix des Mikrobit abgelesen werden.
Die Uhr Zeigt Stunden und Miniuten an.

Eine LED zeigt das der Mikrobit eingeschaltet ist.

Die Schnittstelle zu dem RTC IC ist mit I2C zu bewerkstelligen.

### Soll

Die Zeit soll zusätzlich über ein RGB LCD Display ausgegeben werden.
Die Schnittstelle zu dem Display erfolgt per Software SPI
Es soll ein String auf das Display geschrieben werden.
Es sollen alle ASCII Zeichen auf das Display ausgegeben werden können.
