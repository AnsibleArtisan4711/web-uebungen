# Lehrplan: Bootstrap

| Eigenschaft | Details |
| :--- | :--- |
| **Zielgruppe** | Auszubildende, Quereinsteiger und angehende Systemadministratoren, die Weboberflächen für Verwaltungswerkzeuge oder kleine Webseiten gestalten (Raum Österreich/EU) |
| **Vorkenntnisse** | IT-Grundlagen, Grundkenntnisse in HTML und CSS (Kurs Webdesign) und in einer Programmier- oder Skriptsprache; keine Bootstrap-Vorkenntnisse |
| **Gesamtumfang** | 12 Module, 110 UE (zu 45 Minuten; 82,5 Stunden) |
| **Fokus-Technologien** | Bootstrap 5.3 (Grid, Komponenten, Utilities, JavaScript-Plugins, Sass-Anpassung), CSS, npm, Dart Sass, Browser-Entwicklertools |
| **Thematische Abgrenzung (Out of Scope)** | Keine Wiederholung von HTML und CSS (Kurs Webdesign). Keine Einführung in React, Vue oder Angular; sie werden nur kurz als Einbindungsziele genannt. Bootstrap 6 ist als Vorabversion erhältlich und nicht Gegenstand. Kein Zertifikat. |

## A. Kursübersicht & Metadaten

### 1. Tabellarische Gesamtübersicht (Master-Tabelle)

| Modul-Nr. | Modultitel | Priorität (1/2/3) | Stunden (UE) |
|---|---|---|---|
| 1 | Grundlagen, Zielbild und Bootstrap-Rolle | 1 | 8 |
| 2 | Projektsetup, Einbindung und Build-Optionen | 1 | 9 |
| 3 | Layout, Container und Grid-System | 1 | 10 |
| 4 | Utilities, Spacing und Flexbox | 1 | 9 |
| 5 | Typografie, Farben, Tabellen und Bilder | 1 | 8 |
| 6 | Komponenten, Navigation und UI-Elemente | 1 | 10 |
| 7 | Formulare, Validierung und Eingabeoberflächen | 1 | 10 |
| 8 | JavaScript-Komponenten und Interaktion | 1 | 10 |
| 9 | Responsiveness, Accessibility und UX | 1 | 9 |
| 10 | Theming, Sass und Customization | 1 | 10 |
| 11 | Performance, Wartbarkeit und Integration | 2 | 8 |
| 12 | Governance, Designsystem, Praxisprojekt und Roadmap | 2 | 9 |
| **Gesamt** | 12 Module | | **110** |

### 2. Quellen

**Gelesen/abgerufen:** `npm view bootstrap` (Registry, 18.12.2026: `latest` 5.3.9, `next` 6.0.0-alpha.2, Lizenz MIT); die Download-Seite der Bootstrap-Dokumentation <https://getbootstrap.com/docs/5.3/getting-started/download/> (gespeicherte Kopie vom 17.12.2026, nur der Abschnitt „CDN via jsDelivr“); Ergebnisse einer Websuche zu Bootstrap-Releases (Bootstrap-Blog). **Nicht seitenweise gelesen:** die übrige Bootstrap-Dokumentation. Klassennamen, Breakpoints, Abstandsskala, Containerbreiten, Komponentenverhalten und Sass-Reihenfolge wurden stattdessen durch Läufe im Container (Chrome, Sass, npm) belegt; die Läufe stehen in den Übungen. Aussagen zu Einsatz, Alternativen und Arbeitsweisen sind Fachwissen und nicht bestätigt.

**Zuordnung zur Excel-Vorlage (meine Annahme):** Die Module der Vorlage wurden übernommen und um Typografie/Farben/Tabellen/Bilder (Modul 5) ergänzt; Governance und Praxislabs sind in Modul 12 vereint (siehe `lehrplan-korrekturen.md`).

### 3. Labor-Setup & Rahmenbedingungen

Eine Linux-Umgebung (Ubuntu 24.04 in VM oder WSL) mit Node.js, npm, Python 3, Chrome oder Chromium und einem Editor. Ein privater Hyper-V-Switch ist nicht nötig, da alle Seiten lokal aus Dateien geöffnet werden. Zugriff auf die npm-Registry für `npm install`. Nur erfundene Beispieltexte.

## B. Detaillierter Modulaufbau

### Modul 1: Grundlagen, Zielbild und Bootstrap-Rolle
* **Priorität:** 1
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende: bootstrap als CSS-Framework mit JavaScript-Plugins einordnen und von handgeschriebenem CSS, Utility-Frameworks und Komponentenbibliotheken abgrenzen.
  * Nach Abschluss dieses Moduls kann der Lernende: die Wirkung von Bootstraps Basisstil (Reboot) an gemessenen Werten zeigen.
  * Nach Abschluss dieses Moduls kann der Lernende: das Mobile-First-Prinzip an den Media Queries der Bibliothek belegen.
  * Nach Abschluss dieses Moduls kann der Lernende: versionsstand und Lizenz mit `npm view` prüfen, statt sie aus dem Gedächtnis zu nennen.
