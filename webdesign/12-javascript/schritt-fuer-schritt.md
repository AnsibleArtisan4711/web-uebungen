# Modul 12: JavaScript für interaktive Webseiten: Schritt für Schritt

*Erstellt am 18.12.2026.* Diese Anleitung führt durch die Etappe des Moduls im Portfolio. Die Übungen mit ihren Aufgaben und Musterlösungen stehen in den Dateien `12.1-…` und folgenden; der fertige Stand liegt in [`../portfolio/modul-12/`](../portfolio/modul-12/).

## Hintergrund

Das Portfolio funktioniert auch ohne JavaScript. Skripte verbessern es nur (Progressive Enhancement). So fällt bei einem Fehler nichts Wichtiges aus.

Etappe im Portfolio: Menü, Projektfilter, Blog-Suche, Formularprüfung, FAQ und Tests, alles mit Progressive Enhancement.

## Vorbereitung

Arbeite in deinem Ordner `mein-portfolio` weiter, den du in Modul 11 fertiggestellt hast. Wenn du das nicht hast, kopiere den Stand des Vormoduls aus [`../portfolio/modul-11/`](../portfolio/modul-11/) in einen neuen Ordner. Die Werkzeuge stehen in [`../werkzeuge-einrichten.md`](../werkzeuge-einrichten.md).

## Schritte

### Schritt 1: Einbindung

Binde Skripte mit `defer` ein. Der Ordner `js/` enthält die Logik, `tests/` die Tests.

### Schritt 2: Bausteine

Baue Menü, Projektfilter, Blog-Suche, Formularprüfung und FAQ. Jeder Baustein prüft zuerst, ob sein Element im DOM vorhanden ist.

### Schritt 3: Tastatur

Bedien jeden Baustein nur mit der Tastatur.

### Schritt 4: Ohne JavaScript

Schalte JavaScript in den DevTools aus (Befehlsmenü Strg+Umschalt+P, „Disable JavaScript“) und prüfe, dass jede Seite benutzbar bleibt.

### Schritt 5: Konsole

Prüfe, dass in der Konsole keine Fehler stehen.

### Schritt 6: Tests

Führe im Ordner des Portfolio-Stands `npm test` aus (Node.js erforderlich). Im Container ausgeführt: 6 Tests, alle bestanden.

## Kontrolle

Das Modul ist fertig, wenn Folgendes zutrifft (gleiche Liste wie in der README):

- [ ] Alle Seiten funktionieren mit ausgeschaltetem JavaScript
- [ ] Skripte sind mit `defer` eingebunden
- [ ] Menü, Filter, Suche und Formular sind per Tastatur bedienbar
- [ ] Keine Fehler in der Konsole
- [ ] `npm test` läuft durch (6 Tests)
- [ ] `docs/js-review.md` ist ausgefüllt

## Kennzeichnung

Die Schritte wurden aus dem Portfolio-Stand des Moduls und den Übungen abgeleitet. Ausgeführt wurden nur die in den Schritten ausdrücklich genannten npm-Skripte, am 18.12.2026 im Cloud-Container (Linux). Alles andere, vor allem Browser-Schritte, Prüfungen im Validator, Lighthouse und der Test mit Hilfstechnik, ist **nicht ausgeführt**.
