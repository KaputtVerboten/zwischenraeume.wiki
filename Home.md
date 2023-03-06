# Zwischenräume

## Einführung

Eine erste Unterteilung in der Betrachtung, Herangehensweise und Planung einer Digitalproduktion nehmen wir zeitlich vor. Dabei gibt es 3 Phasen, die **_Davor-_**, **_Dabei-_** und **_Danach-Phase_**. Für jede dieser Phasen werden im folgenden wichtige Aspekte aufgelistet und weiter unterteilt hinsichtlich der Gewerke. Hier kommt es auch zu Überschneidungen.

## Phasen

### Davor

Planungs- und Recherchephase

#### Technik

- POC (Proof of concept) - Detailstudien
  - Einzelne Ansätze zur Umsetzung/Implementierung technischer Aspekte sollten Modular ausprobiert werden (welche Technologie eignet sich / skaliert etc.)
  - Auswirkung auf andere Gewerke mitdenken / abstimmen
  - Integration/Schnittstellen testen (funktionieren die Technologien im Zusammenspiel)
  - Nicht das ganze System als ganzes prototypisch umsetzen, sondern in dieser Phase sicherstellen, dass die einzelnen Komponenten das tun was man will
- Unterschiedliche Ansätze: move fast and break things vs. move slow and fix things
- Schon hier bedenken: Flüchtigkeit des Theaters vs. Nachhaltigkeit der Technik
- Schnittstelle zwischen Künstler:in und Technik (Crashkurse)
- Realitätsabgleich - Kickoff
  - Alle bereiten sich so auf dieses Meeting vor, mit der Prämisse: "Alles ist möglich"!
  - => es soll verhindert werden, dass wir schon am Anfang die Scheere im Kopf haben
  - => dieses Meeting ist dann dafür da, zu klären, was prinzipiell machbar und umsetzbar ist (auf einer sehr abstrakten Makroebene)
- Hardware Planung
  - Verfügbarkeit von Hardware (Lieferzeiten und Menge)
  - an Ersatzgeräte denken! (kann gerne mal einen Kurzen geben und dann ist der Chip durch...)
- Netzwerk / Internet
  - braucht man? (Internet)
  - wie viele Clients / Devices? 
  - Internet / LAN für die Produktion oder auch für das Publikum?
  - evtl. Backup für Internetzugang
