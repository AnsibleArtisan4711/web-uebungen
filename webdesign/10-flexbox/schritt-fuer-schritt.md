# Modul 10: Flexbox und eindimensionale Layouts: Schritt für Schritt

*Erstellt am 18.12.2026.* Diese Anleitung führt durch die Etappe des Moduls im Portfolio. Die Übungen mit ihren Aufgaben und Musterlösungen stehen in den Dateien `10.1-…` und folgenden; der fertige Stand liegt in [`../portfolio/modul-10/`](../portfolio/modul-10/).

## Hintergrund

Flexbox ordnet Elemente in einer Richtung. Das passt zu Navigationen, Kopfzeilen und Kartenreihen.

Etappe im Portfolio: Navigation, Kopf, Fußzeile, Button-Gruppen und Projektkarten mit Flexbox.

## Vorbereitung

Arbeite in deinem Ordner `mein-portfolio` weiter, den du in Modul 09 fertiggestellt hast. Wenn du das nicht hast, kopiere den Stand des Vormoduls aus [`../portfolio/modul-09/`](../portfolio/modul-09/) in einen neuen Ordner. Die Werkzeuge stehen in [`../werkzeuge-einrichten.md`](../werkzeuge-einrichten.md).

## Schritte

### Schritt 1: Kopf und Fußzeile

Mache `header` und `footer` zu Flex-Containern mit `flex-wrap`. Das Logo steht links, die Navigation rechts (`margin-inline-end: auto` am Logo).

### Schritt 2: Abstände

Nutze `gap` statt Margins zwischen den Elementen.

### Schritt 3: Karten

Gib den Projektkarten `flex-wrap` und eine `flex-basis`. Der Button steht am unteren Rand (`margin-block-start: auto`).

### Schritt 4: Überlauf

Setze `min-inline-size: 0` und `overflow-wrap: anywhere`, damit lange Wörter nichts sprengen.

### Schritt 5: Experimente

Öffne die sieben Experimente in `experimente/` (zum Beispiel `achsen.html`, `flex-werte.html`, `karten-wrap.html`). Sage vorher voraus, miss danach.

### Schritt 6: Debugging-Liste

Ergänze `docs/flexbox-debugging.md` um deine eigenen Befunde.

## Kontrolle

Das Modul ist fertig, wenn Folgendes zutrifft (gleiche Liste wie in der README):

- [ ] Kopf und Fußzeile sind Flex-Container und brechen auf schmalen Bildschirmen um
- [ ] Das Logo steht links, die Navigation rechts (`margin-inline-end: auto`)
- [ ] Die Buttons der Projektkarten stehen unten auf einer Linie
- [ ] Kein Überlauf durch lange Wörter (`min-width: 0`, `overflow-wrap`)
- [ ] Abstände mit `gap` statt mit Margins
- [ ] `docs/flexbox-debugging.md` enthält die Checkliste und eigene Befunde

## Kennzeichnung

Die Schritte wurden aus dem Portfolio-Stand des Moduls und den Übungen abgeleitet. Ausgeführt wurden nur die in den Schritten ausdrücklich genannten npm-Skripte, am 18.12.2026 im Cloud-Container (Linux). Alles andere, vor allem Browser-Schritte, Prüfungen im Validator, Lighthouse und der Test mit Hilfstechnik, ist **nicht ausgeführt**.
