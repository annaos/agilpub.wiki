Auf dieser Seite ist eine Ideenliste für weitere Features, die noch nicht implementiert sind und eine grobe Richtung für die Umsetzung zeigen.

## Datenbank

Eine in-Memory Datenbank ist sehr gut für die Entwicklung eines Prototyps, aber für die produktive Anwendung muss man eine env-Datei mit der Konfiguration zur Anbindung einer persistenten Datenbank zu erstellen.

## Login- / Registrierungsprozess (mit Passwort und csrf Token, Frontend)

Für die produktive Anwendung ist es notwendig eine Authentifizierung zu bauen. Das beinhaltet Passwort-Felder und ein csrf-Token im Formular. Außerdem soll auf dem Server eine HTTP-Authentifizierung mit Basic Authentication implementiert werden. Dazu kann man am besten das Spring Security Framework nutzen.

## Performance (Anzahl von Anfragen verringern)

Im Prototyp gibt es noch viele Möglichkeiten um die Performance zu optimieren. Es sollte eine Analyse der Anfragen an den Server gemacht werden. Eventuell werden momentan unnötige Daten geschickt, das heißt man könnte entweder die Anzahl der Anfragen reduzieren oder die Struktur der Antworten so überarbeiten, dass sie weniger Daten beinhalten. 

## Dateigröße von Uploads beschränken

Um eine Überbelastung des Servers zu vermeiden, muss man sowohl beim Abschicken des Formulars und beim Speichern auf dem Dateisystem durch das Backend die Größe der hochzuladenden Dateien prüfen und begrenzen.

## Speichern der Kommentare optimieren

In der aktuelle Implementierung wird die Position von Kommentaren als Koordinaten in einer HTML-Datei nach dem Rendern der Seite gespeichert. Das ist nicht der optimalste Weg, da jedes Update des Frameworks dieses Verhalten negativ beeinflussen kann (Position nicht mehr erkennbar). Ein weiteres Problem ist, dass bei der Farbmarkierung von Kommentaren die letzten Knoten im HTML-Baum geändert werden. Falls ein weiteres Kommentar seine Start- oder Endposition innerhalb einer existierenden Markierung besitzt, werden die Koordinaten nicht mehr korrekt erkannt.

Es gibt mehrere mögliche Lösungen das zu vermeiden. Eine davon wäre nicht den Text zu markieren, sondern die Koordinaten auf der PDF-Seite ([Demo](https://kbatyrbayev.github.io/ng-pdf-highlighter/)). Diese Lösung hat sowohl Vor- als auch Nachteile. Einerseits könnte man auch Bilder Kommentieren, anderseits wird das Kommentieren von Text, der sich über mehrere Zeilen zieht sehr schwer und über mehrere Seiten unmöglich.

Meiner Meinung nach wäre es das Beste, die zwei Ansätze zu kombinieren und zwei Kommentararten zu nutzen: Selection und Bereich. Für diese zwei Arten werden unterschiedliche Verfahren für die Positionsspeicherung benutzt. Bei einem MouseDown-Event auf ein Text-Element wird ein Text-Kommentar erstellt. Wohingegen bei einem MouseDown-Event außerhalb von Text-Elementen ein Rahmen gezogen wird, welche dem gewähltem Bereich entspricht und der diese Koordinaten speichert wird ein Bereichs-Kommentar erstellt.