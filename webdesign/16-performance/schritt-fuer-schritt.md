# Modul 16: Performance, Core Web Vitals und Medienoptimierung: Schritt für Schritt

*Erstellt am 18.12.2026.* Diese Anleitung führt durch die Etappe des Moduls im Portfolio. Die Übungen mit ihren Aufgaben und Musterlösungen stehen in den Dateien `16.1-…` und folgenden; der fertige Stand liegt in [`../portfolio/modul-16/`](../portfolio/modul-16/).

## Hintergrund

Performance wird gemessen, nicht geschätzt. Ein Budget legt vorher fest, was zu groß ist; das Skript prüft es.

Etappe im Portfolio: Core Web Vitals, Budget, Lighthouse, Bilder, Schriften, Ladepriorität und Auslieferung; das Portfolio wird gemessen und verbessert.

## Vorbereitung

Arbeite in deinem Ordner `mein-portfolio` weiter, den du in Modul 15 fertiggestellt hast. Wenn du das nicht hast, kopiere den Stand des Vormoduls aus [`../portfolio/modul-15/`](../portfolio/modul-15/) in einen neuen Ordner. Die Werkzeuge stehen in [`../werkzeuge-einrichten.md`](../werkzeuge-einrichten.md).

## Schritte

### Schritt 1: Budget festlegen

Lege in `docs/performance-budget.md` Ziele für LCP, CLS und Größe fest. Die Größengrenzen stehen in `tools/budget-check.js`.

### Schritt 2: Budget prüfen

Führe `npm run budget` aus. Im Container ausgeführt: es meldet 3 Dateien über Budget (`avatar.png`, `projekt-a-1600.png`, `projekt-b-1600.png`, je rund 24 KB statt 20 KB; Rückgabewert 1). Ursache laut `CHANGELOG.md` (0.21.1): ein eingebetteter Herkunftsnachweis in den Bildern dieses Repositorys. Das ist kein Fehler deiner Arbeit.

### Schritt 3: LCP-Bild

Das LCP-Bild jeder Seite ist nicht `lazy` und hat `fetchpriority="high"`.

### Schritt 4: Bilder und Schriften

Nutze moderne Formate mit Fallback (`avatar.avif`, `avatar.webp`, PNG) und reserviere Platz mit `width` und `height`.

### Schritt 5: Lighthouse

Miss mit Lighthouse und trage die Werte in `docs/lighthouse-bericht.md` ein.

### Schritt 6: Experimente

Vergleiche die Paare `cls-ohne.html`/`cls-mit.html`, `fonts-ohne.html`/`fonts-mit.html`, `preload-ohne.html`/`preload-mit.html` im Network-Tab der DevTools.

## Kontrolle

Das Modul ist fertig, wenn Folgendes zutrifft (gleiche Liste wie in der README):

- [ ] Das Budget steht in `docs/performance-budget.md` und wird mit `npm run budget` geprüft
- [ ] Das LCP-Bild jeder Seite ist nicht `lazy` und hat `fetchpriority="high"`
- [ ] Bilder haben `width`/`height` und moderne Formate mit Fallback
- [ ] Per JavaScript eingefügte Elemente haben reservierten Platz (kein Layoutsprung)
- [ ] Der Lighthouse-Bericht ist mit Werten ausgefüllt
- [ ] Die Cache-Strategie für gehashte Dateien und HTML ist begründet

## Kennzeichnung

Die Schritte wurden aus dem Portfolio-Stand des Moduls und den Übungen abgeleitet. Ausgeführt wurden nur die in den Schritten ausdrücklich genannten npm-Skripte, am 18.12.2026 im Cloud-Container (Linux). Alles andere, vor allem Browser-Schritte, Prüfungen im Validator, Lighthouse und der Test mit Hilfstechnik, ist **nicht ausgeführt**.