* **Voraussetzungen:** Grundkenntnisse in HTML und CSS (siehe Kurs Webdesign), ein Texteditor, Node.js mit `npm` und ein Chrome-Browser. Ohne Vorkenntnisse in Bootstrap.

#### Tabelle „Lerneinheiten laut Lehrplan“
| Einheit | Inhalt | Stunden (UE) |
| :--- | :--- | :--- |
| 1.1 | Rolle von Bootstrap im Frontend-Ökosystem: Framework, Utilities, Komponenten | 1.5 |
| 1.2 | Mobile First und Responsive Webdesign: Breakpoints und `min-width` | 1.5 |
| 1.3 | Reboot: Basisstil und Browser-Unterschiede | 1 |
| 1.4 | Versionen, Lizenz, Support-Lage und Vorabversion 6 | 1 |
| 1.5 | Einbindungsarten im Überblick: CDN, lokal, npm | 1 |
| 1.6 | Einsatzszenarien und Alternativen (Utility-Frameworks, eigenes CSS) | 1 |
| 1.7 | Typische Fehlerbilder bei Einbindung und Versionsstand | 1 |

*Summe der Einheiten: 8 UE.*

#### Praxisaufgaben (Hands-on Lab)

1. **Version und Lizenz prüfen:** Ermittle mit `npm view`, welche Version aktuell ist, welche Vorabversion es gibt und unter welcher Lizenz Bootstrap steht.
2. **Reboot sichtbar machen:** Lege dieselbe Seite einmal ohne und einmal mit Bootstrap an und vergleiche fünf berechnete Werte.
3. **Mobile First belegen:** Zähle in der Bootstrap-CSS-Datei die Media Queries nach Art und Breite.
4. **Einsatzentscheidung:** Entscheide für drei Vorhaben, ob Bootstrap passt, und begründe in je zwei Sätzen.

Die ausgearbeitete Übung mit Schritten steht in `01-grundlagen-zielbild-und-rolle/01.1-grundlagen-zielbild-und-rolle.md`.

#### Kontrollfragen
1. Was bedeutet „Mobile First“ für die Richtung der Media Queries?
2. Welche Aufgabe hat Reboot, und woran siehst du ihn in den Messwerten?
3. Worin unterscheidet sich ein Utility von einer Komponente?
4. Warum steht in der Anleitung `bootstrap@5.3.9` statt nur `bootstrap`?

---

### Modul 2: Projektsetup, Einbindung und Build-Optionen
* **Priorität:** 1
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende: bootstrap per CDN, als Download und per npm einbinden und die Unterschiede benennen.
  * Nach Abschluss dieses Moduls kann der Lernende: einen Integritätshash (SRI) berechnen und prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende: die Dateien im Ordner `dist` unterscheiden (Bundle, Grid-only, Reboot, Utilities, RTL).
  * Nach Abschluss dieses Moduls kann der Lernende: eine eigene Sass-Datei mit npm-Skript zu CSS bauen und die Seite mit dem Ergebnis prüfen.
* **Voraussetzungen:** Modul 01. Node.js und npm, Chrome im Pfad (Linux/WSL) oder die Browser-Entwicklertools.

#### Tabelle „Lerneinheiten laut Lehrplan“
| Einheit | Inhalt | Stunden (UE) |
| :--- | :--- | :--- |
| 2.1 | Bootstrap per CDN, Download und npm im Vergleich | 1.5 |
| 2.2 | SRI und `crossorigin`: Integrität prüfen | 1 |
| 2.3 | Inhalt von `dist`: Bundle, Grid, Reboot, Utilities, RTL, Source Maps | 1.5 |
| 2.4 | Projektstruktur, `package.json` und `.gitignore` | 1.5 |
| 2.5 | Sass einbinden und per npm-Skript bauen | 1.75 |
| 2.6 | Popper und die Entscheidung Bundle oder getrennt | 0.75 |
| 2.7 | Typische Fehlerbilder: Pfade, Version, doppelte Einbindung | 1 |

*Summe der Einheiten: 9 UE.*

#### Praxisaufgaben (Hands-on Lab)

1. **Integritätshash berechnen:** Berechne den SHA-384-Hash der CSS- und der Bundle-Datei aus dem npm-Paket.
2. **Die Dateien kennen:** Liste die Dateien in `dist/css` und `dist/js` ohne Source Maps und RTL-Varianten, und vergleiche die Größen.
3. **Projekt aufsetzen:** Lege `src/scss` und `public` an und baue per npm-Skript eine eigene Sass-Datei zu CSS.
4. **Prüfen:** Lade die Seite mit dem erzeugten CSS und dem Bundle, und prüfe die Version im Browser.

