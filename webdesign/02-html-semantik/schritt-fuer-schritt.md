# Modul 02: HTML, Semantik und Informationsarchitektur: Schritt für Schritt

*Erstellt am 18.12.2026.* Diese Anleitung führt durch die Etappe des Moduls im Portfolio. Die Übungen mit ihren Aufgaben und Musterlösungen stehen in den Dateien `02.1-…` und folgenden; der fertige Stand liegt in [`../portfolio/modul-02/`](../portfolio/modul-02/).

## Hintergrund

Aus der einen Seite werden sechs. Wichtiger als das Aussehen ist jetzt die Struktur: Landmarken, Überschriften und Navigation machen die Seite auch ohne CSS lesbar und für Hilfstechnik bedienbar.

Etappe im Portfolio: Semantische Seitenstruktur, Navigation, Informationsarchitektur und Metadaten; das Portfolio wächst von einer Seite auf sechs.

## Vorbereitung

Arbeite in deinem Ordner `mein-portfolio` weiter, den du in Modul 01 fertiggestellt hast. Wenn du das nicht hast, kopiere den Stand des Vormoduls aus [`../portfolio/modul-01/`](../portfolio/modul-01/) in einen neuen Ordner. Die Werkzeuge stehen in [`../werkzeuge-einrichten.md`](../werkzeuge-einrichten.md).

## Schritte

### Schritt 1: Stand von Modul 01 kopieren

Arbeite in deinem Ordner `mein-portfolio` weiter. Lege die Ordner `lebenslauf`, `projekte`, `kontakt` und `blog` an, jeweils mit einer `index.html`.

### Schritt 2: Seitengerüst festlegen

Gib jeder Seite `header`, `nav`, `main` (genau einmal) und `footer`. Jede Seite hat genau ein `h1`; Unterüberschriften folgen lückenlos (`h2`, dann `h3`).

### Schritt 3: Navigation bauen

Setze die Hauptnavigation als `nav` mit Liste. Die aktuelle Seite bekommt `aria-current="page"`. Füge als erstes Element der Seite einen Skip-Link zum `main` ein.

### Schritt 4: Metadaten je Seite

Gib jeder Seite einen eigenen `title` und eine eigene `description`.

### Schritt 5: Dokumente anlegen

Lege `docs/sitemap.md`, `docs/content-inventar.md` und `docs/strukturreview.md` an (Vorlage: [`../portfolio/modul-02/docs/`](../portfolio/modul-02/docs/)).

### Schritt 6: Prüfen

Validiere jede Seite beim W3C Validator. Deaktiviere zusätzlich das CSS (DevTools, Elements, Stylesheet entfernen) und prüfe, dass die Seite lesbar bleibt.

## Kontrolle

Das Modul ist fertig, wenn Folgendes zutrifft (gleiche Liste wie in der README):

- [ ] Alle Seiten haben genau einen `main`, eine `h1` und lückenlose Überschriften
- [ ] Landmarken und Navigation mit `aria-current` sind umgesetzt, der Skip-Link funktioniert
- [ ] Sitemap und Content-Inventar liegen in `docs/`
- [ ] Jede Seite hat eigenen `title` und eigene `description`
- [ ] Validator ohne Fehler, Seite auch ohne CSS lesbar

## Kennzeichnung

Die Schritte wurden aus dem Portfolio-Stand des Moduls und den Übungen abgeleitet. Ausgeführt wurden nur die in den Schritten ausdrücklich genannten npm-Skripte, am 18.12.2026 im Cloud-Container (Linux). Alles andere, vor allem Browser-Schritte, Prüfungen im Validator, Lighthouse und der Test mit Hilfstechnik, ist **nicht ausgeführt**.
