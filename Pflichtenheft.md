# Pflichtenheft
## 1. Zielbestimmung
Es ist ein Software-Agent zu entwickeln, der das Spiel „4 gewinnt“ autonom gegen einen
anderen Spieler spielen kann. Die Kommunikation beider Spieler soll dabei über einen zwischengeschalteten
Server stattfinden, mit dem beide Spieler verbunden sind.
Die Spielzüge des Agenten sowie des Gegners sollen über ein graphisches Spielfeld nachverfolgt
werden können. Spielzüge sowie Punkte sollen automatisch in einer Datenbank abgelegt
werden und können durch den User beliebig aufgerufen und angezeigt werden. 
### 1.1 Musskriterien 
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

### 1.2 Wunschkriterien
* Der Spielzug des Agenten muss in einer manuell einzustellenden Zugzeit errechnet
und dem Server übermittelt werden, um dem Timeout des Servers zu entgehen
* Es kann mehr als ein Satz eines Spiels gespielt werden
* Es kann ausgewählt werden, ob der User manuell gegen einen Gegner oder der Agent
autonom das Spiel spielt
* Der Agent erkennt eigenständig, wer der Gewinner ist
* Bei einem vorzeitigen Beenden des Servers, das zu einem abgebrochenen Satz führt,
kann der Agent ein nachträgliches Editieren von Ergebnissen ermöglichen. Dies geschieht,
indem alle eigenen und gelesenen Züge bis zum Abbruch automatisch gespeichert
werden, das Spiel allerdings fortgeführt werden kann.
### 1.3 Abgrenzungskriterien
* Das Spiel ist vorerst nur in deutscher Sprache erhältlich
* Eine Steuerung über die Konsole ist nicht vorgesehen
* Die Kommunikation zwischen beiden Mitspielern findet nicht direkt, sondern immer nur über den Server statt 

### 2. Produkteinsatz
Das Produkt dient zum autonomen Spiel des Spiels „4 gewinnt“ gegen andere Mitspieler. 
### 2.1. Anwendungsbereich
Die Anwendung soll im Rahmen eines Turniers gegen Anwendungen anderer Entwickler im
Spiel „4 gewinnt“ antreten. Sie wird auf einem Rechner im Computerlabor der DHBW Mannheim
installiert. Eine kommerzielle Verwendung ist vorerst nicht vorgesehen.
### 2.2. Zielgruppen
Zielgruppe der Anwendung sind der Dozent sowie die Studenten des Kurses WWI14SCA.
Dem Dozenten soll es dabei möglich sein die Anwendung eigenständig zu bedienen sowie zu
installieren, um die Anwendung bewerten zu können.
Unerfahrene Benutzer erhalten über eine mitgelieferte Dokumentation, die eine Übersicht
über den Aufbau sowie die Pflege der Anwendung liefert sowie einer Benutzeranleitung die
Möglichkeit, die Anwendung zu bedienen.
### 2.3. Betriebsbedingungen
Die Anwendung soll auf jedem beliebigen Desktoprechner des Computerlabors der DHBW
Mannheim lauffähig sein. Voraussetzung ist dabei, dass sie entsprechend der mitgelieferten
Importanleitung installiert wurde. 