Die ausgearbeitete Übung mit Schritten steht in `02-projektsetup-einbindung-und-build/02.1-projektsetup-einbindung-und-build.md`.

#### Kontrollfragen
1. Wozu dient das Attribut `integrity`, und was passiert bei einer Abweichung?
2. Wann nimmst du `bootstrap.bundle.min.js` und wann `bootstrap.min.js`?
3. Warum gehört `node_modules/` nicht ins Repository?
4. Was enthält `bootstrap-grid.min.css`, und wozu eignet es sich?

---

### Modul 3: Layout, Container und Grid-System
* **Priorität:** 1
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende: container-Arten wählen und ihre Breite je Breakpoint messen.
  * Nach Abschluss dieses Moduls kann der Lernende: ein Raster aus `row` und `col-*` aufbauen und das Umbrechen an Breakpoints belegen.
  * Nach Abschluss dieses Moduls kann der Lernende: gutter, Offset und Reihenfolge (`order`) einsetzen.
  * Nach Abschluss dieses Moduls kann der Lernende: ein Seitenlayout mit Kopf, Seitenleiste, Inhalt und Fuß bauen, das auf kleinen Bildschirmen untereinander steht.
* **Voraussetzungen:** Module 01 und 02; Box-Modell und Flexbox-Grundlagen (siehe Kurs Webdesign).

#### Tabelle „Lerneinheiten laut Lehrplan“
| Einheit | Inhalt | Stunden (UE) |
| :--- | :--- | :--- |
| 3.1 | Breakpoints und Mobile First im Raster | 1.5 |
| 3.2 | Container-Arten und Maximalbreiten | 1.25 |
| 3.3 | Zeilen und Spalten: zwölf Teile, automatische Breiten | 1.5 |
| 3.4 | Responsive Spalten: `col-sm` bis `col-xxl` | 1.5 |
| 3.5 | Gutter, `g-*`, `gx-*`, `gy-*` | 1.25 |
| 3.6 | Offset, `order` und Ausrichtung der Zeile | 1.5 |
| 3.7 | Typische Fehlerbilder: `col` ohne `row`, Verschachtelung, Überbreite | 1.5 |

*Summe der Einheiten: 10 UE.*

#### Praxisaufgaben (Hands-on Lab)

1. **Spalten messen:** Baue eine Zeile mit drei Spalten `col-12 col-md-6 col-lg-4` und miss die Spaltenbreiten und die Zeilenzahl bei fünf Fensterbreiten.
2. **Container vergleichen:** Miss die Breite von `.container`, `.container-md` und `.container-fluid` bei 800 und 1300 Pixel.
3. **Gutter:** Lies den seitlichen Innenabstand bei Standard, `g-0` und `gx-5` ab.
4. **Offset und Reihenfolge:** Schiebe eine Spalte mit Offset und kehre zwei Spalten mit `order` um.
5. **Seitenlayout:** Baue Kopf, Seitenleiste (`col-md-3`), Inhalt (`col-md-9`) und Fuß; beweise, dass die Leiste unterhalb `md` über dem Inhalt steht.

Die ausgearbeitete Übung mit Schritten steht in `03-layout-container-und-grid/03.1-layout-container-und-grid.md`.

#### Kontrollfragen
1. Was bedeutet `col-12 col-md-6 col-lg-4`?
2. Warum liegt der Gutter in den Spalten und nicht zwischen ihnen?
3. Wann unterscheidet sich `.container-md` von `.container`?
4. Warum ist `order` für die Barrierefreiheit heikel?

---

### Modul 4: Utilities, Spacing und Flexbox
* **Priorität:** 1
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende: die Abstandsskala `0` bis `5` und `auto` lesen und messen.
  * Nach Abschluss dieses Moduls kann der Lernende: flexbox mit Utilities (`d-flex`, `justify-content-*`, `align-items-*`, `gap-*`) einsetzen.
  * Nach Abschluss dieses Moduls kann der Lernende: anzeige und Richtung responsiv wechseln (`d-md-block`, `flex-md-row`).
  * Nach Abschluss dieses Moduls kann der Lernende: erklären, warum Utilities eigene Regeln schlagen (`!important`).
* **Voraussetzungen:** Module 01 bis 03.

