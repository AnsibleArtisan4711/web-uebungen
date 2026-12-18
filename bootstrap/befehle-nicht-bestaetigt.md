# Befehle und Aussagen, die nicht bestätigt sind

Prüfliste für den ersten Durchlauf in einer eigenen Umgebung: Befund und Datum eintragen, danach den Hinweis in der Übung entfernen. Legende: **L** = im Labor (Cloud-Container) ausgeführt; **–** = nicht ausgeführt.

| Modul | Befehl oder Aussage | Status | Nächster Schritt |
|---|---|---|---|
| alle | `messen.sh` unter Windows (ohne Linux) | – | Werte in den Entwicklertools (F12) ablesen und mit der Musterlösung vergleichen |
| alle | Namen der Entwicklertools-Bereiche („Elemente“, „Berechnet“, Geräteleiste) | – | in der eigenen Browserversion prüfen |
| 01 | `npm view`, Messwerte Reboot | L | wiederholen; Versionsnummer ändert sich |
| 02 | CDN-Einbindung | – (Hashes mit Dokumentation verglichen: gleich) | mit Netzzugang im Browser öffnen |
| 02 | Sass 2 scheitert an Bootstrap 5.3.9 | L | vor einem Wechsel Dokumentation prüfen |
| 03 bis 04 | Spalten-, Container-, Abstandsmessungen | L; Fenster unter 500 Pixel nicht messbar | Geräteleiste der Entwicklertools |
| 05 | Kontrastrechnung (WCAG-Formel) | L | mit Werkzeug der Entwicklertools gegenprüfen |
| 06 bis 08 | Navbar, Formular, Modal, Dropdown, Tooltip, Offcanvas, Toast | L (Chrome ohne Fenster) | im normalen Browserfenster mit Maus und Tastatur |
| 09 | Bildschirmleser, Lighthouse | – | mit NVDA bzw. Browserwerkzeug nachprüfen |
| 10 | Sass-Theme, Farbmodi | L | wiederholen |
| 11 | `esbuild`-Größen, `npm outdated` | L | Zahlen ändern sich mit Versionen |
| 11 | Einbindung in React | – | in einem eigenen React-Projekt prüfen |
| 12 | Prüfstrecke `npm run pruefen` | L | wiederholen |
