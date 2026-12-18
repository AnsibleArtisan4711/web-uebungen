# Modul 20: Qualitätssicherung, Validierung und Wartbarkeit: Schritt für Schritt

*Erstellt am 18.12.2026.* Diese Anleitung führt durch die Etappe des Moduls im Portfolio. Die Übungen mit ihren Aufgaben und Musterlösungen stehen in den Dateien `20.1-…` und folgenden; der fertige Stand liegt in [`../portfolio/modul-20/`](../portfolio/modul-20/).

## Hintergrund

Qualitätssicherung hört nicht beim Programmieren auf. Validatoren, Reviews und Dokumentationsregeln halten das Projekt über die Zeit wartbar.

Etappe im Portfolio: Qualitätssicherung: Validatoren, Review-Material, Namens-Check, Browser-Tests und Dokumentationsstandards im Portfolio.

## Vorbereitung

Arbeite in deinem Ordner `mein-portfolio` weiter, den du in Modul 19 fertiggestellt hast. Wenn du das nicht hast, kopiere den Stand des Vormoduls aus [`../portfolio/modul-19/`](../portfolio/modul-19/) in einen neuen Ordner. Die Werkzeuge stehen in [`../werkzeuge-einrichten.md`](../werkzeuge-einrichten.md).

## Schritte

### Schritt 1: Abhängigkeiten

Führe `npm ci` aus.

### Schritt 2: Validieren

Führe `npm run validate:html` und `npm run validate:w3c` aus. `validate:w3c` schickt Seiten an einen externen Dienst.

### Schritt 3: Namen und Doku

Führe `npm run namen` und `npm run doku` aus.

### Schritt 4: Browser-Tests

Lege die Baseline einmal an (`npm run e2e:baseline`) und führe danach `npm run e2e` aus. Dafür muss Playwright seine Browser installiert haben; das ist hier nicht ausgeführt worden.

### Schritt 5: Vorlagen anpassen

Passe die Review-Checkliste, die Pull-Request-Vorlage und `CONTRIBUTING.md` auf dein Projekt an.

### Schritt 6: Dokumentation

Schreibe mindestens einen ADR und fülle das Betriebshandbuch aus, ohne Geheimnisse.

### Schritt 7: Testplan

Nenne im Testplan ehrlich, was nicht getestet wurde: Firefox, Safari, reale Geräte, Bildschirmleser.

## Kontrolle

Das Modul ist fertig, wenn Folgendes zutrifft (gleiche Liste wie in der README):

- [ ] `npm run validate:html` und `npm run validate:w3c` laufen ohne Fehler und Warnungen
- [ ] `npm run namen` und `npm run doku` laufen ohne Verstöße
- [ ] `npm run e2e` besteht, nachdem du die Baseline auf deinem Rechner angelegt hast
- [ ] `npm run lint`, `npm run format:pruefen` und `npm test` laufen ohne Befund
- [ ] Die Review-Checkliste, die Pull-Request-Vorlage und `CONTRIBUTING.md` sind auf dein Projekt angepasst
- [ ] Mindestens ein ADR und das Betriebshandbuch sind ausgefüllt (ohne Geheimnisse)
- [ ] Der Testplan nennt ehrlich, was nicht getestet wurde (Firefox, Safari, reale Geräte, Bildschirmleser)

## Kennzeichnung

Die Schritte wurden aus dem Portfolio-Stand des Moduls und den Übungen abgeleitet. Ausgeführt wurden nur die in den Schritten ausdrücklich genannten npm-Skripte, am 18.12.2026 im Cloud-Container (Linux). Alles andere, vor allem Browser-Schritte, Prüfungen im Validator, Lighthouse und der Test mit Hilfstechnik, ist **nicht ausgeführt**.