#### Tabelle „Lerneinheiten laut Lehrplan“
| Einheit | Inhalt | Stunden (UE) |
| :--- | :--- | :--- |
| 4.1 | Prinzip der Utility-Klassen und ihr Zusammenspiel mit Komponenten | 1 |
| 4.2 | Abstandsskala: Außen-/Innenabstand, `auto`, Richtungen | 1.5 |
| 4.3 | Farb- und Hintergrund-Utilities, Rahmen, Rundungen | 1.25 |
| 4.4 | Display und responsive Sichtbarkeit | 1.25 |
| 4.5 | Flexbox-Utilities: Richtung, Ausrichtung, `gap`, `flex-wrap` | 1.75 |
| 4.6 | Positionierung, Größen (`w-*`, `h-*`) und Überlauf | 1.25 |
| 4.7 | Typische Fehlerbilder: `!important`, Mischung mit eigenem CSS | 1 |

*Summe der Einheiten: 9 UE.*

#### Praxisaufgaben (Hands-on Lab)

1. **Abstandsskala messen:** Lies für `m-0` bis `m-5` den Außenabstand und für `mx-auto` den berechneten linken Abstand.
2. **Flexbox:** Verteile drei Elemente mit `justify-content-between` und lies die Positionen.
3. **Responsive Richtung und Anzeige:** Wechsle die Richtung mit `flex-md-row` und blende mit `d-none d-md-block` ein.
4. **Utility gegen eigene Klasse:** Zeige, welche Farbe gewinnt, und zähle `!important` in der Utility-Datei.

Die ausgearbeitete Übung mit Schritten steht in `04-utilities-spacing-und-flexbox/04.1-utilities-spacing-und-flexbox.md`.

#### Kontrollfragen
1. Wie viele Pixel hat `p-4`, und woraus folgt das?
2. Was bewirkt `d-none d-md-block`?
3. Warum gewinnt `.text-primary` gegen eine eigene Regel `.eigen { color: red; }`?
4. Wozu dienen `ms-*` und `me-*`?

---

### Modul 5: Typografie, Farben, Tabellen und Bilder
* **Priorität:** 1
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende: die responsive Überschriftengröße messen und `display-*`, `lead`, `fs-*` einsetzen.
  * Nach Abschluss dieses Moduls kann der Lernende: farbklassen (`text-*`, `bg-*`, `text-bg-*`) anwenden und den Kontrast mit einer Formel prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende: tabellen mit `table`-Klassen gestalten und responsiv einbetten.
  * Nach Abschluss dieses Moduls kann der Lernende: bilder mit `img-fluid` skalieren und die Wirkung belegen.
* **Voraussetzungen:** Module 01 bis 04. Für die Kontrastprüfung genügt Python 3.

#### Tabelle „Lerneinheiten laut Lehrplan“
| Einheit | Inhalt | Stunden (UE) |
| :--- | :--- | :--- |
| 5.1 | Reboot und Grundtypografie: Schriften, Überschriften, Absätze | 1.25 |
| 5.2 | Fließende Überschriftengrößen, `display-*`, `lead`, `fs-*` | 1.25 |
| 5.3 | Farbsystem: Themenfarben, Text- und Hintergrundklassen | 1.25 |
| 5.4 | Kontrast und Lesbarkeit nach WCAG | 1.25 |
| 5.5 | Tabellen: Varianten und responsive Hülle | 1.25 |
| 5.6 | Bilder und Figuren: `img-fluid`, `alt` | 1 |
| 5.7 | Typische Fehlerbilder: Farbe als einziger Hinweis, überbreite Tabellen | 0.75 |

*Summe der Einheiten: 8 UE.*

#### Praxisaufgaben (Hands-on Lab)

1. **Überschriftengrößen:** Miss `h1` bis `h6`, `.display-1` und `.lead` bei 500 und 1300 Pixel.
2. **Kontrast prüfen:** Lies Vorder- und Hintergrundfarbe von sechs Elementen aus und berechne das Kontrastverhältnis.
3. **Tabelle:** Setze eine gestreifte Tabelle in `table-responsive` und belege Zebra und Scrollverhalten.
4. **Bild:** Zeige den Unterschied mit und ohne `img-fluid`.

Die ausgearbeitete Übung mit Schritten steht in `05-typografie-farben-tabellen-und-bilder/05.1-typografie-farben-tabellen-und-bilder.md`.

#### Kontrollfragen
1. Warum sind `h1` und `.display-1` unterhalb von 1200 Pixel unterschiedlich groß, je nach Fenster?
2. Was ist der Unterschied zwischen `h3` und `.fs-3`?
3. Welches Kontrastverhältnis fordert WCAG AA für normalen Text?
4. Wozu dient `.table-responsive`?

---

