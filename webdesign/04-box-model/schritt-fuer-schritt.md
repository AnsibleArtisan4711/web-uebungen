# Modul 04: Box Model, Sizing und visuelles Formatting: Schritt für Schritt

*Erstellt am 18.12.2026.* Diese Anleitung führt durch die Etappe des Moduls im Portfolio. Die Übungen mit ihren Aufgaben und Musterlösungen stehen in den Dateien `04.1-…` und folgenden; der fertige Stand liegt in [`../portfolio/modul-04/`](../portfolio/modul-04/).

## Hintergrund

Das Box Model ist die Grundlage jedes Layouts. Wer Größen, Abstände und Ebenen versteht, braucht später weniger Korrekturen.

Etappe im Portfolio: Größen, Abstände, Positionierung und Ebenen: haftender Seitenkopf, Badge an Karten, lesbare Zeilenlänge, kein horizontaler Scroll.

## Vorbereitung

Arbeite in deinem Ordner `mein-portfolio` weiter, den du in Modul 03 fertiggestellt hast. Wenn du das nicht hast, kopiere den Stand des Vormoduls aus [`../portfolio/modul-03/`](../portfolio/modul-03/) in einen neuen Ordner. Die Werkzeuge stehen in [`../werkzeuge-einrichten.md`](../werkzeuge-einrichten.md).

## Schritte

### Schritt 1: Box-sizing global setzen

Setze im Layer `reset` für alle Elemente `box-sizing: border-box`.

### Schritt 2: Seitenkopf haftend machen

Gib dem Seitenkopf `position: sticky` mit `top: 0`. Prüfe beim Scrollen, dass er oben bleibt.

### Schritt 3: Badge positionieren

Setze die Karte auf `position: relative` und das Badge auf `position: absolute` in die Ecke.

### Schritt 4: Ebenen über Tokens

Lege z-Ebenen als Custom Properties an und nutze nur diese, kein `z-index: 9999`.

### Schritt 5: Überlauf prüfen

Öffne die Seite bei 360 px und bei 1280 px und prüfe, dass kein horizontaler Scrollbalken erscheint. Begrenze die Zeilenlänge des Fließtexts.

### Schritt 6: Experimente

Öffne `box-model.html`, `margin-collapsing.html` und `stacking.html`. Sage das Ergebnis voraus und miss es dann mit den DevTools (Box-Darstellung unter „Computed“).

## Kontrolle

Das Modul ist fertig, wenn Folgendes zutrifft (gleiche Liste wie in der README):

- [ ] `box-sizing: border-box` ist global gesetzt
- [ ] Die Seite hat bei 360 px und 1280 px keinen horizontalen Scrollbalken
- [ ] Seitenkopf haftet (`sticky`), Badge sitzt in der Kartenecke (`absolute`)
- [ ] Ebenen laufen über Custom Properties, kein `z-index: 9999`
- [ ] Die vier Experimente wurden vorhergesagt und anschließend gemessen

## Kennzeichnung

Die Schritte wurden aus dem Portfolio-Stand des Moduls und den Übungen abgeleitet. Ausgeführt wurden nur die in den Schritten ausdrücklich genannten npm-Skripte, am 18.12.2026 im Cloud-Container (Linux). Alles andere, vor allem Browser-Schritte, Prüfungen im Validator, Lighthouse und der Test mit Hilfstechnik, ist **nicht ausgeführt**.
