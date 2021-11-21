## Erstes Gespräch
* Stammliste soll zu Terminliste generiert werden, die ausgedruckt werden kann
* 10 Therapeuten sind in 20-Minuten-Slots von 7:00 bis 20:00 verfügbar
* Stammliste = Liste der regelmäßigen Terminen
* Terminliste = Tagesaktuelle Liste, in denen kurzfristige Termine eingetragen werden
* DIN A3 Drucker (Druck und Scan) soll genutzt werden - Angebote raussuchen
* Neuer Laptop soll genutzt werden - Angebote raussuchen
* Generierung der Liste nicht an Feiertagen
* Rechnung stellen - Klären wegen Kleinunternehmerregel
* Daten des Terminkalenders: Patientenname, Zeitslot, Therapeut
* Patientendaten sollen nicht im System sein
* Endresultat ganz am Ende: Digitaler Kalender wird ausschließlich genutzt
* Kein Anschluss ans Web

## Mögliche Sprachen
* JavaFX 
* Electron

## Lösungsmöglichkeiten

### Geringer Umfang
Umsetzung der Stammliste in Excel mit einzelnen Tabellenblättern für Wochentage.  
_Aufwand: 10 Stunden_   
_Kosten: 160 €_  

**Pro**
* Schnell umsetzbar
* Geringer Kostenaufwand

**Kontra**
* Office-Lizenz nötig (ggf. schon da)
* Erweiterungen (Terminfindung, Ausdruck von Terminzetteln für Patienten etc.) später werden deutlich komplexer
* Zeitliche begrenzte Termine (z.B. 6 Termine, danach raus aus der Stammliste) lassen sich nicht hinzufügen
* Druck lässt sich nicht mit Daten versehen oder an Feiertagen aussetzen

### Mittlerer Umfang
Umsetzung einer Desktop-Anwendung, um die Stammliste zu pflegen, zu speichern und für eine gewählte Zahl an Tagen ausdrucken zu lassen.  
_Aufwand: x Stunden_   
_Kosten: x €_  

**Pro**
* Einfach erweiterbar, wenn neue Anforderungen kommen
* Keine besonderen Anforderungen an Laptop

**Kontra**
* Höherer Zeit-/Kostenaufwand als Excel-Liste

### Hoher Umfang
Umsetzung einer Desktop-Anwendung, um die Stammliste zu pflegen, zu speichern und für eine gewählte Zahl an Tagen ausdrucken zu lassen. Zusätzliche Möglichkeit einzelne Termine einzutragen, Stammpatienten für begrenzte Zeit einzutragen, Terminzettel für Patienten drucken zu können und Terminbuch komplett digital führen zu können.  
_Aufwand: x Stunden_    
_Kosten: y €_    

**Pro**
* Kein A3-Drucker nötig
* Etwas geringerer Aufwand, als wenn diese Lösung erst später "hinzugebaut" wird -> Rüstzeit

**Kontra**
* Höherer Zeit-/Kostenaufwand als Excel-Liste
* Zusätzliche Features ggf. (noch) nicht hilfreich/von Nöten
