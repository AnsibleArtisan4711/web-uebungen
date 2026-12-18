# Modul 13: SEO, Content-Strategie und technische Qualität: Schritt für Schritt

*Erstellt am 18.12.2026.* Diese Anleitung führt durch die Etappe des Moduls im Portfolio. Die Übungen mit ihren Aufgaben und Musterlösungen stehen in den Dateien `13.1-…` und folgenden; der fertige Stand liegt in [`../portfolio/modul-13/`](../portfolio/modul-13/).

## Hintergrund

Suchmaschinen und soziale Netzwerke lesen Metadaten, bevor sie Inhalte lesen. Sie sind Teil der technischen Qualität.

Etappe im Portfolio: Metadaten, Canonical, Sitemap, Open Graph, Favicons, JSON-LD, Brotkrumen und ein kleines SEO-Prüfskript.

## Vorbereitung

Arbeite in deinem Ordner `mein-portfolio` weiter, den du in Modul 12 fertiggestellt hast. Wenn du das nicht hast, kopiere den Stand des Vormoduls aus [`../portfolio/modul-12/`](../portfolio/modul-12/) in einen neuen Ordner. Die Werkzeuge stehen in [`../werkzeuge-einrichten.md`](../werkzeuge-einrichten.md).

## Schritte

### Schritt 1: Metadaten

Gib jeder Seite eindeutigen `title`, `description` und `canonical`.

### Schritt 2: robots.txt und Sitemap

Lege `robots.txt` und `sitemap.xml` an. Beide müssen zueinander passen.

### Schritt 3: Social und Icons

Ergänze Open-Graph-Angaben, `favicon.ico`, `icon.svg`, `apple-touch-icon.png` und `manifest.webmanifest`.

### Schritt 4: Strukturierte Daten

Füge JSON-LD ein und prüfe, dass es gültiges JSON ist.

### Schritt 5: Prüfskript

Führe `node tools/seo-check.js` aus. Es soll keine Probleme melden.

### Schritt 6: Audit

Fülle `docs/seo-audit.md` aus. Im Container ausgeführt: `npm test` (6 Tests bestanden).

## Kontrolle

Das Modul ist fertig, wenn Folgendes zutrifft (gleiche Liste wie in der README):

- [ ] Jede Seite hat eindeutigen `title`, `description` und Canonical
- [ ] `robots.txt` und `sitemap.xml` sind vorhanden und passen zusammen
- [ ] `noindex` steht nur auf den dafür vorgesehenen Seiten
- [ ] Open Graph, Favicons und Manifest sind eingebunden
- [ ] JSON-LD ist gültiges JSON
- [ ] `node tools/seo-check.js` meldet keine Probleme
- [ ] `docs/seo-audit.md` ist ausgefüllt

## Kennzeichnung

Die Schritte wurden aus dem Portfolio-Stand des Moduls und den Übungen abgeleitet. Ausgeführt wurden nur die in den Schritten ausdrücklich genannten npm-Skripte, am 18.12.2026 im Cloud-Container (Linux). Alles andere, vor allem Browser-Schritte, Prüfungen im Validator, Lighthouse und der Test mit Hilfstechnik, ist **nicht ausgeführt**.
