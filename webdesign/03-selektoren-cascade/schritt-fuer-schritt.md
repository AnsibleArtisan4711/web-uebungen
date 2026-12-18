# Modul 03: Selektoren, Cascade und Specificity: Schritt für Schritt

*Erstellt am 18.12.2026.* Diese Anleitung führt durch die Etappe des Moduls im Portfolio. Die Übungen mit ihren Aufgaben und Musterlösungen stehen in den Dateien `03.1-…` und folgenden; der fertige Stand liegt in [`../portfolio/modul-03/`](../portfolio/modul-03/).

## Hintergrund

Jetzt bekommt die Seite ihr erstes Erscheinungsbild. Die Selektorstrategie ist dabei wichtiger als jede einzelne Regel: Vier Layer ordnen die Cascade, damit du Konflikte nicht mit IDs oder `!important` löst.

Etappe im Portfolio: Gestaltung per CSS: Selektorstrategie, Layer-Struktur, Fokus- und Hover-Zustände; die Seiten bekommen ihr erstes Erscheinungsbild.

## Vorbereitung

Arbeite in deinem Ordner `mein-portfolio` weiter, den du in Modul 02 fertiggestellt hast. Wenn du das nicht hast, kopiere den Stand des Vormoduls aus [`../portfolio/modul-02/`](../portfolio/modul-02/) in einen neuen Ordner. Die Werkzeuge stehen in [`../werkzeuge-einrichten.md`](../werkzeuge-einrichten.md).

## Schritte

### Schritt 1: Layer festlegen

Beginne `css/main.css` mit `@layer reset, base, components, utilities;` und ordne jede Regel einem der vier Layer zu.

### Schritt 2: Selektoren schreiben

Nutze Klassen und Element-Selektoren. IDs und `!important` kommen nicht vor. Dokumentiere deine Regeln in `docs/css-konventionen.md`.

### Schritt 3: Zustände ergänzen

Gib Links `:hover` und ein sichtbares `:focus-visible`. Externe Links bekommen per `::after` einen Pfeil.

### Schritt 4: Specificity-Experimente

Öffne `experimente/spezifitaet.html` und `selektoren-uebung.html`. Schreibe deine Vorhersage auf, bevor du die Seite im Browser öffnest, und vergleiche dann.

### Schritt 5: In den DevTools prüfen

Wähle mit F12 ein Element, wirf einen Blick auf die Styles-Spalte: durchgestrichene Regeln wurden überschrieben. Prüfe so, welche Regel gewinnt.

## Kontrolle

Das Modul ist fertig, wenn Folgendes zutrifft (gleiche Liste wie in der README):

- [ ] Alle Regeln liegen in einem der vier Layer `reset`, `base`, `components`, `utilities`
- [ ] Keine IDs im CSS und kein `!important`
- [ ] Links haben Hover und sichtbaren `:focus-visible`
- [ ] Externe Links erhalten per `::after` einen Pfeil
- [ ] Die Specificity-Experimente sind bewusst vorhergesagt und anschließend geprüft

## Kennzeichnung

Die Schritte wurden aus dem Portfolio-Stand des Moduls und den Übungen abgeleitet. Ausgeführt wurden nur die in den Schritten ausdrücklich genannten npm-Skripte, am 18.12.2026 im Cloud-Container (Linux). Alles andere, vor allem Browser-Schritte, Prüfungen im Validator, Lighthouse und der Test mit Hilfstechnik, ist **nicht ausgeführt**.
