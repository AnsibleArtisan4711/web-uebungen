# Modul 19: Tooling, Deployment und Wartung: Schritt für Schritt

*Erstellt am 18.12.2026.* Diese Anleitung führt durch die Etappe des Moduls im Portfolio. Die Übungen mit ihren Aufgaben und Musterlösungen stehen in den Dateien `19.1-…` und folgenden; der fertige Stand liegt in [`../portfolio/modul-19/`](../portfolio/modul-19/).

## Hintergrund

Von hier an ist das Portfolio ein Projekt mit Build, Prüfkette und Release. Der Build erzeugt `dist/` mit Hash-Dateinamen; die Prüfkette sichert, dass nichts Kaputtes veröffentlicht wird.

Etappe im Portfolio: Tooling und Deployment: Build nach `dist/` mit PostCSS, Autoprefixer, cssnano und esbuild, Hash-Dateinamen, CI-Workflow, Git-Hook, Lint-Kette, Werkzeuge für Linkcheck und Gesundheitscheck, Wartungs- und Release-Vorlagen.

## Vorbereitung

Arbeite in deinem Ordner `mein-portfolio` weiter, den du in Modul 18 fertiggestellt hast. Wenn du das nicht hast, kopiere den Stand des Vormoduls aus [`../portfolio/modul-18/`](../portfolio/modul-18/) in einen neuen Ordner. Die Werkzeuge stehen in [`../werkzeuge-einrichten.md`](../werkzeuge-einrichten.md).

## Schritte

### Schritt 1: Abhängigkeiten

Installiere im Portfolio-Ordner einmalig mit `npm ci`.

### Schritt 2: Bauen

Führe `npm run build` aus. `dist/` enthält danach nur die Seite, mit Hash-Dateinamen.

### Schritt 3: Prüfkette

Führe `npm run lint`, `npm run format:pruefen`, `npm test` und `npm run security` aus. Alle laufen ohne Befund.

### Schritt 4: Repository-Dateien

Lege `.gitignore`, `.gitattributes`, `.editorconfig`, `.githooks/pre-commit` und `.github/workflows/ci.yml` im Hauptordner an.

### Schritt 5: Vorlagen ausfüllen

Fülle `docs/git-workflow.md`, `hosting-entscheidung.md`, `release-checkliste.md` und `wartungsplan.md` aus.

### Schritt 6: CI einmal ausführen

Lade das Projekt auf GitHub hoch und lasse den Workflow einmal laufen. Das ist in diesem Skript nicht geprüft worden.

## Kontrolle

Das Modul ist fertig, wenn Folgendes zutrifft (gleiche Liste wie in der README):

- [ ] `npm ci` und `npm run build` laufen sauber durch; `dist/` enthält nur die Seite, mit Hash-Dateinamen
- [ ] `npm run lint`, `npm run format:pruefen`, `npm test` und `npm run security` laufen ohne Befund
- [ ] Das gebaute Ergebnis wurde mit dem Quellstand verglichen (Pixelvergleich, axe, CSP-Probe)
- [ ] Die Repository-Dateien `.gitignore`, `.gitattributes`, `.editorconfig`, `.githooks/pre-commit` und `.github/workflows/ci.yml` liegen im Hauptordner
- [ ] Die Vorlagen `docs/git-workflow.md`, `hosting-entscheidung.md`, `release-checkliste.md` und `wartungsplan.md` sind ausgefüllt, offene Punkte stehen als offen da
- [ ] Der CI-Workflow wurde auf GitHub einmal wirklich ausgeführt (das konnte ich nicht prüfen)

## Kennzeichnung

Die Schritte wurden aus dem Portfolio-Stand des Moduls und den Übungen abgeleitet. Ausgeführt wurden nur die in den Schritten ausdrücklich genannten npm-Skripte, am 18.12.2026 im Cloud-Container (Linux). Alles andere, vor allem Browser-Schritte, Prüfungen im Validator, Lighthouse und der Test mit Hilfstechnik, ist **nicht ausgeführt**.
