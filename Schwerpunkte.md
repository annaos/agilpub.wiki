Während des Praktikums habe ich viele neue Technologien kennen gelernt.

# Java 

## in-memory H2 Datenbank

Eine in-memory Datenbank wird durch Annotation innerhalb der Entity Class erstellt. Eine in-memory Datenbank ist sehr gut für die Entwicklung oder Unit-Tests geeignet. Die Datenbank kann schnell und einfach erstellt werden. Die Datenbank wird beim Start der Anwendung erstellt und beim Ausschalten gelöscht, dies macht die Nutzung im produktiven System unmöglich. Sie kann jedoch später für produktive Systeme durch eine persistente Datenbank ausgetauscht werden.
 
## Spring Boot REST-Service

Das Spring Boot ermöglicht die schnelle Erstellung von REST-Services während der Web-Entwicklung. Die CRUD-Kontroller werden mit Annotation beschrieben. Man kann in Annotationen für die Klasse beschränken, welche Requests dieser Kontroller annehmen darf. In den Annotationen für einzelne Methoden kann beschrieben werden, welche Eigenschaften, wie Code von HTTP-Response und relative URL, für diese Methode verantwortlich sind.

## Lombok

Die Bibliothek Lombok generiert `get-` und `set-` Methoden sowie `hashEquals()` und `toString()` in den Entity Klassen.

## JsonIgnore

Für die Generierung von JSON können durch die Annotations `JsonIgnoreProperty` und `JsonIgnore` einzelne Properties exkludiert werden. Dadurch werden Rekursionen vermieden.

# Angular

## fake-backend

Für eine leichtere und schnellere Entwicklung des Frontends wurde ein fake-backend programmiert. Damit wurde ermöglicht das Frontend zu entwickeln, ohne ein echtes Backend zu benötigen.

In der ersten Stufe der Entwicklung (Tabellen und Formulare) wurde anstelle dem Aufruf des Backends, der entsprechende Request abgefangen und als Ergebnis eine Dummy zurückgegeben. Später wurde das fake-backend gelöscht, nachdem die Programmierung des Backends abgeschlossen wurde.

In der zweiten Stufe der Entwicklung (Darstellung der PDF-Datei) wurde eine weiteres fake-backend programmiert. Hier wurde die eine lokal gespeicherte PDF dargestellt, anstelle diese vom Web-Server zu empfangen.

## ng2-pdf-viewer

Für die Darstellung von PDF-Dateien wurde die Bibliothek `ng2-pdf-viewer` genutzt, die mithilfe `pdf.js` das Darstellen von PDF-Dateien ermöglicht. Die Bibliothek hat viele Einstellungen, so zum Beispiel die Darstellung von Einzelseiten. Außerdem liefert das Rendering viele Events, so zum Beispiel beim Abschluss des Rendern einzelner Seiten, die für die weitere Entwicklung genutzt werden können.

## ng2-file-upload

Um ein leichteres Herunterladen der PDF-Datei zu ermöglichen, wurde die Angular-Bibliothek `ng2-file-upload` genutzt.

## Rangy

Die größten Features: Erstellen, Speichern und Darstellen von Kommentaren, wurde mit der JavaScript-Bibliothek `Rangy` entwickelt. Die Bibliothek hat mehrere verschiedene Module für verschiedene Zwecke. Das Hauptmodul liefert die aktuelle Selektion von Texten. Ein weiteres Modul ermöglicht es diese Selektion zu (de-)serialisieren. Die Selektion wird als Koordinaten von Start und Ende in der HTML-Struktur des Dokumentes gespeichert. 

## Allgemeines

Ein Merkmale der Angular Entwicklung ist die duplizierte Funktionalität. Alle dynamische Änderungen auf der Seite sollen zweimal programmiert werden: einmal direkt bei der Änderung und einmal beim Laden der Seite. 

Anbei ein Beispiel des Prozesses für die Erstellung eines Kommentares. Beim Klicken auf dem Knopf "Save" wird das Kommentar erstellt und zum Backend geschickt. Im Frontend passiert dabei Folgendes: der Text wird mit gelb markiert, beim Klick auf dem Text wird ein Event erstellt, der das Kommentar rechts darstellt. Das gleiche Verhalten soll beim Laden der Seite für alle schon existierende Kommentare stattfinden.