### Modul 6: Komponenten, Navigation und UI-Elemente
* **Priorität:** 1
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende: navbar, Karten, Buttons, Badges, Breadcrumb und Pagination mit korrekter Struktur einsetzen.
  * Nach Abschluss dieses Moduls kann der Lernende: das Zusammenklappen der Navbar belegen.
  * Nach Abschluss dieses Moduls kann der Lernende: die Struktur von Komponenten mit einem eigenen Prüfskript kontrollieren.
  * Nach Abschluss dieses Moduls kann der Lernende: ein Kartenraster mit `row-cols-*` bauen.
* **Voraussetzungen:** Module 01 bis 05, Python 3.

#### Tabelle „Lerneinheiten laut Lehrplan“
| Einheit | Inhalt | Stunden (UE) |
| :--- | :--- | :--- |
| 6.1 | Aufbau von Komponenten: Basisklasse und Varianten | 1 |
| 6.2 | Navbar: Aufbau, `navbar-expand-*`, Umschalter | 2 |
| 6.3 | Buttons, Button-Gruppen, Badges | 1.5 |
| 6.4 | Cards und Kartenraster mit `row-cols-*` | 1.5 |
| 6.5 | Breadcrumb, Pagination, Nav und Tabs | 1.5 |
| 6.6 | List group, Alerts, Progress im Überblick | 1.5 |
| 6.7 | Typische Fehlerbilder: Struktur, Zustände, deaktivierte Links | 1 |

*Summe der Einheiten: 10 UE.*

#### Praxisaufgaben (Hands-on Lab)

1. **Navbar bauen und messen:** Baue eine Navbar mit Umschalter; miss Sichtbarkeit bei 500 und 1000 Pixel und klappe sie bei 500 Pixel auf.
2. **Struktur prüfen:** Schreibe ein Prüfskript für Umschalter, `aria-current`, Breadcrumb und Pagination und teste es an einer richtigen und einer fehlerhaften Seite.
3. **Kartenraster:** Baue sechs Karten mit `row-cols-1 row-cols-md-3` und zähle die Spalten je Zeile.
4. **Deaktivierter Link:** Belege, dass `.disabled` nur die Mausbedienung sperrt.

Die ausgearbeitete Übung mit Schritten steht in `06-komponenten-navigation-und-ui-elemente/06.1-komponenten-navigation-und-ui-elemente.md`.

#### Kontrollfragen
1. Was fehlt, wenn ein Umschalter nicht funktioniert, obwohl `data-bs-toggle` gesetzt ist?
2. Wozu dient `aria-current="page"`?
3. Warum reicht `.disabled` bei einem Link nicht aus?
4. Wie viele Karten stehen bei `row-cols-1 row-cols-md-3` ab `md` in einer Zeile?

---

### Modul 7: Formulare, Validierung und Eingabeoberflächen
* **Priorität:** 1
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende: formularelemente mit `form-control`, `form-select`, `form-check` und `form-label` aufbauen.
  * Nach Abschluss dieses Moduls kann der Lernende: die Browser-Validierung mit Bootstrap-Rückmeldungen (`was-validated`, `invalid-feedback`) kombinieren und mit Testwerten belegen.
  * Nach Abschluss dieses Moduls kann der Lernende: beschriftungen prüfen: jedes Eingabefeld braucht ein Label.
  * Nach Abschluss dieses Moduls kann der Lernende: eingabegruppen und Schaltoptionen einsetzen.
* **Voraussetzungen:** Module 01 bis 06, HTML-Formulare (siehe Kurs Webdesign), Python 3.

#### Tabelle „Lerneinheiten laut Lehrplan“
| Einheit | Inhalt | Stunden (UE) |
| :--- | :--- | :--- |
| 7.1 | Formularelemente und Beschriftungen: `form-control`, `form-select`, `form-label` | 1.5 |
| 7.2 | Kontrollkästchen, Optionsfelder, Schalter | 1.25 |
| 7.3 | Formularlayout mit Raster und Utilities | 1.5 |
| 7.4 | Input Groups und Floating Labels | 1.25 |
| 7.5 | Validierung: Browserprüfung, `was-validated`, Rückmeldungen | 2 |
| 7.6 | Hilfetexte, Fehlermeldungen und Beschriftungspflicht | 1.25 |
| 7.7 | Typische Fehlerbilder: `novalidate`, fehlende Labels, Browser-Eigenheiten | 1.25 |

*Summe der Einheiten: 10 UE.*

#### Praxisaufgaben (Hands-on Lab)

1. **Formular bauen:** Baue ein Formular mit Name, E-Mail, Auswahl und Kontrollkästchen.
2. **Validierung belegen:** Prüfe mit Testwerten, welche Felder ungültig sind, und wann die Rückmeldung sichtbar wird.
3. **Labels prüfen:** Schreibe ein Prüfskript für Beschriftungen und teste es an einer richtigen und einer fehlerhaften Seite.
4. **Eingabegruppe:** Baue eine Eingabegruppe mit Zusatz und prüfe Aufbau und Breite.

