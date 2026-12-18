# Werkzeuge einrichten (Webdesign)

*Erstellt am 18.12.2026.*

## Was du brauchst

| Was | Wofür | Ab Modul |
|---|---|---|
| Texteditor (zum Beispiel Visual Studio Code) | HTML, CSS und JavaScript schreiben | 01 |
| Aktueller Browser mit DevTools (F12) | Seite ansehen, Styles und Konsole prüfen, Lighthouse | 01 |
| W3C Markup Validator (Webseite, Upload einer Datei) | HTML prüfen | 01 |
| Node.js 22 oder neuer (`engines` in `package.json`) mit npm | Prüf- und Build-Skripte ab Modul 12 | 12 |
| Playwright mit installierten Browsern | Browser-Tests (`npm run e2e`) | 20 |
| Git | Versionsverwaltung, Git-Hook, CI | 19 |

## Regeln

- Arbeite in einer eigenen Kopie (`mein-portfolio`). Der Ordner `portfolio/` ist die Referenz und bleibt unverändert.
- Trage nur erfundene Daten ein, keine echten persönlichen Angaben.
- Das Portfolio selbst braucht keine Abhängigkeiten; die Werkzeuge stehen in `devDependencies`. Installiere sie ab Modul 19 mit `npm ci`.
- Der Testserver (`npm run serve`) lauscht auf `http://localhost:8080` und ist nur für dein Gerät gedacht.

## Aufräumen

Lösche `node_modules/`, `dist/` und `backups/` in deiner Kopie, wenn du sie nicht mehr brauchst. Sie lassen sich mit `npm ci`, `npm run build` und `npm run backup` neu erzeugen.

## Was im Cloud-Container ausgeführt wurde

Am 18.12.2026 wurden in einem Container (Linux, Node.js 22) ausgeführt: `npm test` (Modul 12, 13, 16, 17, 18, 21), `npm run css:pruefen` (17, 18, 21), `npm run budget` (16, 17, 18, 21), `npm run security` (18, 21), sowie in Modul 21 nach `npm ci` zusätzlich `build`, `lint`, `format:pruefen`, `validate:html`, `namen`, `doku`, `css:browser`, `kosten`, `redirects`, `legacy`, `links`, `drittanbieter` und `backup`. Die Ergebnisse stimmen mit den Angaben in den Übungen überein; Besonderheiten stehen in [befehle-nicht-bestaetigt.md](befehle-nicht-bestaetigt.md).
