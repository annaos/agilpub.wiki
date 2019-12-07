# Frontend für den agilen Publikationsprozess.

## Komponenten

Die Komponenten befinden sich im Ordner `./src/app/`. Die Anwendung besteht aus 10 Komponenten. Zugang zu den meisten Komponenten ist erst nach dem Login möglich (Ausnahme: **app**, **home**, **login**, **register**). Diese Beschränkung ist durch `./src/app/_guards/auth.guard.ts` implementiert.

#### **app** Komponente

Die Hauptkomponent der Applikation. Sie beinhaltet die Navigationsleiste und den Kontainer für die restlichen Komponenten.

#### **home** Komponente

Die Home-Komponente ist die einzigste vollkommen statische Komponente. Sie beinhaltet die Begrüßungsseite mit der Beschreibung aller implementierten Features.

#### **login** Komponente

Die Login-Komponente beinhaltet das Loginformular für die Identifizierung von Nutzern. Diese Komponente erscheint bei allen nicht-authentifizierten Anfragen an geschützte Komponenten.

#### **register** Komponente

Die Komponente beinhaltet ein Registrierungsformular. Beim Abschicken eines validen Formulars wird ein neuer Nutzer erstellt und automatisch authentifiziert, so dass er keinen weiteren Login braucht.

#### **user-list** Komponente

Die Komponente erscheint beim Klick auf den Link "Users" in der Navigationsleiste und zeigt eine Liste mit allen gespeicherten Nutzern. Die Komponente ist nur für eingeloggte Nutzer sichtbar.

#### **document-list** Komponente

Auflistung aller gespeicherten Dokumente und Tags. Dokumente sind in zwei Kategorien geteilt: Dokumente des angemeldeten Nutzers und aller anderen Nutzern. Beim Klick auf einen Tag werden in beiden Kategorien nur Dokumente gezeigt, die entsprechenden Tag besitzen. Beim erneuten Klick auf den Tag, wird der Filter gelöscht und wieder alle Dokumente angezeigt.

#### **document-form** Komponente

Ein Formular zur Erstellung eines neuen Dokumentes und seinen ersten Version.

#### **document-version-list** Komponente

Eine Auflistung aller Versionen von einem Dokument. Hier werden unter anderem alle Tags von diesem Dokument angezeigt. Der Besitzer des Dokumentes findet hier die Möglichkeit zugewiesene Tags zu löschen.

#### **document-version-form** Komponente

Ein Formular zur Erstellung neuer Versionen eines existierenden Dokumentes.

#### **document-version-file** Komponente

Anzeige der PDF-Datei für entsprechende Version. Besitzer des Dokumentes kann hier weitere Tags hinzufügen. Hier können Nutzer die PDF-Datei herunterladen, für ausgewählte Texte Kommentare hinterlassen und das gesamte Dokument bewerten. Kommentare sind offen und jeder Nutzer kann für alle Dokumente Kommentare hinterlassen und Kommentare für alle Dokumente sehen. Nutzer können nur eigene Kommentare löschen.

## Services

Verbindung mit dem Backend ist nur durch Service-Klassen ermöglicht. Services befinden sich im Ordner `./src/app/service/`.

* **user** Service: Besteht aus HTTP-GET Requests von alle Nutzern und HTTP-POST Request für das Speichern eines neuen Nutzers
* **document** Service: Ermöglicht den Aufruf von allen Dokumenten aus dem Backend oder spezifisch für einen bestimmten Nutzer oder über die Dokument-Id. Ermöglicht das Speichern von Dokumenten.
* **tag** Service: Ermöglicht den Aufruf aller Tags aus dem Backend oder spezifisch alle Tags für ein bestimmtes Dokument. Ermöglicht das Löschen und das Speichern von einzelnen Tags.
* **document-version** Service: Ermöglicht den Aufruf aller Versionen eines Dokumentes aus dem Backend oder über die Version-Id, Aufruf der PDF-Datei für eine bestimmte Version. Ermöglicht das Speichern von Versionen.
* **score** Service: Ermöglicht den Aufruf der Bewertung bestimmter Nutzer für ein bestimmtes Dokument. Ermöglicht das Speichern von Bewertungen.
* **comment** Service: Ermöglicht den Aufruf aller Kommentare aus dem Backend oder spezifisch alle Kommentare für einer bestimmte Version oder Kommentar-Id. Ermöglicht das Löschen und Speichern von Kommentaren.
* **authentification** Service: Steuert Login-, Logout- und Registrierungsprozess. Speichert eingeloggte Nutzer in Cookies und erlaubt geschützte Komponenten zu sehen.

## Pipes

Im Rahmen des Projektes wurden Angular-Pipes erstellt, um die Darstellung in HTML zu erleichtern und vereinheitlichen. 

* In `./src/app/_helpers/created-date-format-pipe.ts` liegt eine Pipe um das Erstellungsdatum überall innerhalb der Application gleich darzustellen. 
* In `./src/app/_helpers/document-pipe.ts` liegen zwei Pipes, welche die Darstellung von verschiedenen Feldern in Dokumenten erleichtern. `getLastVersion` liefert die Id der letzten Version (um die URL zu konstruieren). `getTagsPipe` liefert eine formatierte Auflistung aller Tags, durch eine Komma getrennt.

## Auflistung zusätzlicher Bibliotheken

* **ng2-file-upload**: Formularfeld für Dateiupload
* **file-saver**: Zum Herunterladen von Dateien
* **ng2-pdf-viewer**: PDF-Viewer (nutzt pdf.js) inklusive text-rendering Modul
* **rangy**: Rangy und Selektion Module inklusive Serialization von Selektionen
* **bootstrap**: CSS-Styles

## Environments

Im Ordner `./src/environments/` liegen Einstellungen für Prod- und Dev-Umgebungen. Zum Beispiel ist in `environment.prod.ts` der API Endpunkt für die produktive Umgebung und in `environment.ts` API Endpunkt für die lokale Umgebung: localhost mit entsprechendem Port hinterlegt.
