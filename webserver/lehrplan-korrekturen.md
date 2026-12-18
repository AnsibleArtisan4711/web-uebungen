# Anmerkungen zum Lehrplan Webserver

Beim Ausarbeiten und Testen aufgefallene Punkte. Der Lehrplan selbst wurde **nicht** verändert.

| Nr. | Modul | Befund | Vorschlag |
|---|---|---|---|
| 1 | alle | **Ausführung:** Alle Beispiele laufen als eigene Instanzen; die Dienste des Systems (`systemctl`) wurden nicht verwendet. | In der VM mit den Systemdiensten wiederholen. |
| 2 | 04 | **Apache unter Ubuntu:** `log_config` und `unixd` sind eingebaut (kein `LoadModule`); `ScriptAlias` braucht `mod_alias`. | Im Skript erwähnen. |
| 3 | 02 | **Verzeichnisliste:** Ohne `mod_autoindex` antwortet ein Verzeichnis ohne Startseite mit 404, nicht mit 403. | Im Skript erwähnen. |
| 4 | 10 | **Ratenbegrenzung testen:** `return` läuft in Nginx vor `limit_req`; ein Test mit `return 200` begrenzt nie. | Test mit ausgelieferter Datei beschreiben. |
| 5 | 12 | **Werkzeuge:** `yamllint`, `envsubst` und Docker sind nicht überall vorhanden. | Voraussetzungen im Lehrplan nennen. |
| 6 | 14 | **Zuordnung:** Die Praxisaufgaben (`logrotate`, Sicherung, `.htaccess`) passen nur zum Teil zum Titel „Kosten, Governance, Backup und BCDR“. | Titel oder Aufgaben angleichen. |
