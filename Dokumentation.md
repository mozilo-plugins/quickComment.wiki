# quickComment
Das Kommentar Plugin für moziloCMS

## Funktionalität
Das quickComment Plugin stellt eine Kommentarfunktion zur Verfügung, mit der die Seite einer Website von Besuchern kommentiert werden kann.

## Vorraussetzungen
Folgende Vorraussetzungen sind für das quickComment Plugin notwendig:
- moziloCMS ab Version 2.0
- Aktiviertes Javascript im Browser für den Zeichenzähler

## Download
[quickComment-master.zip](https://github.com/devmount-mozilo/quickComment/archive/master.zip) [~33 KB]

## Installation

#### moziloCMS Installer
Das Plugin kann im moziloCMS Backend unter _Plugins_ installiert werden. Dazu die gepackte Plugindatei auswählen (.zip-Datei mit exakt dem gleichen Namen wie das Plugin selbst) und mit _Install_ bestätigen. Das jetzt aufgeführte quickComment Plugin kann nun aktiviert und konfiguriert werden.

#### Manuell
Zur manuellen Installation des Plugins, wird ein Serverzugang wie FTP oder SSH benötigt.
- Die .zip-Datei entpacken und den Ordner quickComment in das Pluginverzeichnis: `<moziloroot>/plugins/` von Mozilo hochladen.
- Ordner- und Dateirechte (chmod) auf 777 für Ordner und 666 für Dateien setzen.
- Im Backend unter Plugins das jetzt aufgeführte quickComment Plugin aktivieren und die gewünschte Konfiguration setzen.

## Pluginsyntax

    {quickComment|<name>}

Gibt das komplette Kommentarmodul zurück, d.h. sowohl das Kommentarformular, als auch die Kommentarauflistung selbst.

1. Parameter `<file>`:
Der Dateinamen der Datei, in welcher die Kommentare gespeichert werden. Diese Datei ist vom Typ .txt und dient als Datenbank für die spezifische Seite. Für jeden unterschiedlichen Namen wird eine neue Datei angelegt (der Name dient also als ID). Die Datei liegt im Pluginverzeichnis: `<moziloroot>/plugins/quickComment/qc_name.txt`  
Wird auf verschiedenen Seiten das Kommentartag mit dem gleichen Namen vergeben, so zeigen auf diesen Seiten die gleichen Kommentare an, bzw. wird auf einer der beiden Seiten ein Kommentar hinzugefügt, so ist er gleichzeitig auch auf der anderen Seite hinzugefügt. Ist dieser Effekt unerwünscht, so muss einfach nur ein eindeutiger Name gewählt werden.

## Administratoreinstellungen
Folgende Administratoreinstellungen sind für dieses Plugin möglich (Defaultwerte sind im Backend grau in eckigen Klammern dargestellt):

#### Format
- _Datumsformat_: Hier eine Zeichenkette zur Datumsformatierung eingeben, entsprechend der PHP [date()](http://php.net/manual/de/function.date.php) Funktion.

- _Spamschutz aktivieren_:
Diese Option aktiviert den Spamschutz - dh. am Ende des Kommentarformulars erscheint eine Rechenaufgae als Sicherheitsabfrage, die korrekt gelöst werden muss, damit der Kommentar abgeschickt wird. Diese Option wird ausdrücklich empfohlen, um Missbrauch der Kommentarfunktion zu minimieren.
- _Zeichenbegrenzung aktivieren_:
Diese Option aktiviert eine Zeichenbegrenzung für das Kommentarfeld. Diese Option wird ausdrücklich empfohlen, um Missbrauch der Kommentarfunktion zu minimieren.
- _Zeichanzahl der Zeichenbegrenzung_:
Ist die Zeichenbegrenzung aktiviert, kann hier die maximale Zeichenanzahl eingegeben werden (z.B. 300).
- _Zeilenumbrüche in Kommentaren zulassen_:
Diese Option bildet Zeilenumbrüche im Kommentar so ab, wie sie im Eingabefeld eingegeben wurden. Achtung: Kommentare können bei Aktivierung dieser Option u.U. sehr lang werden.
- _Datumsformat_:
Hier kann das Datumsformat für die Anzeige des Datums in Kommentaren festgelegt werden. Ein zur PHP date() Funktion kompatibles Format eingeben, z.B. d.m.y
- _Zeitformat::
Hier kann das Zeitformat für die Anzeige der Zeit in Kommentaren festgelegt werden. Ein zur PHP date() Funktion kompatibles Format eingeben, z.B. H:i
- _Mindestzeit zwischen 2 Kommentaren_:
Mindestzeit zwischen 2 Kommentare der gleichen IP in Sekunden, um zu schnelles Hintereinanderposten zu verhindern.
- _Trennzeichen zwischen Datum und Uhrzeit_:
Das Zeichen, das zwischen Datum und Uhrzeit im Header der einzelnen Kommentare steht.
- _Wie sollen die Kommentare sortiert werden?_:
Kommentare nach Datum aufsteigend oder absteigend sortieren.
- _Template für das Kommentarformular_:
Hier kann das Template für die Anzeige des Kommentarformulars selbst konfiguriert werden. Dabei gibt es folgende Tags: 
    - `{MESSAGE}` Platzhalter für Systemnachrichten
    - `{NAME}` Platzhalter für das Eingabefeld "Name"
    - `{COMMENT}` Platzhalter für das Eingabefeld "Kommentar"
    - `{CHARLIMIT}` Platzhalter für die aktuelle Zeichenanzahl im Kommentarfeld
    - `{SPAM}` Platzhalter für die Anti-Spam Abfrage
    - `{SUBMIT}` Platzhalter für den Absende-Button
- _Kommentarformular_:
Legt die Reihenfolge von Kommentarformular und Kommentaren fest.
Mailadresse für Bestätigungsmail: Wird dieses Feld ausgefüllt, wird bei jedem neuen Eintrag eine Bestätigungsmail versendet.
- _Bestätigungsmail_:
An diese Mailadresse wird eine Bestätigungsmail verschickt, sobald ein neuer Kommentar geschrieben wurde.
- _Username_:
Hier den Benutzernamen des Benutzers angeben, der im Frontend Kommentare löschen darf. Sobald dieser sich im Frontend anmeldet, findet dieser an jedem Kommentar im Frontend einen Entfernen-Button [X]. Nach der Bestätigung ist der entsprechende Kommentar gelöscht.  
**Achtung**: Das Löschen von Kommentaren benötigt das AccessControl Plugin und kann nicht rückgängig gemacht werden!

## Beispiel

    {quickComment|kontakt}

Ausgabe:

![quickcomment](https://cloud.githubusercontent.com/assets/5441654/24474347/a39f053e-14cc-11e7-8ce3-f835c29c00dc.gif)

## Lizenz
Das Plugin steht unter der GNU General Public License (GPL) v3, oder frei nach Wahl jede folgende Version. Jegliche Hinweise auf Autor und Urheber müssen erhalten bleiben.

## Sonstiges

#### Sprachen
- Frontend: Deutsch, Englisch
- Backend: Deutsch, Englisch

---

Falls dir dieses Plugin gefällt — ich freue mich immer über eine kleine Unterstützung:

<p align="center">
  <a href="https://www.buymeacoffee.com/devmount" target="_blank">
  <img alt="Spendiere mir einen Kaffee" title="Spendiere mir einen Kaffee" src="https://user-images.githubusercontent.com/5441654/44213163-60a91100-a16d-11e8-9d5d-7d862cae7b7c.png">
  </a>
</p>