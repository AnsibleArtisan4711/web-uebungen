# Befehle und Schritte, die nicht bestätigt wurden

## Nachtrag 18.12.2026 (Schritt für Schritt)

**Ausgeführt** (Container, Linux, Node.js 22, am 18.12.2026): die in [werkzeuge-einrichten.md](werkzeuge-einrichten.md) genannten npm-Skripte. In Modul 21 liefen `npm test` (37 Tests, alle bestanden, aber erst nach `npm run build`; ohne `dist/` scheitern 4 Build-Tests), `validate:html`, `lint`, `namen` (0 Verstöße, 2 Hinweise zu ungenutzten Klassen) und `doku` ohne Befund. `css:browser` meldet 5 Warnungen, keinen Fehler. In Modul 16, 17 und 18 meldet `npm run budget` 3 PNG-Dateien über Budget (Rückgabewert 1); die Ursache steht im CHANGELOG (0.21.1).

**Nicht ausgeführt:** alle Browser-Schritte (Anzeige, DevTools, Lighthouse, axe, Bildschirmleser, Gerätetest), der W3C Validator im Web, `npm run validate:w3c` (benötigt Netzzugriff auf einen externen Dienst), `npm run e2e` und `e2e:baseline` (Playwright-Browser nicht installiert), der CI-Workflow auf GitHub, Windows-spezifische Pfade und Befehle. Die Module 01 bis 11 haben keine Skripte; ihre Schritte sind nicht ausgeführt.

**Nicht geprüft:** rechtliche Inhalte der Vorlagen für Impressum und Datenschutz.
