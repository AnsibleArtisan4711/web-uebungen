# Modul 01: Webdesign Grundlagen und Web-Standards: Schritt für Schritt

*Erstellt am 18.12.2026.* Diese Anleitung führt durch die Etappe des Moduls im Portfolio. Die Übungen mit ihren Aufgaben und Musterlösungen stehen in den Dateien `01.1-…` und folgenden; der fertige Stand liegt in [`../portfolio/modul-01/`](../portfolio/modul-01/).

## Hintergrund

Das Portfolio beginnt mit Planung, bevor die erste Zeile Code entsteht. Briefing, Personas und Qualitätskriterien legen fest, woran du die fertige Seite später misst. Die erste Seite ist bewusst klein: eine HTML-Datei, ein externes Stylesheet, ein Bild.

Etappe im Portfolio: Projektordner, Dokumentation (Briefing, Personas, Plan) und die erste lauffähige Seite mit HTML, CSS und Avatar.

## Vorbereitung

Du brauchst einen Texteditor (zum Beispiel Visual Studio Code) und einen aktuellen Browser. Richte beides nach [`../werkzeuge-einrichten.md`](../werkzeuge-einrichten.md) ein.

## Schritte

### Schritt 1: Arbeitsordner anlegen

Lege einen Ordner `mein-portfolio` an, mit den Unterordnern `css`, `img`, `docs` und `experimente`. Die Struktur entspricht [`../portfolio/modul-01/`](../portfolio/modul-01/).

### Schritt 2: Dokumentation schreiben

Lege in `docs/` fünf Markdown-Dateien an: `rollen.md`, `projektplan.md`, `personas.md`, `briefing.md`, `qualitaetskriterien.md`. Trage nur erfundene Daten ein, keine echten persönlichen Angaben.

### Schritt 3: Startseite schreiben

Erstelle `index.html` mit `<!DOCTYPE html>`, `lang`, Zeichensatz, Viewport, `title`, einem `h1`, einem Absatz und dem Avatar-Bild mit `alt`, `width` und `height`. Binde `css/main.css` mit `<link rel="stylesheet">` ein.

### Schritt 4: Stylesheet schreiben

Setze in `css/main.css` Schrift, Farben, Zeilenlänge und Abstände. Alle Werte stehen in dieser einen Datei, nicht im HTML.

### Schritt 5: Im Browser öffnen und prüfen

Öffne `index.html` per Doppelklick im Browser. Öffne mit F12 die DevTools und gib in der Konsole `document.compatMode` ein. Erwartet: `"CSS1Compat"`. Verkleinere das Fenster auf 360 px Breite und prüfe, dass nichts seitlich herausragt.

### Schritt 6: Validieren und Ausgangswerte notieren

Lade `index.html` beim W3C Markup Validator über „Check by File Upload“ hoch. Führe in den DevTools unter Lighthouse einen Lauf aus und notiere die Werte in `docs/qualitaetskriterien.md`.

### Schritt 7: Experimente nachbauen

Öffne die drei Experimente `einbindung.html`, `kaputt.html` und `quirks.html` aus dem Portfolio-Stand. Sage jeweils vorher voraus, was passiert, und prüfe es dann.

## Kontrolle

Das Modul ist fertig, wenn Folgendes zutrifft (gleiche Liste wie in der README):

- [ ] `index.html` ist valide (W3C Validator ohne Fehler)
- [ ] `document.compatMode` ergibt `"CSS1Compat"`
- [ ] Das Stylesheet ist extern eingebunden, das Bild hat `alt`, `width` und `height`
- [ ] Die Seite ist bei 360 px Breite ohne waagerechtes Scrollen lesbar
- [ ] `docs/` enthält Rollen, Projektplan, Personas, Briefing und Qualitätskriterien
- [ ] Lighthouse-Ausgangswerte sind notiert
- [ ] Keine echten persönlichen Daten im Ordner

## Kennzeichnung

Die Schritte wurden aus dem Portfolio-Stand des Moduls und den Übungen abgeleitet. Ausgeführt wurden nur die in den Schritten ausdrücklich genannten npm-Skripte, am 18.12.2026 im Cloud-Container (Linux). Alles andere, vor allem Browser-Schritte, Prüfungen im Validator, Lighthouse und der Test mit Hilfstechnik, ist **nicht ausgeführt**.
