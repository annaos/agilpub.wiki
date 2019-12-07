# REST-Service für agilen Publikationsprozess.

Das Backend besteht aus 6 Entities und jeweils einem CRUD-Controller für jede davon. 

* **User** speichert Nutzer des Systems.
* **Dokument** hat 1-n Beziehung zu User. Hier wird der Name der Dokumente gespeichert. Die Entität ist Eingangspunkt zur Versionierung von einzigen Artikeln. Besitzt ein transientes Feld: Score, welches immer beim Anfragen von Dokumenten, eine durchschnittliche Bewertung berechnet.
* **Dokumentversion** hat 1-n Beziehung zu Dokumenten und speichert unter anderem den Namen der PDF-Datei (zufällige r String), unter dem die Datei im Filesystem gespeichert wird.
* **Kommentar** hat 1-n Beziehung zu Dokumentversion, Koordinaten vom gewählten Text und 1-n Beziehung zu User. Hier werden Kommentare jeweiliger Nutzer zur jeweiligen Stelle in der Dokumentversion gespeichert. 
* **Score** hat 1-n Beziehung zu Dokument und 1-n Beziehung zu User. Ermöglicht des Speichern eines Score-Eintrag per Dokument und User. Score kann eine Wertigkeit zwischen -3 bis 3 besitzen. Bei Anfragen eines Dokumentes per REST-Service, werden die zugehörigen Score-Einträge nicht mitgeliefert, sondern es wird gleich eine durchschnittliche Bewertung berechnet und nur diese Bewertung mitgeliefert.
* **Tag** hat n-n Beziehung zu Dokument. Das ist die Sammlung von unique Tags, die im System existieren. Bei der Zuordnung eines Tags zum Dokument wird den Eintrag in der n-n Tabelle erstellt.


## Datenbank

Für Entwicklungszwecke wurde eine in-memory H2 Datenbank genutzt. Die Datenbank wird erstellt beim Start der Anwendung und beim Ausschalten wieder gelöscht.


## File storage service

Es ist ein Service implementiert, welcher für das Speichern und Runterladen von Dateien im Filesystem verantwortlich ist.
