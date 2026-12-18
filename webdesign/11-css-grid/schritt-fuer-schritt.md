# Modul 11: CSS Grid und zweidimensionale Layouts: Schritt für Schritt

*Erstellt am 18.12.2026.* Diese Anleitung führt durch die Etappe des Moduls im Portfolio. Die Übungen mit ihren Aufgaben und Musterlösungen stehen in den Dateien `11.1-…` und folgenden; der fertige Stand liegt in [`../portfolio/modul-11/`](../portfolio/modul-11/).

## Hintergrund

Grid ordnet in zwei Richtungen. Benannte Bereiche (`grid-template-areas`) machen das Seitenlayout im CSS lesbar.

Etappe im Portfolio: Blog-Layout mit Seitenleiste, zweispaltiger Lebenslauf und Layout-Review mit benannten Grid-Bereichen.

## Vorbereitung

Arbeite in deinem Ordner `mein-portfolio` weiter, den du in Modul 10 fertiggestellt hast. Wenn du das nicht hast, kopiere den Stand des Vormoduls aus [`../portfolio/modul-10/`](../portfolio/modul-10/) in einen neuen Ordner. Die Werkzeuge stehen in [`../werkzeuge-einrichten.md`](../werkzeuge-einrichten.md).

## Schritte

### Schritt 1: Blog-Layout

Gib dem Blog ein Grid mit `grid-template-areas` für Inhalt und Seitenleiste. Setze Spalten mit `minmax(0, 1fr)`.

### Schritt 2: Lebenslauf

Gib dem Lebenslauf zwei Spalten per Grid.

### Schritt 3: Reihenfolge

Prüfe, dass die Reihenfolge im Quelltext der sichtbaren Reihenfolge entspricht.

### Schritt 4: Fußzeile unten

Halte die Fußzeile bei kurzem Inhalt unten (Grid mit `min-block-size: 100dvh` und flexibler mittlerer Zeile).

### Schritt 5: Experimente

Öffne `tracks.html`, `lines.html`, `auto-fit-fill.html`, `seitenlayout-areas.html`, `auto-placement.html`, `sticky-im-grid.html` und `subgrid.html`.

### Schritt 6: Review

Fülle `docs/grid-review.md` aus und begründe, wo du Grid und wo Flexbox gewählt hast.

## Kontrolle

Das Modul ist fertig, wenn Folgendes zutrifft (gleiche Liste wie in der README):

- [ ] Blog und Lebenslauf nutzen `grid-template-areas` mit `minmax(0, 1fr)`
- [ ] Die Quelltextreihenfolge entspricht der sichtbaren Reihenfolge
- [ ] Kein horizontales Scrollen auf allen Seiten bei 320 bis 1280 px
- [ ] Die Fußzeile bleibt auch bei kurzem Inhalt unten
- [ ] `docs/grid-review.md` ist ausgefüllt
- [ ] Du kannst Grid und Flexbox begründet auswählen

## Kennzeichnung

Die Schritte wurden aus dem Portfolio-Stand des Moduls und den Übungen abgeleitet. Ausgeführt wurden nur die in den Schritten ausdrücklich genannten npm-Skripte, am 18.12.2026 im Cloud-Container (Linux). Alles andere, vor allem Browser-Schritte, Prüfungen im Validator, Lighthouse und der Test mit Hilfstechnik, ist **nicht ausgeführt**.
