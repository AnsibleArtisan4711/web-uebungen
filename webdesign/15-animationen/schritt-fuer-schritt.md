# Modul 15: Animationen, Transitions und Interaktionsstates: Schritt für Schritt

*Erstellt am 18.12.2026.* Diese Anleitung führt durch die Etappe des Moduls im Portfolio. Die Übungen mit ihren Aufgaben und Musterlösungen stehen in den Dateien `15.1-…` und folgenden; der fertige Stand liegt in [`../portfolio/modul-15/`](../portfolio/modul-15/).

## Hintergrund

Bewegung soll helfen, nicht ablenken. Deshalb gehören Reduced Motion und die Performance von Animationen von Anfang an dazu.

Etappe im Portfolio: Hover- und Fokus-Übergänge, Karten-Anhebung, Einblend-Animation, Reduced Motion und Interaction-QA.

## Vorbereitung

Arbeite in deinem Ordner `mein-portfolio` weiter, den du in Modul 14 fertiggestellt hast. Wenn du das nicht hast, kopiere den Stand des Vormoduls aus [`../portfolio/modul-14/`](../portfolio/modul-14/) in einen neuen Ordner. Die Werkzeuge stehen in [`../werkzeuge-einrichten.md`](../werkzeuge-einrichten.md).

## Schritte

### Schritt 1: Übergänge

Gib Übergängen die Eigenschaften einzeln an, nie `transition: all`.

### Schritt 2: Hover und Fokus

Setze Hover-Effekte in `@media (hover: hover)` und gib dem Fokus dasselbe Feedback.

### Schritt 3: Karten und Einblendung

Animiere nur `transform` und `opacity`: Karten-Anhebung und Einblend-Animation.

### Schritt 4: Reduced Motion

Prüfe `prefers-reduced-motion: reduce` (DevTools, Befehlsmenü Strg+Umschalt+P, „Rendering“, „Emulate CSS media feature prefers-reduced-motion“).

### Schritt 5: Endlosanimation

Eine Endlosanimation braucht eine Pause-Möglichkeit.

### Schritt 6: QA

Fülle `docs/interaction-qa.md` aus. Die Experimente `timing.html`, `keyframes.html` und `performance.html` zeigen die Unterschiede.

## Kontrolle

Das Modul ist fertig, wenn Folgendes zutrifft (gleiche Liste wie in der README):

- [ ] Übergänge nennen ihre Eigenschaften (kein `transition: all`)
- [ ] Hover-Effekte stehen in `@media (hover: hover)`, Fokus bekommt dasselbe Feedback
- [ ] Es werden nur `transform` und `opacity` animiert
- [ ] `prefers-reduced-motion: reduce` wurde geprüft
- [ ] Endlosanimationen sind pausierbar
- [ ] `docs/interaction-qa.md` ist ausgefüllt

## Kennzeichnung

Die Schritte wurden aus dem Portfolio-Stand des Moduls und den Übungen abgeleitet. Ausgeführt wurden nur die in den Schritten ausdrücklich genannten npm-Skripte, am 18.12.2026 im Cloud-Container (Linux). Alles andere, vor allem Browser-Schritte, Prüfungen im Validator, Lighthouse und der Test mit Hilfstechnik, ist **nicht ausgeführt**.
