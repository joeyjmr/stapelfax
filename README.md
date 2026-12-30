<p align="center"><img src="bilder/icon.png" width="96" alt=""></p>
<h1 align="center">Stapelfax</h1>
<p align="center">Faxen vom Mac über deine FRITZ!Box. Kostenlos, ohne Faxgerät und ohne Faxdienst.</p>
<p align="center"><a href="../../releases/latest"><b>Laden</b></a> · <a href="FRITZBOX.md">Welche FRITZ!Box geht?</a> · <a href="../../issues/new/choose">Fehler melden oder etwas wünschen</a></p>

![Das Fenster von Stapelfax mit zwei Seiten in der Vorschau, der Empfängernummer und dem Knopf „2 Seiten faxen“](bilder/fenster.jpg)

*Brief, Name und Nummern im Bild sind erfunden.*

## Was die App macht
- **Faxt PDFs, Bilder und Texte.** Dateien ins Fenster ziehen oder den Text direkt schreiben.
- **Zeigt vorher, was ankommt.** Jede Seite steht schwarz-weiß in der Vorschau.
- **Erstellt zu jedem Fax einen Sendebericht** als PDF, mit Empfänger, Uhrzeit, Dauer und der ersten Seite im Bild.
- **Legt die Berichte ab**, wenn du willst: in einen Ordner oder an dein [Paperless-ngx](https://github.com/paperless-ngx/paperless-ngx).
- **Sagt, woran es lag**, wenn ein Fax nicht durchgeht, zum Beispiel besetzt oder kein Faxgerät am anderen Ende.

Empfangen kann Stapelfax nicht. Das erledigt deine FRITZ!Box selbst, die Hilfe in der App zeigt, wie.

## Das brauchst du
- einen Mac mit macOS 14 oder neuer, Apple-Chip oder Intel
- eine FRITZ!Box mit Telefonanschluss und Faxfunktion, im selben Netzwerk wie der Mac. Getestet ist bisher nur ein Modell, siehe [FRITZ!Box-Liste](FRITZBOX.md).

Ein Fax ist ein normaler Anruf über deinen Anschluss, es gilt also dein Telefontarif. Oberfläche und Hilfe sind auf Deutsch.

## Installieren
1. [ZIP laden](../../releases/latest) und doppelklicken. Du brauchst die Datei `Stapelfax-….zip`. „Source code“ hängt GitHub automatisch an, darin ist nur diese Beschreibung.
2. Stapelfax in den Ordner „Programme“ ziehen und öffnen.
3. Fragt macOS nach dem lokalen Netzwerk, erlaube es. Sonst findet die App deine FRITZ!Box nicht.
4. Der Assistent führt dich durch den Rest. Ist in der FRITZ!Box noch kein Fax eingerichtet, zeigt er dir Schritt für Schritt, wie das geht.

Die App ist mit einem Apple-Zertifikat signiert und von Apple auf Schadsoftware geprüft (notarisiert).

Stapelfax ist kostenlos. Wenn dir die App gefällt, freue ich mich über einen Stern ⭐ oben auf dieser Seite.

## Etwas klappt nicht oder fehlt?
[Schreib es hier](../../issues/new/choose). Dafür brauchst du ein GitHub-Konto. Ohne Konto geht es per Mail an apps@rasbach-design.com. Stapelfax ist ein Hobbyprojekt, feste Termine gibt es nicht.

**Alles auf GitHub ist öffentlich.** Bitte keine Faxnummern, Sendeberichte, gefaxten Dokumente oder Zugangsdaten.

## Was mit deinen Daten passiert
Es gibt kein Konto, keine Werbung und keine Auswertung. Die App spricht nur mit
- deiner FRITZ!Box. Sie faxt deine Seiten über deinen Telefonanschluss. Im Heimnetz ist diese Verbindung nicht verschlüsselt, das Passwort selbst wird dabei nicht übertragen,
- deinem Paperless-ngx, wenn du eins einträgst,
- rasbach-design.com, um einmal am Tag nach einer neuen Version zu sehen. Das lässt sich abschalten.

Verlauf und Berichte liegen auf deinem Mac, das Passwort im Schlüsselbund.

## Papier faxen
Mit [Stapelscan](https://github.com/joeyjmr/stapelscan) scannst du Papier und übergibst es direkt an Stapelfax. Nach dem Senden hängt der Sendebericht als letzte Seite am Dokument.

## Ist das Open Source?
Nein. Stapelfax ist kostenlos, der Quelltext ist aber nicht öffentlich. Hier findest du die App und den Platz für Fehler und Wünsche. Was du mit der App darfst, steht in der [Lizenz](LICENSE.md). Die Verbindung zur FRITZ!Box baut auf einem freien Projekt auf, es steht unter [Fremder Code](FREMDER-CODE.md).

## In English
Stapelfax is a free macOS app that sends PDFs, images and text as a fax through your own FRITZ!Box router and phone line, with a PDF transmission report. No fax service involved. The interface is German only, and the source code is not public. Reports in English are welcome.

---
[Website](https://rasbach-design.com/stapelfax/) · [Impressum](https://rasbach-design.com/impressum.html) · [Datenschutz](https://rasbach-design.com/datenschutz.html) · apps@rasbach-design.com

Stapelfax ist ein unabhängiges Programm und steht in keiner Verbindung zur FRITZ! GmbH (früher AVM). FRITZ! und FRITZ!Box sind Marken der FRITZ! GmbH, Mac und macOS sind Marken von Apple. Paperless-ngx ist ein eigenständiges Open-Source-Projekt. Die Namen stehen hier nur, um zu sagen, womit Stapelfax zusammenarbeitet.