- Apps für's Publikum
  - Verfügbarkeit / Stores => Ansatz der Technologiewahl (welche Resourcen braucht man -> vor allem Entwicklerinnen und Entwickler (Programmierer ist nicht gleich Programmierer)
  - Zugänglichkeit / Barrierefreiheit
    - haben die Leute die Geräte? Muss man die ausgeben oder hat man Ersatzgeräte etc... 
    - Möglichkeiten das Handy zu laden
- Datensicherheit / Datenhygene
  - welche Daten werden gesammelt?
  - müssen die persistiert / nach der Show gelöscht werden?
  - sind persönliche oder sonstwie kritische Daten dabei?


#### Dramaturgie

- Wichtig: Kommunikation  
  - Erklärung, Workshop, Anleitung für Kunstschaffende, um Tech-Basiswissen zu erlangen  
  - Noch vor Zusammenarbeit "Warm-up", sich kennenlernen

(Projektspezifisches Glossar) (naming convention)

Problem: Kunstschaffende fühlen sich nicht "equippet" genug um diese "neuen Welten" zu betreten.  
- Finanzielle Mittel für Weiterbildungen  
- Tauziehen der beiden Seiten

- Alte Strukturen sind nicht mehr zielführend – Bereitschaft, auf Augenhöhe zu arbeiten (Devs nicht als Dienstleistende, "Handwerker\*innen"), dann können aus dieser Richtung auch inhaltlich und künstlerisch wichtige Beiträge kommen.

- Bevor ein Konzept entwickelt wird muss die technische Seite bedacht und einbezogen werden.

- Vor allem an den Staatstheatern gibt es noch alteingessene Strukturen (Regie - hierarchisch, Idee des "Genies"). In freier Szene ist das schon anders – super z.B. Fonds Dakü: man muss erstmal forschen, (ergebnis)offenere Prozesse möglich

- ProgrammiererInnen brauchen genug Zeit im Probenzeitraum, TechnikerInnen sollten genauso in den kreativen Prozess eingebunden werden wie die KünstlerInnen (bzw. sind automatisch in Entscheidungen von Machbarkeit eingebunden, die dann Konzepte wieder beeinflussen können)  

#### Dokumentation / Wartung / Archivierung  

- Ressourcen für Dokumentation einplanen (Zeit, Geld, Personal)  

- Auswahl der Software / Hardware auch im Hinblick auf Wartbarkeit / Haltbarkeit auswählen

- Fragen klären: Auf welche Dauer ist ein Projekt angelegt (Auf-/Durchführung / mögliche spätere wissenschaftliche Zugänglichkeit / Archivierung) -> dies hat Auswirkungen auf Auswahl von Komponenten / Speicherung von Backups / Dokumentation  

- Frage: Wie lange kann man das Kunstwerk pflegen? Abhängig von Ressourcen Zeit, Geld

*   laufende Kosten (Server / Services / Reparaturen / Wartung von Hardware)
  

#### Safety / Security  

- Wenn man plant User freie Eingaben machen zu lassen / zu Posten (Texte, Audio, Bilder, Video etc.), muss man Themen wie Datenschutz (der postenden Zuschauer\*innen / der anderen Zuschauer\*innen / Recht am eigenen Bild) / Urheberrecht / Vandalismus beachten  

### Dabei

#### Technik  

*   Annahme: mit Begin der Probenphase mit Schauspieler\*innen oder Performer\*innen sind die berühmten 80% der Soft- und Hardwarekomponenten fertig
*   Gemeinsam vereinabarter Zeitpunkt für Featurefreeze
*   Onboarding für's Team  
    *   Synchronisation:  
        *   Inhaltliche Ebene: finden einer gemeinsamen Sprache, Erstellen eines Glossars, Begriffe/Wording definieren
        *   Techn. Ebene: klären wie funktioniert die Technik! Zusamenhänge und Abhängigkeiten, Was geht und was nicht? Sicherstellen/Vermitteln eines Verständnisses der Systemarchitektur/Systemdesigns auf konzeptioneller Ebene  
            
        *   Ziel: Alle Gewerke sind in der Lage konstruktiv am Enstehungsprozess des Werks zu partizipieren   
            
    *   dies sollte möglichst früh passieren im Projekt da die zu entwickelnden Inhalte das vorraussetzen können/sollen  
        
*   Zeitplanung / Meilensteine defieren
    *   In Abstimmung mit den anderen Gewerken um sicherzustellen, dass zu gegebenen Zeitpunkten bestimmte Funktionalitäten / Tools zur Verfügung stehen
    *   Wichtig: einplanen von Tech-only Arbeitsphasen (also die Zeit, die die Entwickkler\*innen brauchen um die Soft- und Hardware zu implementieren)  
        *   geteilte Probenphasen (tech-only oder nicht)  
            
    *   \=> das z.B. die Schauspieler\*innen damit arbeiten können oder z.B. Playtests (mit oder ohne Testpublikum) geplant und durchgeführt werden können
*   Prototyping => zur Verfügungstellung der Soft- und Hardware in einen Prototyp-Stadium => für die Proben und für Playtests (siehe oben)  
    
*   Klare Trennung von Proben-, Entwicklungsphase und Aufführungsphase
    *   Ziel der Proben- und Entwicklungsphase ist das finale techn. Produkt zur Verfügung zu stellen (implementiert und getestet)
    *   Ziel der Aufführungsphase -> ausschliesslich Maintenance und Datenhygiene zu betreiben  
        
*   Plan erstellen, was für jede Aufführung vorbereitet werden muss bzw. wie das Onboarding des Publikums ablaufen soll sowie eine Checkliste für die Inspizienz  
    
*   Dokumentation währenddessen erstellen und aktuell halten  
    

#### Dramaturgie  

- Akzeptanz dafür dass auch beide Seiten eine andere Sprache sprechen. Es muss also eine ähnliche Sprache gefunden werden aber nicht dieselbe.  
- Gemeinsame Sprache finden, Terminologie, Vokabular, "echter" Austausch – Regie als Übersetzungsjob

- Man braucht Pausen **(Programmierung braucht Zeit),** alte Strukturen verändern, effektivere Treffen und Absprachen

- Beweglichkeit der kreativen Prozesse, immer schauen was technisch auch möglich ist  
- Lust auf Fehler  
- Technik kann erstmal eine Einschränkung vorgeben, diese kann aber auch als Rahmen genutzt werden  
- Technik kann oft auch die Dramaturgie vorgeben und dominieren, verändert also automisch den kreativen Prozess

- Interative Prozesse sind sinnvoll (Schleife aus Idee > Prototyp > Testen > Evaluieren und Idee anpassen)

- Akzeptanz dafür dass auch beide Seiten eine andere Sprache sprechen. Es muss also eine ähnliche Sprache gefunden werden aber nicht dieselbe.

- Finanzierung der technischen Seite muss bedacht werden > Würdigung der Zeit der Techniker:innen – dadurch präzisere Ideen mit ihnen besprechen: Win-Win-Situation

- Technik im Bühnengeschehen = Mitspielerin, weiterer Charakter, der von den Darstellenden untersucht und vertraut gemacht werden muss  
- Technik hat eine besondere Präsenz auch der Bühne, dessen müssen SchauspielerInnen sich bewusst sein

- auch Publikum besitzt eigene Sprache + Verständnis, die bei der Entwicklung mit beachtet werden muss   --> wer kümmert sich um diese Übersetzungsleistung, inwiefern sind Techniker\*innen + Künstler\*innen daan beteiligt  

#### Dokumentation / Wartung / Archivierung  

- Software:

*   Auswahl
    *   Open Source zu empfehlen
    *   Proprietäre Software / Software as a Service problematisch (Problem bei neuen Softwareversion / Pleite des Herstellers / Einstellung der Software)
*   Versionierung von Software (Git / Images von Raspberry Pi SD-Karten)
*   Gültigkeit von Zertifikaten 

- Hardware:

*   Hardware stabil genug bauen

- Wissenstransfer einplanen und durchführen (damit nicht nur eine Person weiß wie alles geht)

- Benutzbarkeit für externes Personal sicherstellen (Spielstätten)

- technische Umsetzung, Idee hinterfragen, und schauen ob es eine nachhaltigere Alternative gibt (z.B. App und Webseite)  

#### Safety / Security  

- Cleanup nach jeder Aufführung (Löschen von Personenbezogenen Daten usw...) 


### Danach

#### Technik  

*   Lagerung (Hardware) / Archivierung (Software und Assets)
*   Debrief => Lessons learned => in die Dokumentation mit aufnehmen
*   Cleanup
    *   Accounts/Services usw. sichern ggf. kündigen (auch google docs, trello und co)  
        
    *   Daten sichern
        *   ggf. auch löschen (bei personenbezogenen oder anderweitig kritischen Daten)  
            
*   siehe ebenfalls Abschnitt Dokumentation / Wartung / Archivierung  
    

#### Dramaturgie  

Nach dem Stück ist vor dem Stück

- Evaluation der Arbeitsprozesse + nachhaltig in neues Projekt mitnehmen = nicht immer bei 0 starten  
- Technik muss aktuell gehalten werden, Bewusstheit dafür, dass Technik sich ständig weiterentwickelt

- Dokumentation, Weiterentwicklung der Projekte, eventuell Übertragung in andere Formate (Games, Installation, (Making-Off-) Video,...) 

- ProgrammiererInnen brauchen gut aufbereiteten Code, das ist VIEL Arbeit  
- Übergabe wenn möglich nicht nur schriftlich, sondern auch persönlich  

#### Dokumentation / Wartung / Archivierung  

- Hardware

*   richtig lagern (Akkus!)
*   Hardware vorrätig halten / Ersatzteile
*   Hardware Versionen die für bestimmte Software notwendig sind

- Software

*   Betriebssysteme auf Geräten nicht updaten ist manchmal notwendig
*   backups (keep in mind: haltbarkeit von Festplatten SSD und HD)
*   Software / Apps webseiten pflegen, wer machts? Aufwand / Geld einplanen  
    

#### Safety / Security  
