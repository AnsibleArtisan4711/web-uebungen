# Befehle und Aussagen, die nicht bestätigt sind

Prüfliste für den ersten Durchlauf in einer eigenen VM: Befund und Datum eintragen, danach den Hinweis in der Übung entfernen. Legende: **L** = im Labor (Container) ausgeführt; **–** = nicht ausgeführt.

| Modul | Befehl oder Aussage | Status | Nächster Schritt |
|---|---|---|---|
| alle | Aufbau der Übungs-VM | – | laut `werkzeuge-einrichten.md` aufbauen |
| 01 | Apache-Instanz, `-t`, Nginx `-t`, Inventarskript | L | in der VM wiederholen |
| 02 | zweite Apache-Instanz, Nginx `sites-enabled`, `namei -l`; **systemd-Drop-in** | L; systemd – | Drop-in in der VM prüfen |
| 03 | Virtual Hosts, `nginx-laden.sh`, Servernamen | L | wiederholen |
| 04 | CGI mit Event-MPM, Filter, `mpm-bericht.sh` | L | wiederholen |
| 05 | `root` und `alias`, gzip, Cache-Control | L | wiederholen |
| 06 | eigene CA, TLS 1.2/1.3, HTTP/2, Schlüsselfehler | L; Zertifikate von öffentlichen Stellen – | in der VM mit einer Test-CA prüfen |
| 07 | Apache- und Nginx-Proxy, Pfadumschreibung; echte WebSocket-Verbindung | L; WebSocket-Umschaltung – | mit echtem Backend prüfen |
| 08 | Gewichte, `least_conn`, Reserve, Canary, Umschalten per `reload` | L | wiederholen |
| 09 | Apache-LogFormat, Nginx-JSON-Protokoll, `awk` | L | wiederholen |
| 10 | `satisfy any`, Ratenbegrenzung, Backend-TLS-Prüfung | L | wiederholen |
| 11 | Keep-Alive, Microcache; Lasttest mit `ab` | L; `ab` – | Lasttest in der VM ausführen |
| 12 | Prüfskript, Pipeline; `yamllint`, `envsubst`, Docker, Beobachtungsschleife | L; übrige – | Werkzeuge installieren und prüfen |
| 13 | Modulvergleich, Prüftabelle; Rollback-Plan | L; Plan – | Plan im Staging proben |
| 14 | `logrotate`, Sicherungsprüfung, `.htaccess` nach Nginx | L | wiederholen |

**Nachtrag 18.12.2026:** Ausgeführt wurde im Container mit eigenen Instanzen unter `/tmp`. Nicht ausgeführt: systemd, Docker, `yamllint`, `envsubst`, `ab`, öffentliche Zertifizierungsstellen, echte WebSocket-Verbindungen, Produktivschritte.
