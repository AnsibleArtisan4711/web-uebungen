# Werkzeuge einrichten (Bootstrap)

*Erstellt am 18.12.2026. Die Übungen wurden im Cloud-Container ausgeführt (Ubuntu 24.04, Node.js 22.23.5, npm 10.9.9, Dart Sass 1.109, Bootstrap 5.3.9, Google Chrome for Testing 158).*

## Was du brauchst

| Was | Wofür |
|---|---|
| Linux (Ubuntu 24.04 in VM oder WSL) | alle Übungen mit Kommandozeile |
| Node.js und npm | Pakete installieren, Sass übersetzen, `esbuild` (Modul 11) |
| Chrome oder Chromium, Befehl `google-chrome` | Messskript `messen.sh` (Seite ohne Fenster öffnen) |
| Python 3 | Prüfskripte (Module 05, 06, 07, 09, 12) |
| ein Editor | Dateien ansehen und ändern |
| Zugriff auf die npm-Registry | `npm install` |

Unter Windows ohne Linux liest du die Messwerte in den Entwicklertools (F12): „Elemente“ und „Berechnet“ für Maße und Farben, die Geräteleiste für die Fensterbreite. Die Übungen nennen diesen Weg als „Oberfläche“; er wurde im Container nicht ausgeführt.

## Pakete je Übung

Jede Übung legt ihren eigenen Ordner `~/bs-NN` an und installiert `bootstrap@5.3.9`, `@popperjs/core@2` und `sass@1`. Modul 11 ergänzt `esbuild`. Die Hauptversion von Sass ist festgelegt, weil Sass 2 Bootstrap 5.3.9 im Test nicht übersetzen konnte (Modul 02).

## Regeln

Alle Seiten werden lokal aus Dateien geöffnet, es läuft kein Server. Beispieltexte sind erfunden. Das CDN wird nicht benutzt. Nichts wird außerhalb von `~/bs-NN` und `/tmp` geschrieben.

## Aufräumen

Jede Übung endet mit einem Schritt „Aufräumen“, der ihren Ordner entfernt. Der npm-Cache bleibt bestehen; du kannst ihn mit `npm cache clean --force` leeren.
