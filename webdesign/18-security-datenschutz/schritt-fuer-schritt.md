# Modul 18: Security, Datenschutz und Compliance im Webdesign: Schritt für Schritt

*Erstellt am 18.12.2026.* Diese Anleitung führt durch die Etappe des Moduls im Portfolio. Die Übungen mit ihren Aufgaben und Musterlösungen stehen in den Dateien `18.1-…` und folgenden; der fertige Stand liegt in [`../portfolio/modul-18/`](../portfolio/modul-18/).

## Hintergrund

Sicherheit und Datenschutz entstehen durch viele kleine Voreinstellungen. Eine Content Security Policy begrenzt den Schaden, falls doch ein Skript eingeschleust wird.

Etappe im Portfolio: Security und Datenschutz: sichere Header, XSS-Schutz, CSP, gehärtetes Formular, Impressum und Datenschutz als Vorlage, Security-Review.

## Vorbereitung

Arbeite in deinem Ordner `mein-portfolio` weiter, den du in Modul 17 fertiggestellt hast. Wenn du das nicht hast, kopiere den Stand des Vormoduls aus [`../portfolio/modul-17/`](../portfolio/modul-17/) in einen neuen Ordner. Die Werkzeuge stehen in [`../werkzeuge-einrichten.md`](../werkzeuge-einrichten.md).

## Schritte

### Schritt 1: CSP und Referrer

Setze auf jeder Seite eine CSP per `<meta>` und ein Referrer-Policy-Meta.

### Schritt 2: Testserver

Starte den Testserver mit `npm run serve` und öffne `http://localhost:8080`. Er sendet Sicherheits-Header und prüft das Formular serverseitig.

### Schritt 3: Impressum und Datenschutz

Lege `impressum/` und `datenschutz/` als Vorlage an, ausdrücklich als Vorlage gekennzeichnet. Eine rechtliche Prüfung ersetzt das nicht.

### Schritt 4: Experimente

Spiele XSS, CSP, iframe-Sandbox, Referrer, Permissions, Einwilligung und SRI in `experimente/` durch.

### Schritt 5: Prüfskript

Führe `npm run security` aus. Im Container ausgeführt: „Keine Probleme gefunden.“

### Schritt 6: Review

Fülle `docs/security-review.md` und `docs/datenschutz-checkliste.md` aus. Offene Punkte stehen als offen da.

## Kontrolle

Das Modul ist fertig, wenn Folgendes zutrifft (gleiche Liste wie in der README):

- [ ] Alle Seiten enthalten eine CSP per `<meta>` und ein Referrer-Policy-Meta
- [ ] Der Testserver sendet Sicherheits-Header und prüft das Formular serverseitig
- [ ] Impressum und Datenschutz sind von jeder Seite erreichbar und als Vorlage gekennzeichnet
- [ ] `npm run security` meldet keine Probleme
- [ ] Die Experimente (XSS, CSP, Sandbox, Referrer, Permissions, Einwilligung, SRI) sind durchgespielt
- [ ] `docs/security-review.md` und `docs/datenschutz-checkliste.md` sind ausgefüllt, offene Punkte stehen als offen da

## Kennzeichnung

Die Schritte wurden aus dem Portfolio-Stand des Moduls und den Übungen abgeleitet. Ausgeführt wurden nur die in den Schritten ausdrücklich genannten npm-Skripte, am 18.12.2026 im Cloud-Container (Linux). Alles andere, vor allem Browser-Schritte, Prüfungen im Validator, Lighthouse und der Test mit Hilfstechnik, ist **nicht ausgeführt**.
