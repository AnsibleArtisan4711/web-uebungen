# Modul 07: Responsive Design und Mobile First: Schritt für Schritt

*Erstellt am 18.12.2026.* Diese Anleitung führt durch die Etappe des Moduls im Portfolio. Die Übungen mit ihren Aufgaben und Musterlösungen stehen in den Dateien `07.1-…` und folgenden; der fertige Stand liegt in [`../portfolio/modul-07/`](../portfolio/modul-07/).

## Hintergrund

Mobile First bedeutet: Du beginnst mit dem kleinsten Bildschirm und fügst Regeln für größere hinzu. Container Queries gehen weiter: Eine Komponente reagiert auf ihren Platz, nicht auf das Fenster.

Etappe im Portfolio: Portfolio auf Handy, Tablet und Desktop: Mobile First, flüssiges Raster, Container Queries, responsive Bilder, Gerätetest.

## Vorbereitung

Arbeite in deinem Ordner `mein-portfolio` weiter, den du in Modul 06 fertiggestellt hast. Wenn du das nicht hast, kopiere den Stand des Vormoduls aus [`../portfolio/modul-06/`](../portfolio/modul-06/) in einen neuen Ordner. Die Werkzeuge stehen in [`../werkzeuge-einrichten.md`](../werkzeuge-einrichten.md).

## Schritte

### Schritt 1: Viewport

Prüfe, dass jede Seite `<meta name="viewport" content="width=device-width, initial-scale=1">` hat.

### Schritt 2: Mobile First

Schreibe die Basisregeln für schmale Bildschirme und ergänze `@media (min-width: …)`-Blöcke für größere.

### Schritt 3: Navigation

Baue die Navigation so, dass sie mobil bedienbar ist (mindestens 44 px hoch). Experiment: `hamburger-menue.html`.

### Schritt 4: Container Query

Setze die Projektkarten auf `container-type: inline-size` und passe sie per `@container` an ihren Platz an.

### Schritt 5: Bilder

Bereite Bilder in mehreren Breiten vor (siehe `img/projekt-a-400.png` bis `-1600.png`) und binde sie mit `srcset`, `sizes` und `picture` ein. Alle haben `alt`, `width` und `height`.

### Schritt 6: Gerätetest

Prüfe bei 320, 360, 768 und 1280 px in den DevTools (Gerätesymbol) und trage das Ergebnis in `docs/geraetetest.md` ein. Ein echtes Gerät hast du damit nicht getestet; notiere das ehrlich.

## Kontrolle

Das Modul ist fertig, wenn Folgendes zutrifft (gleiche Liste wie in der README):

- [ ] Alle Seiten haben die Viewport-Angabe
- [ ] Kein horizontales Scrollen bei 320, 360, 768 und 1280 px
- [ ] Die Projektkarten reagieren per Container Query auf ihren Platz
- [ ] Bilder haben aussagekräftiges `alt`, `width`, `height` und `srcset`
- [ ] Tippflächen sind mindestens 24 px, Navigation 44 px hoch
- [ ] `docs/geraetetest.md` ist ausgefüllt

## Kennzeichnung

Die Schritte wurden aus dem Portfolio-Stand des Moduls und den Übungen abgeleitet. Ausgeführt wurden nur die in den Schritten ausdrücklich genannten npm-Skripte, am 18.12.2026 im Cloud-Container (Linux). Alles andere, vor allem Browser-Schritte, Prüfungen im Validator, Lighthouse und der Test mit Hilfstechnik, ist **nicht ausgeführt**.
