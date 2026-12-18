# Modul 09: Tabellen, strukturierte Inhalte und Datenpräsentation: Schritt für Schritt

*Erstellt am 18.12.2026.* Diese Anleitung führt durch die Etappe des Moduls im Portfolio. Die Übungen mit ihren Aufgaben und Musterlösungen stehen in den Dateien `09.1-…` und folgenden; der fertige Stand liegt in [`../portfolio/modul-09/`](../portfolio/modul-09/).

## Hintergrund

Tabellen sind für Daten da, nicht fürs Layout. Wer sie korrekt auszeichnet, macht sie für Hilfstechnik lesbar und auf dem Handy bedienbar.

Etappe im Portfolio: Lebenslauf mit zwei echten Datentabellen (Stationen, Kenntnisse), responsiv im Scroll-Wrapper, mit Tabellen-Review.

## Vorbereitung

Arbeite in deinem Ordner `mein-portfolio` weiter, den du in Modul 08 fertiggestellt hast. Wenn du das nicht hast, kopiere den Stand des Vormoduls aus [`../portfolio/modul-08/`](../portfolio/modul-08/) in einen neuen Ordner. Die Werkzeuge stehen in [`../werkzeuge-einrichten.md`](../werkzeuge-einrichten.md).

## Schritte

### Schritt 1: Daten auswählen

Wähle im Lebenslauf die Stationen und die Kenntnisse als echte Datentabellen.

### Schritt 2: Struktur

Gib jeder Tabelle `caption`, `thead`, `tbody` und `scope` an den Kopfzellen.

### Schritt 3: Responsiv

Setze die Tabelle in einen Scroll-Wrapper. Er braucht `tabindex="0"`, einen Namen (`aria-labelledby` auf die Überschrift) und `overflow-x: auto`.

### Schritt 4: Zahlen

Richte Zahlen rechtsbündig aus und nutze `font-variant-numeric: tabular-nums`.

### Schritt 5: Review

Fülle `docs/tabellen-review.md` aus. Prüfe bei 320 px, dass die Seite selbst nicht horizontal scrollt.

## Kontrolle

Das Modul ist fertig, wenn Folgendes zutrifft (gleiche Liste wie in der README):

- [ ] Stationen und Kenntnisse sind echte Tabellen mit `caption`, `thead`, `tbody` und `scope`
- [ ] Der Scroll-Wrapper ist per Tastatur erreichbar und hat einen Namen
- [ ] Bei 320 px gibt es kein horizontales Scrollen der Seite
- [ ] Zahlen sind rechtsbündig mit `tabular-nums`
- [ ] `docs/tabellen-review.md` ist ausgefüllt, offene Punkte sind benannt
- [ ] Keine Layout-Tabellen im Portfolio

## Kennzeichnung

Die Schritte wurden aus dem Portfolio-Stand des Moduls und den Übungen abgeleitet. Ausgeführt wurden nur die in den Schritten ausdrücklich genannten npm-Skripte, am 18.12.2026 im Cloud-Container (Linux). Alles andere, vor allem Browser-Schritte, Prüfungen im Validator, Lighthouse und der Test mit Hilfstechnik, ist **nicht ausgeführt**.
