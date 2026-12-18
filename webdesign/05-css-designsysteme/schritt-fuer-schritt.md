# Modul 05: CSS Grundlagen, Layout und Designsysteme: Schritt für Schritt

*Erstellt am 18.12.2026.* Diese Anleitung führt durch die Etappe des Moduls im Portfolio. Die Übungen mit ihren Aufgaben und Musterlösungen stehen in den Dateien `05.1-…` und folgenden; der fertige Stand liegt in [`../portfolio/modul-05/`](../portfolio/modul-05/).

## Hintergrund

Ab hier arbeitest du mit einem System statt mit Einzelwerten. Tokens in zwei Ebenen trennen Rohwerte (primitiv) von ihrer Bedeutung (semantisch). So lassen sich Dark Mode und Komponenten ohne Suchen und Ersetzen umbauen.

Etappe im Portfolio: Gestaltung als System: Typografie, Farben, Tokens, Dark Mode, Button-Komponente und eine Styleguide-Seite.

## Vorbereitung

Arbeite in deinem Ordner `mein-portfolio` weiter, den du in Modul 04 fertiggestellt hast. Wenn du das nicht hast, kopiere den Stand des Vormoduls aus [`../portfolio/modul-04/`](../portfolio/modul-04/) in einen neuen Ordner. Die Werkzeuge stehen in [`../werkzeuge-einrichten.md`](../werkzeuge-einrichten.md).

## Schritte

### Schritt 1: Tokens anlegen

Lege im CSS primitive Tokens (Farbwerte, Abstandsstufen) und darauf aufbauend semantische Tokens (zum Beispiel Textfarbe, Hintergrund) an. Alle Regeln nutzen nur die semantischen.

### Schritt 2: Typografie

Stelle Überschriften fluide mit `clamp()` ein, mit einem `rem`-Anteil, damit sie mit der Schriftgröße des Nutzers skalieren.

### Schritt 3: Dark Mode

Lege die Farbwerte für `prefers-color-scheme: dark` und für `data-theme` an. Prüfe beide Wege.

### Schritt 4: Kontraste prüfen

Prüfe jede Text- und Bedienelement-Kombination mit einem Kontrastprüfer gegen WCAG AA und trage die Werte in `docs/farbkonzept.md` ein.

### Schritt 5: Button-Komponente

Baue den Button mit Varianten und den Zuständen Hover, Fokus, Aktiv und Deaktiviert. Zeige sie auf der Seite `styleguide/index.html`.

## Kontrolle

Das Modul ist fertig, wenn Folgendes zutrifft (gleiche Liste wie in der README):

- [ ] Alle Farben, Abstände und Schriften laufen über Tokens (zwei Ebenen: primitiv, semantisch)
- [ ] Heller und dunkler Modus funktionieren (Systemeinstellung und `data-theme`)
- [ ] Alle Text- und Bedienelementkombinationen erfüllen WCAG AA (Tabelle in `docs/farbkonzept.md`)
- [ ] Überschriften sind fluide (`clamp()` mit `rem`-Anteil)
- [ ] Button-Komponente mit Varianten und Zuständen, Styleguide-Seite vorhanden

## Kennzeichnung

Die Schritte wurden aus dem Portfolio-Stand des Moduls und den Übungen abgeleitet. Ausgeführt wurden nur die in den Schritten ausdrücklich genannten npm-Skripte, am 18.12.2026 im Cloud-Container (Linux). Alles andere, vor allem Browser-Schritte, Prüfungen im Validator, Lighthouse und der Test mit Hilfstechnik, ist **nicht ausgeführt**.
