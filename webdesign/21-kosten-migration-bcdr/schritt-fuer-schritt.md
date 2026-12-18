# Modul 21: Kosten, Migration, Governance und BCDR: Schritt für Schritt

*Erstellt am 18.12.2026.* Diese Anleitung führt durch die Etappe des Moduls im Portfolio. Die Übungen mit ihren Aufgaben und Musterlösungen stehen in den Dateien `21.1-…` und folgenden; der fertige Stand liegt in [`../portfolio/modul-21/`](../portfolio/modul-21/).

## Hintergrund

Das Portfolio wird zum Projekt mit Kosten und Risiken. Kalkulation, Relaunch-Plan, Backup und Notfallplan gehören zum Betrieb, auch wenn sie keine Zeile CSS enthalten.

Etappe im Portfolio: Betrieb und Projekt: Kosten, Relaunch mit Umleitungen, Migration, Governance, Sicherheits- und Kompatibilitätsrisiken, Backup und Notfallplanung am Portfolio.

## Vorbereitung

Arbeite in deinem Ordner `mein-portfolio` weiter, den du in Modul 20 fertiggestellt hast. Wenn du das nicht hast, kopiere den Stand des Vormoduls aus [`../portfolio/modul-20/`](../portfolio/modul-20/) in einen neuen Ordner. Die Werkzeuge stehen in [`../werkzeuge-einrichten.md`](../werkzeuge-einrichten.md).

## Schritte

### Schritt 1: Abhängigkeiten

Führe `npm ci` aus.

### Schritt 2: Kosten

Führe `npm run kosten -- docs/kosten/firmenwebsite.json` aus. Erwartet: 170,2 h und 15.318,00 €.

### Schritt 3: Umleitungen

Führe `npm run redirects -- docs/relaunch/url-mapping.csv --alt docs/relaunch/alte-urls.txt` aus. Erwartet: 0 Probleme. Mit `url-mapping-fehler.csv` statt der richtigen Tabelle: 11 Probleme.

### Schritt 4: Migration

Führe `node tools/legacy-check.js docs/migration/legacy.html docs/migration/legacy.css` aus. Erwartet: 38 Hinweise; bei `migriert.*` keine.

### Schritt 5: Tests

Führe `npm run build` und danach `npm test` aus. Im Container: 37 Tests bestanden.

### Schritt 6: Backup und Restore

Setze `BACKUP_PASSPHRASE`, führe `npm run backup` aus und prüfe mit `npm run restore:pruefen`. Ohne Passphrase entsteht ein unverschlüsseltes Archiv und eine Warnung.

### Schritt 7: Prüfkette

Führe `npm run css:browser`, `npm run lint`, `npm run validate:html`, `npm run namen` und `npm run doku` aus.

### Schritt 8: Grenzen benennen

Schreibe auf, welche Browser, Hoster und Betriebsfragen du nicht getestet hast.

## Kontrolle

Das Modul ist fertig, wenn Folgendes zutrifft (gleiche Liste wie in der README):

- [ ] `npm run kosten -- docs/kosten/firmenwebsite.json` ergibt 170,2 h und 15.318,00 €
- [ ] `npm run redirects` meldet 0 Probleme und die Fehlertabelle meldet 11
- [ ] `npm run legacy` findet in `legacy.*` Hinweise und in `migriert.*` keine
- [ ] `npm test` besteht (Kosten, Governance, Backup, Server-Modi und die Tests aus Modul 20)
- [ ] `npm run backup` und `npm run restore:pruefen` laufen mit Passphrase ohne Fehler; falsche Passphrase und verändertes Archiv werden erkannt
- [ ] `npm run css:browser`, `npm run lint`, `npm run validate:html`, `npm run namen` und `npm run doku` laufen ohne Fehler
- [ ] Du kannst begründen, welche Browser, Hoster und Betriebsfragen du nicht getestet hast

## Kennzeichnung

Die Schritte wurden aus dem Portfolio-Stand des Moduls und den Übungen abgeleitet. Ausgeführt wurden nur die in den Schritten ausdrücklich genannten npm-Skripte, am 18.12.2026 im Cloud-Container (Linux). Alles andere, vor allem Browser-Schritte, Prüfungen im Validator, Lighthouse und der Test mit Hilfstechnik, ist **nicht ausgeführt**.
