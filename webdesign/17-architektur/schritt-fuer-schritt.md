# Modul 17: Architektur, Methodik und Designsysteme: Schritt für Schritt

*Erstellt am 18.12.2026.* Diese Anleitung führt durch die Etappe des Moduls im Portfolio. Die Übungen mit ihren Aufgaben und Musterlösungen stehen in den Dateien `17.1-…` und folgenden; der fertige Stand liegt in [`../portfolio/modul-17/`](../portfolio/modul-17/).

## Hintergrund

Bei wachsendem CSS entscheidet die Ordnung über die Wartbarkeit. Du zerlegst das Stylesheet in Quelldateien und baust es wieder zusammen, ohne dass sich etwas sichtbar ändert.

Etappe im Portfolio: CSS-Architektur: BEM, ITCSS, Ebenen, Muster, Styleguide und Refactoring; das Stylesheet wird in Quelldateien zerlegt und ohne sichtbare Änderung umgebaut.

## Vorbereitung

Arbeite in deinem Ordner `mein-portfolio` weiter, den du in Modul 16 fertiggestellt hast. Wenn du das nicht hast, kopiere den Stand des Vormoduls aus [`../portfolio/modul-16/`](../portfolio/modul-16/) in einen neuen Ordner. Die Werkzeuge stehen in [`../werkzeuge-einrichten.md`](../werkzeuge-einrichten.md).

## Schritte

### Schritt 1: Audit

Fülle `docs/css-audit.md` aus und plane den Umbau in `docs/refactoring-plan.md`.

### Schritt 2: Quelldateien

Lege `css/src/` an und zerlege `main.css` nach ITCSS (Ebenen, Reset, Tokens, Basis, Objekte, Komponenten, Werkzeuge).

### Schritt 3: Bauen

Führe `npm run css` aus und danach `npm run css:pruefen`. Im Container ausgeführt: „css/main.css ist aktuell.“

### Schritt 4: Benennung

Benenne Klassen nach BEM und trage Ausnahmen in `docs/css-konventionen.md` ein.

### Schritt 5: Pixelvergleich

Prüfe den Umbau mit `tools/pixelvergleich.py` auf unveränderte Darstellung.

### Schritt 6: Tests

`npm test` läuft im Container mit 9 Tests ohne Fehler.

## Kontrolle

Das Modul ist fertig, wenn Folgendes zutrifft (gleiche Liste wie in der README):

- [ ] `css/main.css` wird aus `css/src/` gebaut (`npm run css`) und ist aktuell (`npm run css:pruefen`)
- [ ] Klassen folgen BEM, Ausnahmen stehen in `docs/css-konventionen.md`
- [ ] Es gibt keine ID-Selektoren und `!important` nur an zwei begründeten Stellen
- [ ] Der Umbau wurde mit einem Pixelvergleich geprüft
- [ ] Der Styleguide zeigt Benennung und Layout-Muster
- [ ] `docs/css-audit.md` und `docs/refactoring-plan.md` sind ausgefüllt

## Kennzeichnung

Die Schritte wurden aus dem Portfolio-Stand des Moduls und den Übungen abgeleitet. Ausgeführt wurden nur die in den Schritten ausdrücklich genannten npm-Skripte, am 18.12.2026 im Cloud-Container (Linux). Alles andere, vor allem Browser-Schritte, Prüfungen im Validator, Lighthouse und der Test mit Hilfstechnik, ist **nicht ausgeführt**.
