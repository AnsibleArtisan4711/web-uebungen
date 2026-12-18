# Modul 06: Formulare, Eingaben und Validierung: Schritt für Schritt

*Erstellt am 18.12.2026.* Diese Anleitung führt durch die Etappe des Moduls im Portfolio. Die Übungen mit ihren Aufgaben und Musterlösungen stehen in den Dateien `06.1-…` und folgenden; der fertige Stand liegt in [`../portfolio/modul-06/`](../portfolio/modul-06/).

## Hintergrund

Formulare sind der Ort, an dem Seiten Daten entgegennehmen. Native HTML-Elemente liefern Tastaturbedienung, Validierung und Hilfstechnik-Unterstützung schon mit. Darauf baut die Etappe auf.

Etappe im Portfolio: Kontaktformular mit Labels, passenden Controls, Gruppen, nativer Validierung und Bestätigungsseite.

## Vorbereitung

Arbeite in deinem Ordner `mein-portfolio` weiter, den du in Modul 05 fertiggestellt hast. Wenn du das nicht hast, kopiere den Stand des Vormoduls aus [`../portfolio/modul-05/`](../portfolio/modul-05/) in einen neuen Ordner. Die Werkzeuge stehen in [`../werkzeuge-einrichten.md`](../werkzeuge-einrichten.md).

## Schritte

### Schritt 1: Formular anlegen

Lege in `kontakt/index.html` ein `form` an. Jedes Control bekommt ein `label` mit `for` und passender `id`.

### Schritt 2: Passende Typen

Nutze passende `type`-Werte und `autocomplete`. Eine Radio-Gruppe gehört in `fieldset` mit `legend`.

### Schritt 3: Native Validierung

Setze `required` und passende Grenzwerte. Zeige Fehler mit `:user-invalid`, also erst nach der Interaktion.

### Schritt 4: Fokus prüfen

Gehe mit der Tabulatortaste durch das Formular. Der haftende Seitenkopf darf das fokussierte Feld nicht verdecken (`scroll-padding-top` auf `html`).

### Schritt 5: Bestätigungsseite

Lege `kontakt/danke/index.html` an. Sie bestätigt das Absenden.

### Schritt 6: Experimente

Öffne `get-vs-post.html`, `validierung.html` und `fehlermeldung.html` und prüfe jeweils vorher deine Vorhersage.

## Kontrolle

Das Modul ist fertig, wenn Folgendes zutrifft (gleiche Liste wie in der README):

- [ ] Jedes Control hat ein Label mit `for` und `id`
- [ ] Das Kontaktformular nutzt passende Typen und `autocomplete`
- [ ] Radio-Gruppe steckt in `fieldset` mit `legend`
- [ ] Native Validierung funktioniert, `:user-invalid` zeigt Fehler erst nach Interaktion
- [ ] Der Fokus wird nicht vom haftenden Kopf verdeckt
- [ ] Die Seite `kontakt/danke/` bestätigt das Absenden

## Kennzeichnung

Die Schritte wurden aus dem Portfolio-Stand des Moduls und den Übungen abgeleitet. Ausgeführt wurden nur die in den Schritten ausdrücklich genannten npm-Skripte, am 18.12.2026 im Cloud-Container (Linux). Alles andere, vor allem Browser-Schritte, Prüfungen im Validator, Lighthouse und der Test mit Hilfstechnik, ist **nicht ausgeführt**.
