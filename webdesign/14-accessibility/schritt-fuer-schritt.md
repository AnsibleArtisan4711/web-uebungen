# Modul 14: Accessibility und inklusives Design: Schritt für Schritt

*Erstellt am 18.12.2026.* Diese Anleitung führt durch die Etappe des Moduls im Portfolio. Die Übungen mit ihren Aufgaben und Musterlösungen stehen in den Dateien `14.1-…` und folgenden; der fertige Stand liegt in [`../portfolio/modul-14/`](../portfolio/modul-14/).

## Hintergrund

Barrierefreiheit entscheidet, wer die Seite überhaupt nutzen kann. Ein Werkzeug findet nur einen Teil der Probleme, deshalb gehört der manuelle Test dazu.

Etappe im Portfolio: Tastatur, Fokus, Skip Link, Kontrast, Zielgrößen, Kontrastmodus und Prüfprotokolle.

## Vorbereitung

Arbeite in deinem Ordner `mein-portfolio` weiter, den du in Modul 13 fertiggestellt hast. Wenn du das nicht hast, kopiere den Stand des Vormoduls aus [`../portfolio/modul-13/`](../portfolio/modul-13/) in einen neuen Ordner. Die Werkzeuge stehen in [`../werkzeuge-einrichten.md`](../werkzeuge-einrichten.md).

## Schritte

### Schritt 1: Tastaturtest

Gehe jede Seite mit Tab, Umschalt+Tab, Enter und Leertaste durch, bei 1024 px und bei 360 px. Notiere Befunde in `docs/tastaturtest.md`.

### Schritt 2: Skip-Link und Fokus

Der Skip-Link wird bei Fokus sichtbar und führt in den Inhalt. Fokusrahmen sind klar sichtbar.

### Schritt 3: Zielgrößen

Klickziele sind mindestens 24 px groß.

### Schritt 4: Kontrast und Zustände

Zustände sind nicht nur über Farbe erkennbar. Prüfe auch den erzwungenen Kontrastmodus.

### Schritt 5: Automatische Prüfung

Führe axe und Lighthouse aus und behebe die Verstöße. Beides findet nicht alles.

### Schritt 6: Bildschirmleser

Führe einen Kurztest mit einem Bildschirmleser durch und trage das Ergebnis in `docs/screenreader-test.md` ein. Notiere, welchen du genutzt hast.

## Kontrolle

Das Modul ist fertig, wenn Folgendes zutrifft (gleiche Liste wie in der README):

- [ ] Der Tastaturtest ist für alle Seiten bei 1024 und 360 px durchgeführt
- [ ] Skip Link ist sichtbar und führt in den Inhalt
- [ ] Klickziele sind mindestens 24 px groß
- [ ] Kein horizontales Scrollen bei 320 px, Textabstände überschreibbar
- [ ] Zustände sind nicht nur über Farbe erkennbar (auch im Kontrastmodus)
- [ ] axe/Lighthouse ohne Verstöße
- [ ] Screenreader-Kurztest durchgeführt und `docs/` ausgefüllt

## Kennzeichnung

Die Schritte wurden aus dem Portfolio-Stand des Moduls und den Übungen abgeleitet. Ausgeführt wurden nur die in den Schritten ausdrücklich genannten npm-Skripte, am 18.12.2026 im Cloud-Container (Linux). Alles andere, vor allem Browser-Schritte, Prüfungen im Validator, Lighthouse und der Test mit Hilfstechnik, ist **nicht ausgeführt**.
