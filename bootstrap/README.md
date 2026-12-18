# Bootstrap: Lernreihe mit Übungen

Zwölf Module zu Bootstrap 5.3: Einbindung und Build, Raster, Utilities, Typografie und Farben, Komponenten, Formulare, JavaScript-Plugins, Responsiveness und Barrierefreiheit, Theming mit Sass, Performance und Integration, Designsystem und Praxisprojekt. Zu jedem Modul gehört eine Übung mit Hintergrund, Grundbegriffen, Aufgaben und nummerierten Schritten (Oberfläche: Browser-Entwicklertools; Kommandozeile: npm, Sass, Chrome ohne Fenster). Der Lehrplan ist neu geschrieben (siehe [lehrplan.md](lehrplan.md)), weil die Excel-Vorlage in allen Modulen denselben Text wiederholte.

> **Prüfstand, ehrlich:** **Die Befehle wurden im Cloud-Container ausgeführt** (Ubuntu 24.04, Bootstrap 5.3.9, Dart Sass 1.109, Node.js 22, Chrome ohne Fenster). Die Ausgaben in den Übungen stammen aus diesem Lauf; Messwerte wie Spaltenbreiten wurden im Browser ohne Fenster gelesen. **Nicht ausgeführt:** die CDN-Einbindung (der Container erreicht das CDN nicht; die Hashes stimmen mit der Dokumentation überein), die Einbindung in React, Bildschirmleser, die Oberfläche der Entwicklertools unter Windows. Die Übungen wurden mit keinem Lernenden erprobt. Offene Punkte: [befehle-nicht-bestaetigt.md](befehle-nicht-bestaetigt.md) und [lehrplan-korrekturen.md](lehrplan-korrekturen.md).

## Umgebung

Eine Linux-Umgebung (Ubuntu 24.04 in VM oder WSL) mit Node.js, npm, Python 3 und Chrome oder Chromium (Befehl `google-chrome`), außerdem ein Editor. Es wird kein Netzlabor und kein Hyper-V-Switch gebraucht; alle Seiten werden lokal aus Dateien geöffnet. Die Einrichtung steht in [werkzeuge-einrichten.md](werkzeuge-einrichten.md). Wer unter Windows ohne Linux arbeitet, liest die Messwerte in den Entwicklertools des Browsers (Taste F12); die Übungen beschreiben diesen Weg als „Oberfläche“.

## Module

| Nr. | Thema | Dauer | Prio | Prüfstand |
|---|---|---|---|---|
| [01](01-grundlagen-zielbild-und-rolle/) | Grundlagen, Zielbild und Bootstrap-Rolle | 6 h (8 UE) | 1 | im Container ausgeführt |
| [02](02-projektsetup-einbindung-und-build/) | Projektsetup, Einbindung und Build-Optionen | 6,75 h (9 UE) | 1 | im Container ausgeführt; CDN nicht |
| [03](03-layout-container-und-grid/) | Layout, Container und Grid-System | 7,5 h (10 UE) | 1 | im Container ausgeführt |
| [04](04-utilities-spacing-und-flexbox/) | Utilities, Spacing und Flexbox | 6,75 h (9 UE) | 1 | im Container ausgeführt |
| [05](05-typografie-farben-tabellen-und-bilder/) | Typografie, Farben, Tabellen und Bilder | 6 h (8 UE) | 1 | im Container ausgeführt |
| [06](06-komponenten-navigation-und-ui-elemente/) | Komponenten, Navigation und UI-Elemente | 7,5 h (10 UE) | 1 | im Container ausgeführt |
| [07](07-formulare-validierung-und-eingabe/) | Formulare, Validierung und Eingabeoberflächen | 7,5 h (10 UE) | 1 | im Container ausgeführt |
| [08](08-javascript-komponenten-und-interaktion/) | JavaScript-Komponenten und Interaktion | 7,5 h (10 UE) | 1 | im Container ausgeführt |
| [09](09-responsiveness-accessibility-und-ux/) | Responsiveness, Accessibility und UX | 6,75 h (9 UE) | 1 | im Container ausgeführt; Bildschirmleser nicht |
| [10](10-theming-sass-und-anpassung/) | Theming, Sass und Customization | 7,5 h (10 UE) | 1 | im Container ausgeführt |
| [11](11-performance-wartbarkeit-und-integration/) | Performance, Wartbarkeit und Integration | 6 h (8 UE) | 2 | im Container ausgeführt; React nicht |
| [12](12-designsystem-governance-und-praxisprojekt/) | Governance, Designsystem, Praxisprojekt und Roadmap | 6,75 h (9 UE) | 2 | im Container ausgeführt |

Summe: 110 Unterrichtseinheiten zu 45 Minuten (82,5 Stunden). Priorität 1 = Pflicht, 2 = Vertiefung, 3 = bei Zeit. 

## Weitere Dateien

- [lehrplan.md](lehrplan.md): der neue Lehrplan mit Lerneinheiten, Praxisaufgaben und Kontrollfragen.
- [werkzeuge-einrichten.md](werkzeuge-einrichten.md): Installation, Regeln, Aufräumen.
- [befehle-nicht-bestaetigt.md](befehle-nicht-bestaetigt.md) und [lehrplan-korrekturen.md](lehrplan-korrekturen.md).

## Aufbau eines Moduls

Ordner `NN-kurzname/` mit `README.md` und der Übung `NN.1-kurzname.md` (Hintergrund, Grundbegriffe, Aufgaben, Schritt für Schritt, Hinweise, Kontrollfragen, Musterlösung eingeklappt, Erweiterungen, Quellen).

## Hinweise

- Alle Firmen, Personen und Texte in den Beispielseiten sind erfunden.
- Version und Pakete sind festgelegt (`bootstrap@5.3.9`, `sass@1`). Mit neueren Hauptversionen von Sass kann das Übersetzen scheitern (Modul 02).
- Die Übungen ändern nichts außerhalb von `~/bs-NN`; jede endet mit „Aufräumen“.
- Keine Prüfungsvorbereitung für ein Zertifikat; Bootstrap hat keines.

## Lizenz

- **Code** (Beispieldateien und Skripte): [MIT-Lizenz](LICENSE)
- **Texte**: [CC BY 4.0](LICENSE-DOCS.md)
- Bootstrap ist ein Projekt der Bootstrap-Autoren (MIT-Lizenz); Chrome ist eine Marke von Google LLC, Node.js eine Marke der OpenJS Foundation. Dieses Repository steht in keiner Verbindung zu ihnen.

Autor: AnsibleArtisan4711
