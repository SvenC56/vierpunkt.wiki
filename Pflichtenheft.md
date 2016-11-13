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

### 3. Produktübersicht
Das folgende Anwendungsfalldiagramm (Abbildung 1) stellt die Funktionen sowie Akteure der Anwendung dar. 
![Picture](http://i.imgur.com/5DAuG4Z.png)
Es gibt in dem System „4 gewinnt“ drei Akteure – den User, den Agenten sowie den Server. Da hier lediglich die eigens entwickelte Anwendung dargestellt wird, ist der gegnerische Agent nicht aufgeführt. 
Für eine weitere Übersichtlichkeit wurden ebenfalls die Datenbank sowie die graphische Oberfläche als Akteure nicht aufgeführt.

### 4. Produktfunktion
Es ist anzumerken, dass der Server bereits implementiert wurde und über eine der beiden Schnittstellen kontaktiert wird. Sämtliche Funktionen des Servers sind demnach bereits vor-handen und sollen daher an dieser Stelle keine weitere Erwähnung finden. 

### 4.1. Benutzerfunktionen
/F100/ 
* Geschäftsprozess: 		Konfiguration des Spiels
* Vorbedingung: 		Anwendung ist auf dem Rechner installiert und gestartet 
* Nachbedingung Erfolg: 	User kann das Spiel starten 
* Nachbedingung Fehlschlag:	User kann das Spiel nicht starten 
* Akteure:			User
* Auslösendes Ereignis:		Anwendung wurde gestartet 
* Beschreibung: 		Eingabe der Zugzeit in das entsprechende Eingabefenster

/F110/
* Geschäftsprozess: 		Spiel starten
* Vorbedingung: 		Das Spiel ist konfiguriert (/F100/)
* Nachbedingung Erfolg: 	Warten auf die Zugfreigabe durch den Server 
* Nachbedingung Fehlschlag:	Spiel startet nicht 
* Akteure:			User
* Auslösendes Ereignis:		User drückt auf „Spiel starten“ 
* Beschreibung: 		User drückt auf „Spiel starten“, Agent wartet auf Spielfreigabe 				durch den Server  

/F120/
* Geschäftsprozess: 		Daten anzeigen
* Vorbedingung: 		Der Agent hat bereits Spiele gespielt (/F110/) 
* Nachbedingung Erfolg: 	gewünschte Daten werden angezeigt 
* Nachbedingung Fehlschlag:	es werden keine Daten angezeigt 
* Akteure:			User, Datenbank
* Auslösendes Ereignis:		User gibt an, welches vergangene Spiel er nachverfolgen will
* Beschreibung: 		User gibt ein, welches Spiel er nachverfolgen will, Suche in der Datenbank, Datenbankabfrage wird auf der graphischen Oberfläche dargestellt  

/F130/
* Geschäftsprozess: 		Thema der graphischen Oberfläche ändern
* Vorbedingung: 		Der Agent wurde geöffnet 
* Nachbedingung Erfolg: 	Die graphische Oberfläche wird angepasst  
* Nachbedingung Fehlschlag:	die graphische Oberfläche ändert sich nicht 
* Akteure:			User, graphische Oberfläche, Agent 
* Auslösendes Ereignis:		User gibt an, welches graphische Thema er sehen möchte
* Beschreibung: 	User gibt ein, welche Oberfläche er sehen möchte, Spielfeld sowie Spielsteine werden entsprechend angepasst 

### 4.2. Agentfunktionen 
/F200/
* Geschäftsprozess: 		Spielzug generieren 
* Vorbedingung: 		Spiel ist gestartet (/F110/), Agent ist an der Reihe, Gegnerischer Zug wurde empfangen (/F220/) 
* Nachbedingung Erfolg: 	Zug ist berechnet und wird dem Server mitgeteilt (/F210/) 
* Nachbedingung Fehlschlag:	Time-Out durch den Server 
* Akteure:			Agent
* Auslösendes Ereignis:		Zugfreigabe durch den Server 
* Beschreibung: 		Auf Basis der implementierten Logik und vorheriger Züge wird neuer möglicher Spielzug generiert 

/F210/
* Geschäftsprozess: 		Zug mitteilen
* Vorbedingung: 		Der Spielzug wurde berechnet (/F200/) 
* Nachbedingung Erfolg: 	Warten auf die Antwort des Servers, Speicherung der Daten 
				
(/F230/) 
* Nachbedingung Fehlschlag:	Time-Out durch den Server 
* Akteure:			Agent
* Auslösendes Ereignis:		Zug wurde generiert (/F200/) 
* Beschreibung: 		Auf Basis der entsprechenden Schnittstelle wird die Information über den nächsten Zug an den Server übermittelt  

/F220/
* Geschäftsprozess: 		Zug empfangen
* Vorbedingung: 		Der Gegner hat gezogen 
* Nachbedingung Erfolg: 	Der nächste Zug kann berechnet werden (/F200/) 
* Nachbedingung Fehlschlag:	Time-Out durch den Server 
* Akteure:			Agent, Server
* Auslösendes Ereignis:		Server sendet über entsprechende Schnittstelle den gegnerischen Zug  
* Beschreibung: 		Je nach Schnittstelle wird der Zug des Gegners ausgelesen

/F230/
* Geschäftsprozess: 		Daten speichern
* Vorbedingung: 		Zug an Server übermittelt (/F210/) 
* Nachbedingung Erfolg: 	Daten werden in der HSQLDB abgelegt 
* Nachbedingung Fehlschlag:	Daten können nicht gespeichert werden  
* Akteure:			Agent, Datenbank
* Auslösendes Ereignis:		Agent sendet Zug an den Server und ist nicht an der Reihe 
* Beschreibung: 		Daten des Spiels werden in der Datenbank abgelegt 
 
/F240/
* Geschäftsprozess: 		Spielzüge graphisch anzeigen
* Vorbedingung: 		Zug an Server übermittelt (/F210/) bzw. gegnerischen Zug empfangen (/F220/) bzw. Daten werden angezeigt (/F120/)
* Nachbedingung Erfolg: 	Spielsteine werden in der graphischen Oberfläche angezeigt 
* Nachbedingung Fehlschlag:	Spielsteine werden nicht korrekt positioniert 
* Akteure:			Agent, graphische Oberfläche, Datenbank
* Auslösendes Ereignis:		Agent sendet Zug an den Server bzw. Agent empfängt gegnerischen Zug durch den Server oder Daten eines vergangenen Spiels werden aufgerufen   
* Beschreibung: 		Spielsteine werden an der korrekten Position im graphischen 
				Spielfeld angezeigt 