Die ausgearbeitete Übung mit Schritten steht in `07-formulare-validierung-und-eingabe/07.1-formulare-validierung-und-eingabe.md`.

#### Kontrollfragen
1. Wozu dient `novalidate`, und wann setzt du `was-validated`?
2. Warum löst `minlength` bei einem per Skript gesetzten Wert nicht aus?
3. Welche Rolle spielt `for` am Label?
4. Warum genügt die Validierung im Browser nicht?

---

### Modul 8: JavaScript-Komponenten und Interaktion
* **Priorität:** 1
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende: modal, Dropdown, Tooltip, Offcanvas und Toast per Datenattribut und per JavaScript steuern.
  * Nach Abschluss dieses Moduls kann der Lernende: die Ereignisfolge einer Komponente (`show`, `shown`, `hide`, `hidden`) beobachten.
  * Nach Abschluss dieses Moduls kann der Lernende: zustandsattribute (`aria-expanded`, `aria-modal`, `aria-describedby`) als Prüfpunkte lesen.
  * Nach Abschluss dieses Moduls kann der Lernende: das Fehlerbild „Popper fehlt“ erkennen.
* **Voraussetzungen:** Module 01 bis 07; JavaScript-Grundkenntnisse (Funktionen, Ereignisse, `Promise`).

#### Tabelle „Lerneinheiten laut Lehrplan“
| Einheit | Inhalt | Stunden (UE) |
| :--- | :--- | :--- |
| 8.1 | Datenattribute und JavaScript-API; Instanzen | 1.25 |
| 8.2 | Modal und Offcanvas: Aufbau, Ereignisse, Fokus | 2 |
| 8.3 | Collapse und Accordion | 1.25 |
| 8.4 | Dropdown, Tooltip, Popover und Popper | 2 |
| 8.5 | Toast und Carousel | 1.5 |
| 8.6 | Ereignisse, Zustandsattribute und eigene Skripte | 1.25 |
| 8.7 | Typische Fehlerbilder: Popper, Initialisierung, Zeitpunkt | 0.75 |

*Summe der Einheiten: 10 UE.*

#### Praxisaufgaben (Hands-on Lab)

1. **Fünf Komponenten steuern:** Öffne und schließe Modal, Dropdown, Tooltip, Offcanvas und Toast per JavaScript und lies die Zustandsattribute ab.
2. **Ereignisfolge:** Belege die Reihenfolge `show`, `shown`, `hide`, `hidden` am Modal.
3. **Fehlerbild Popper:** Lade nur `bootstrap.min.js` und beobachte, was beim Dropdown passiert.

Die ausgearbeitete Übung mit Schritten steht in `08-javascript-komponenten-und-interaktion/08.1-javascript-komponenten-und-interaktion.md`.

#### Kontrollfragen
1. Warum wartest du auf `shown.bs.modal` und nicht auf den Klick?
2. Welches Attribut kennzeichnet am Modal, dass es geöffnet ist und der Rest der Seite inaktiv ist?
3. Warum zeigt `data-bs-toggle="tooltip"` allein keinen Tooltip?
4. Was fehlt, wenn das Dropdown mit einer Meldung zu Popper scheitert?

---

### Modul 9: Responsiveness, Accessibility und UX
* **Priorität:** 1
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende: überlauf bei schmalen Fenstern (horizontales Scrollen) erkennen und beheben.
  * Nach Abschluss dieses Moduls kann der Lernende: die Struktur einer Seite mit einem eigenen Skript auf typische Barrierefreiheitsfehler prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende: tastaturreihenfolge, Sprunglink und Bedienelemente mit Namen beurteilen.
  * Nach Abschluss dieses Moduls kann der Lernende: grenzen automatischer Prüfung benennen.
* **Voraussetzungen:** Module 01 bis 08, Python 3.

#### Tabelle „Lerneinheiten laut Lehrplan“
| Einheit | Inhalt | Stunden (UE) |
| :--- | :--- | :--- |
| 9.1 | Responsive Prüfung: Breakpoints, Überlauf, Bedienflächen | 1.5 |
| 9.2 | Semantische Struktur: Landmarken, Überschriften | 1.25 |
| 9.3 | Tastaturbedienung, Fokus, Sprunglink | 1.25 |
| 9.4 | Kontrast, Farbe als Hinweis, Bewegung | 1 |
| 9.5 | Bedienelemente mit Namen: Beschriftung, ARIA | 1.25 |
| 9.6 | UX-Entscheidungen: Rückmeldung, Fehlermeldungen, Ladezustände | 1.75 |
| 9.7 | Typische Fehlerbilder und Grenzen automatischer Prüfung | 1 |

*Summe der Einheiten: 9 UE.*

