# Werkzeuge einrichten (Webserver)

*Erstellt am 18.12.2026. Die Übungen wurden im Cloud-Container ausgeführt (Ubuntu 24.04, Apache 2.4.58, Nginx 1.24.0).*

## Was du brauchst

| Was | Wofür |
|---|---|
| Ubuntu 24.04 (VM oder WSL) | alle Übungen |
| `apache2` und `nginx` (Paketquellen von Ubuntu) | Module 01 bis 14 |
| `curl`, `openssl`, `jq`, `python3`, `logrotate` | Tests, Zertifikate, Protokollauswertung, Backend-Beispiele |
| optional: `apache2-utils` (`ab`) | Lasttests in Modul 11 (im Kurs nicht ausgeführt) |

## Regeln

Jede Übung startet **eigene Instanzen** mit eigenen Konfigurationsdateien unter `/tmp/wsNN` und hohen Ports (8070 bis 8095). Die Dienste des Systems (`systemctl`) werden nicht angefasst. Zertifikate sind selbst ausgestellt und nur zum Üben bestimmt. Kein Eintrag in Produktivsystemen.

## Aufräumen

Jede Übung endet mit einem Schritt „Aufräumen“, der die Prozesse beendet und den Ordner unter `/tmp` entfernt.
