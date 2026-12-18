# Anmerkungen zum Lehrplan Bootstrap (F08)

Beim Neuschreiben des Lehrplans und beim Testen aufgefallene Punkte. Die Excel-Vorlage „Lehrplan - Bootstrap.xlsx“ wurde **ersetzt**; die Gründe stehen hier.

| Nr. | Modul | Befund | Vorschlag |
|---|---|---|---|
| 1 | alle | **Wiederholter Text:** In der Excel-Vorlage tragen alle 12 Module und alle Einheiten dieselben zwei Absätze unter „Inhalte & Details“ („Bootstrap als professionelles CSS- und UI-Framework fachlich einordnen …“). Es gibt keine Unterscheidung nach Modulthema, keine Praxisaufgaben und keine Kontrollfragen. | Lehrplan neu geschrieben (`lehrplan.md`) mit eigenen Lerneinheiten, Praxisaufgaben und Kontrollfragen je Modul. |
| 2 | alle | **Umfang:** Die Vorlage nennt 115 Stunden (Modul 1: 8, Module 2 bis 9: je 10, 10 bis 12: je 9) bei einem Prompt mit „100 bis 120 UE“; Stunden und Unterrichtseinheiten sind dort vermischt. | Neu: 110 UE zu 45 Minuten (82,5 Stunden), Summe der Einheiten je Modul gleich der Modulangabe. |
| 3 | 05 | **Lücke:** Typografie, Farben, Tabellen und Bilder kommen in der Vorlage nicht vor. | Neues Modul 05; Module 05 bis 08 der Vorlage rücken auf 06 bis 09. |
| 4 | 10 bis 12 | **Reihenfolge:** Die Vorlage setzt Performance (10), Governance (11) und Praxislabs (12) getrennt. Governance und Praxisprojekt sind zu einem Modul zusammengefasst, weil das Praxisprojekt die Prüfstrecke der Governance nutzt. | Module 11 (Performance und Integration) und 12 (Designsystem, Governance, Praxisprojekt, Roadmap). |
| 5 | alle | **Troubleshooting:** Der Prompt nennt „Troubleshooting und Diagnosewerkzeuge“ als Kernthema, die Vorlage hat dafür nur eine Einheit je Modul mit gleichem Text. | In jedem Modul eine Einheit „Typische Fehlerbilder“ und, wo möglich, ein echtes Fehlerbild in der Übung (Sass 2, Popper fehlt, Reihenfolge der Variablen, fehlendes Label, Überlauf). |
| 6 | alle | **Labor:** Der Prompt verlangt einen privaten Hyper-V-Switch. Für Bootstrap gibt es nichts zu vernetzen; alle Seiten laufen lokal. | Im Lehrplan als nicht erforderlich gekennzeichnet. |
| 7 | 02 | **Sass-Version:** `npm install sass` installiert zurzeit Sass 2.1.0; damit scheitert das Übersetzen von Bootstrap 5.3.9 im Test. | Hauptversion festlegen (`sass@1`); vor jedem Wechsel Bootstrap-Dokumentation prüfen. |
| 8 | 10 | **Sass-Warnungen:** Bootstrap 5.3.9 löst bei Dart Sass 1.109 Ausmusterungswarnungen aus (`@import`, `if()`, globale Funktionen). Im Test 20 Warnungen. | Schalter `--quiet-deps` und `--silence-deprecation=import` und in eigenen Dateien `@use "sass:map"`. |
| 9 | 09 | **Messgrenze:** Chrome ohne Fenster liefert im Test keine Fenster unter 500 Pixel Breite. | Schmalere Breiten in der Geräteleiste der Entwicklertools prüfen. |
| 10 | alle | **Version 6:** `npm` kennt `6.0.0-alpha.2` als `next`. Der Lehrplan ist für 5.3.9 geschrieben. | Nach Erscheinen einer stabilen Version 6 prüfen, welche Module sich ändern (Modul 12, Roadmap). |
| 11 | alle | **Fachliche Durchsicht:** Die Texte wurden nicht von einer Fachperson durchgesehen; Aussagen zu Bootstrap-Verhalten sind durch Läufe belegt, Aussagen zu Einsatzszenarien und Alternativen (Modul 01, 11) sind allgemeines Fachwissen. | Durchsicht durch eine Fachperson. |