#### Praxisaufgaben (Hands-on Lab)

1. **Überlauf finden und beheben:** Messe eine Seite mit breiter Tabelle bei vier Breiten und behebe den Überlauf.
2. **Struktur prüfen:** Schreibe `a11y_check.py` und prüfe eine gute und eine fehlerhafte Seite.
3. **Tastaturreihenfolge:** Liste die per Tab erreichbaren Elemente in ihrer Reihenfolge.
4. **Systemeinstellungen:** Weise Bewegungsreduzierung und Sprunglink-Klasse in Bootstrap nach.

Die ausgearbeitete Übung mit Schritten steht in `09-responsiveness-accessibility-und-ux/09.1-responsiveness-accessibility-und-ux.md`.

#### Kontrollfragen
1. Wie erkennst du per Skript, dass eine Seite breiter ist als das Fenster?
2. Warum braucht ein Button mit nur einem Symbol ein `aria-label`?
3. Was leistet ein Sprunglink?
4. Was kann ein Prüfskript für Barrierefreiheit nicht leisten?

---

### Modul 10: Theming, Sass und Customization
* **Priorität:** 1
* **Zeitaufwand:** 10 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende: bootstrap mit Sass-Variablen anpassen und die richtige Importreihenfolge einhalten.
  * Nach Abschluss dieses Moduls kann der Lernende: die Farb-Map um eine eigene Farbe erweitern und eine eigene Utility ergänzen.
  * Nach Abschluss dieses Moduls kann der Lernende: cSS-Variablen zur Laufzeit und Sass-Variablen beim Bauen unterscheiden.
  * Nach Abschluss dieses Moduls kann der Lernende: farbmodi mit `data-bs-theme` umschalten.
* **Voraussetzungen:** Module 01 bis 09, Modul 02 (Sass-Build).

#### Tabelle „Lerneinheiten laut Lehrplan“
| Einheit | Inhalt | Stunden (UE) |
| :--- | :--- | :--- |
| 10.1 | Anpassungsebenen: Sass-Variablen, CSS-Variablen, eigene Regeln | 1.25 |
| 10.2 | Importreihenfolge und `!default` | 1.5 |
| 10.3 | Farben, Maps und Schleifen: neue Themenfarbe | 1.5 |
| 10.4 | Utility-API: eigene Klassen erzeugen | 1.5 |
| 10.5 | Farbmodi mit `data-bs-theme` | 1.25 |
| 10.6 | Sass-Warnungen und Modulsystem (`@use`) | 1.25 |
| 10.7 | Typische Fehlerbilder: Reihenfolge, Bearbeiten von `node_modules` | 1.75 |

*Summe der Einheiten: 10 UE.*

#### Praxisaufgaben (Hands-on Lab)

1. **Theme bauen:** Schreibe `theme.scss` mit eigener Primärfarbe, ohne Rundungen, größerer Grundschrift, einer neuen Farbe `brand` und einer Utility `cursor`.
2. **Warnungen:** Zähle die Sass-Warnungen mit und ohne die beiden Schalter.
3. **Ergebnis messen:** Prüfe im Browser Primärfarbe, Rundung, Schriftgröße, die neue Farbe und die neue Utility.
4. **Laufzeit und Modus:** Setze `--bs-primary-rgb` zur Laufzeit und schalte den dunklen Modus ein; beobachte, was sich ändert.
5. **Fehlerbild Reihenfolge:** Setze `$primary` nach dem Import und prüfe, dass nichts passiert.

Die ausgearbeitete Übung mit Schritten steht in `10-theming-sass-und-anpassung/10.1-theming-sass-und-anpassung.md`.

#### Kontrollfragen
1. Warum stehen eigene Variablenwerte vor dem Import von `variables`?
2. Was entsteht aus `$custom-colors: ("brand": #7048e8)` im CSS?
3. Warum färbt `--bs-primary-rgb` den Button nicht um?
4. Wie schaltest du eine Seite auf den dunklen Modus?

---

### Modul 11: Performance, Wartbarkeit und Integration
* **Priorität:** 2
* **Zeitaufwand:** 8 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende: die Größe des CSS durch Import nur der benötigten Teile verkleinern und mit gzip messen.
  * Nach Abschluss dieses Moduls kann der Lernende: javaScript nach Komponenten einbinden und die Wirkung messen.
  * Nach Abschluss dieses Moduls kann der Lernende: eine Aktualisierung von Bootstrap mit npm prüfen und durchführen.
  * Nach Abschluss dieses Moduls kann der Lernende: die Einbindung in ein SPA-Framework oder CMS beschreiben.
* **Voraussetzungen:** Module 02 und 10, `gzip`, Node.js.

