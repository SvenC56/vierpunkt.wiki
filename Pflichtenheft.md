# Pflichtenheft
## Zielbestimmung
Es ist ein Software-Agent zu entwickeln, der das Spiel „4 gewinnt“ autonom gegen einen
anderen Spieler spielen kann. Die Kommunikation beider Spieler soll dabei über einen zwischengeschalteten
Server stattfinden, mit dem beide Spieler verbunden sind.
Die Spielzüge des Agenten sowie des Gegners sollen über ein graphisches Spielfeld nachverfolgt
werden können. Spielzüge sowie Punkte sollen automatisch in einer Datenbank abgelegt
werden und können durch den User beliebig aufgerufen und angezeigt werden. 
### Musskriterien 
### Agent:
* Der Agent muss eigenständig ohne Userinteraktion das Spiel „4 gewinnt“ spielen
können
* Die Programmierung ist durch Java SE 8 und JavaFX zu realisieren
* Die Kommunikation zwischen Agent und Server muss über zwei Schnittstellen (Dateisowie
Pusher-Schnittstelle) stattfinden können
* Ein Wechsel zwischen den beiden Schnittstellen soll zwischen den Sätzen möglich
sein
* Die Datei-Schnittstelle muss über Dateien auf Basis von Streams mit dem Server
kommunizieren können
* Die Pusher-Schnittstelle muss über Events auf Basis von Websockets mit dem Server
kommunizieren können
* Der Agent muss auf die Zugfreigabe durch den Server warten
* Der nächste Zug des Agenten ist autonom durch diesen zu berechnen und an den
Server über die entsprechende Schnittstelle zu übermitteln 
### Spiel:
* Es muss ein fehlerfreier Ablauf eines Satzes eines Spiels gespielt werden können
### Graphische Oberfläche:
* Es ist eine graphische Oberfläche zu gestalten, die den Satzstatus, den Spielstand sowie
das Spielfeld anzeigt 
* Auf der graphischen Oberfläche sollen alle Züge des aktuellen Satzes dargestellt werden

### Datenhaltung:
* In der Datenbank HSQLDB sind die Daten Gegner, Startspieler, Sieger, Punkte, Spiele,
Sätze und Züge kontinuierlich zu speichern
* Es müssen drei Abfragevarianten implementiert werden, die eine Nachverfolgung des
Spielverlaufs eines beliebigen Spiels ermöglichen 