#### Tabelle „Lerneinheiten laut Lehrplan“
| Einheit | Inhalt | Stunden (UE) |
| :--- | :--- | :--- |
| 11.1 | Größenbetrachtung: ungepackt, gzip, brotli | 1 |
| 11.2 | Sass nach Bedarf importieren: schlankes CSS | 1.5 |
| 11.3 | JavaScript nach Plugins einbinden, Bundler-Bezug | 1.25 |
| 11.4 | Versionierung, Lockfile und Aktualisierungsstrategie | 1.25 |
| 11.5 | Integration in SPA-Frameworks und Komponentenbibliotheken | 1.25 |
| 11.6 | Integration in CMS-Themes und bestehende Seiten | 1 |
| 11.7 | Typische Fehlerbilder: doppelte Einbindung, fehlende Klassen nach Kürzung | 0.75 |

*Summe der Einheiten: 8 UE.*

#### Praxisaufgaben (Hands-on Lab)

1. **Schlankes CSS:** Baue `schlank.css` aus Raster, Reboot, Buttons und Utilities und vergleiche mit dem vollständigen Bootstrap (ungepackt und gzip).
2. **JavaScript nach Komponenten:** Bündele einmal den Sammelimport und einmal nur das Modal und vergleiche.
3. **Aktualisieren:** Installiere eine ältere Version und hebe sie mit npm an.
4. **SPA-Einbindung:** Beschreibe die Einbindung in einen React-Einstiegspunkt (Text, nicht ausgeführt).

Die ausgearbeitete Übung mit Schritten steht in `11-performance-wartbarkeit-und-integration/11.1-performance-wartbarkeit-und-integration.md`.

#### Kontrollfragen
1. Warum liefern Webserver Bootstrap-CSS komprimiert aus, und was bringt gzip hier etwa?
2. Warum bleibt der Sammelimport im Test groß, der Einzelimport aber klein?
3. Was bewirken `^5.3.0` und `~5.3.0` in `package.json`?
4. Warum ist ein Wechsel auf eine neue Hauptversion kein Routineupdate?

---

### Modul 12: Governance, Designsystem, Praxisprojekt und Roadmap
* **Priorität:** 2
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende: aus Bootstrap und eigenen Design-Tokens ein kleines Designsystem bauen.
  * Nach Abschluss dieses Moduls kann der Lernende: teamregeln als automatische Prüfungen festhalten (Klassenprüfung, Struktur, kein Inline-Stil).
  * Nach Abschluss dieses Moduls kann der Lernende: ein Praxisprojekt (Landingpage) bauen, prüfen und bei vier Breiten kontrollieren.
  * Nach Abschluss dieses Moduls kann der Lernende: eine Roadmap für Pflege und Versionswechsel aufstellen.
* **Voraussetzungen:** Module 01 bis 11, Python 3.

#### Tabelle „Lerneinheiten laut Lehrplan“
| Einheit | Inhalt | Stunden (UE) |
| :--- | :--- | :--- |
| 12.1 | Designsystem aufbauen: Tokens, Bausteine, Regeln | 1.5 |
| 12.2 | Governance: Zuständigkeiten, Review, Änderungsprotokoll | 1.25 |
| 12.3 | Maschinelle Prüfungen: Klassen, Inline-Stile, Struktur | 1.5 |
| 12.4 | Praxisprojekt Landingpage: Aufbau und Prüfung | 2 |
| 12.5 | Definition of Done und Qualitätskriterien | 0.75 |
| 12.6 | Pflege und Roadmap: Versionen, Updates, Version 6 | 1 |
| 12.7 | Abschlussprüfung und Weiterbildungspfad | 1 |

*Summe der Einheiten: 9 UE.*

#### Praxisaufgaben (Hands-on Lab)

1. **Designsystem bauen:** Lege `_tokens.scss` und `ds.scss` an und baue `ds.css`.
2. **Klassenprüfung:** Schreibe `klassencheck.py` und prüfe eine richtige und eine fehlerhafte Seite.
3. **Landingpage und Prüfstrecke:** Baue die Landingpage und lasse `npm run pruefen` laufen.
4. **Vier Breiten:** Prüfe die Landingpage bei vier Breiten auf Überlauf und Menüumschalter.
5. **Definition of Done und Roadmap:** Formuliere sechs Bedingungen und eine Pflegeplanung für zwölf Monate.

Die ausgearbeitete Übung mit Schritten steht in `12-designsystem-governance-und-praxisprojekt/12.1-designsystem-governance-und-praxisprojekt.md`.

#### Kontrollfragen
1. Warum stehen die Design-Tokens vor dem Import von Bootstrap?
2. Was meldet `klassencheck.py`, und was nicht?
3. Warum ist ein `style`-Attribut in einem Designsystem unerwünscht?
4. Was gehört in eine Definition of Done für Änderungen am Designsystem?

---
