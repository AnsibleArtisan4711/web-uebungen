# Übung Modul 09: Logging, Monitoring und Troubleshooting

| | |
|---|---|
| **Geschätzte Zeit** | 2 bis 3 Stunden (Schätzung) |
| **Umgebung** | siehe [werkzeuge-einrichten.md](../werkzeuge-einrichten.md) |

> [!WARNING]
> **Entwurf.** Nur in einer Übungsumgebung (VM oder Container) mit erfundenen Daten ausführen. Alle Webserver laufen als eigene Instanz mit Konfiguration unter `/tmp`; der Standarddienst des Systems wird nicht angefasst. Nie auf einem Produktivsystem ausführen.

## Lernziele

- Ein Apache-Logformat mit Dauer schreiben und `/health` aus dem Protokoll ausnehmen.
- Ein Nginx-Protokoll im JSON-Format schreiben und mit `jq` filtern.
- Aus einem Zugriffsprotokoll mit `awk` die häufigsten 404-Adressen und langsame Anfragen auswerten.

## Voraussetzungen

Apache, Nginx, `curl`, `jq`, `awk`. Skript Modul 09.

## Hintergrund

Protokolle beantworten drei Fragen: **Was** ist passiert (Status, Pfad), **wann** (Zeit) und **wie lange** (Dauer). Das Standardformat enthält keine Dauer; wer Langsamkeit untersuchen will, ergänzt sie (`%D` bei Apache, `$request_time` bei Nginx). Maschinenlesbare Formate wie JSON lassen sich mit `jq` filtern. `/health`-Abfragen eines Lastverteilers füllen das Protokoll und werden oft ausgenommen.

## Grundbegriffe

| Begriff | Bedeutung |
|---|---|
| **`%D`** | Dauer in Mikrosekunden (Apache) |
| **`$request_time`** | Dauer in Sekunden (Nginx) |
| **`escape=json`** | macht Nginx-Protokollwerte JSON-tauglich |
| **`SetEnvIf`** | setzt eine Umgebungsvariable je Anfrage, zum Beispiel `nolog` |

## Material

Arbeitsordner `/tmp/ws09`.

## Aufgabe

### Aufgabe 1: Apache-LogFormat (Skript Aufgabe 6)

Dauer protokollieren, `/health` auslassen.

### Aufgabe 2: JSON-Protokoll (Skript Aufgabe 7)

Nginx-Protokoll als JSON und `jq`-Filter für Status 500 und höher.

### Aufgabe 3: Auswertung mit `awk` (Skript Aufgabe 8)

Zehn häufigste Adressen mit 404; Anzahl Anfragen über einer Sekunde.

## Schritt für Schritt

*Erstellt am 18.12.2026. Befehle im Container (Ubuntu 24.04, Apache 2.4.58, Nginx 1.24.0, Python 3, OpenSSL, curl) mit eigenen Instanzen unter /tmp ausgeführt; Ausgaben stammen aus diesem Lauf. Ausgeführt wurden 5 Codeblöcke dieser Übung, alle mit dem erwarteten Rückgabewert.*

### Vorbereitung

```bash
mkdir -p /tmp/ws09/{htdocs,logs,run} && echo ok > /tmp/ws09/htdocs/index.html && echo angelegt
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
angelegt
```

### Aufgabe 1: Apache-LogFormat

```bash
cat > /tmp/ws09/httpd.conf <<'EOF'
ServerRoot "/usr/lib/apache2"
DefaultRuntimeDir "/tmp/ws09/run"
PidFile "/tmp/ws09/run/httpd.pid"
Listen 127.0.0.1:8070
ServerName localhost
LoadModule mpm_event_module modules/mod_mpm_event.so
LoadModule authz_core_module modules/mod_authz_core.so
LoadModule authz_host_module modules/mod_authz_host.so
LoadModule mime_module modules/mod_mime.so
LoadModule dir_module modules/mod_dir.so
LoadModule setenvif_module modules/mod_setenvif.so
User www-data
Group www-data
ErrorLog "/tmp/ws09/logs/error.log"
TypesConfig "/etc/mime.types"
LogFormat "%h %l %u %t \"%r\" %>s %b \"%{Referer}i\" \"%{User-Agent}i\" %D" combined_t
SetEnvIf Request_URI "^/health$" nolog
CustomLog "/tmp/ws09/logs/access.log" combined_t env=!nolog
DocumentRoot "/tmp/ws09/htdocs"
<Directory "/tmp/ws09/htdocs">
    Require all granted
</Directory>
EOF
apache2 -f /tmp/ws09/httpd.conf -t && apache2 -f /tmp/ws09/httpd.conf -k start; sleep 1
curl -s -o /dev/null http://127.0.0.1:8070/health
curl -s -o /dev/null http://127.0.0.1:8070/index.html
curl -s -o /dev/null http://127.0.0.1:8070/gibtsnicht
cat /tmp/ws09/logs/access.log | cut -c1-120
apache2 -f /tmp/ws09/httpd.conf -k stop
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
Syntax OK
127.0.0.1 - - [18/Dec/2026:09:05:20 +0100] "GET /index.html HTTP/1.1" 200 3 "-" "curl/8.5.0" 131
127.0.0.1 - - [18/Dec/2026:09:05:20 +0100] "GET /gibtsnicht HTTP/1.1" 404 196 "-" "curl/8.5.0" 166
```

### Aufgabe 2: JSON-Protokoll

```bash
cat > /tmp/ws09/ng.conf <<'EOF'
daemon on;
pid /tmp/ws09/ng.pid;
error_log /tmp/ws09/logs/ng.error.log;
events {}
http {
    log_format json escape=json
      '{"zeit":"$time_iso8601","ip":"$remote_addr","pfad":"$uri",'
      '"status":$status,"rt":"$request_time"}';
    access_log /tmp/ws09/logs/access.json json;
    server {
        listen 8071;
        location /ok  { return 200 "ok\n"; }
        location /err { return 502 "fehler\n"; }
    }
}
EOF
nginx -t -c /tmp/ws09/ng.conf 2>&1 | tail -n 1 && nginx -c /tmp/ws09/ng.conf; sleep 1
for p in ok ok err ok err; do curl -s -o /dev/null http://127.0.0.1:8071/$p; done
kill $(cat /tmp/ws09/ng.pid); sleep 1
cat /tmp/ws09/logs/access.json | head -n 2
echo '--- Status >= 500:'; jq -c 'select(.status >= 500)' /tmp/ws09/logs/access.json
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
nginx: configuration file /tmp/ws09/ng.conf test is successful
{"zeit":"2026-12-18T09:05:21+01:00","ip":"127.0.0.1","pfad":"/ok","status":200,"rt":"0.000"}
{"zeit":"2026-12-18T09:05:21+01:00","ip":"127.0.0.1","pfad":"/ok","status":200,"rt":"0.000"}
--- Status >= 500:
{"zeit":"2026-12-18T09:05:21+01:00","ip":"127.0.0.1","pfad":"/err","status":502,"rt":"0.000"}
{"zeit":"2026-12-18T09:05:21+01:00","ip":"127.0.0.1","pfad":"/err","status":502,"rt":"0.000"}
```

### Aufgabe 3: Auswertung mit `awk`

Als Beispiel dient eine erfundene Datei im Format `Adresse - - [Zeit] "Anfrage" Status Bytes rt=Sekunden`; das Statusfeld ist das neunte, die Dauer steht in `rt=`.

```bash
cat > /tmp/ws09/access.log <<'EOF'
10.0.0.1 - - [18/Dec/2026:02:10:01 +0000] "GET /a HTTP/1.1" 404 10 rt=0.010
10.0.0.1 - - [18/Dec/2026:02:10:02 +0000] "GET /b HTTP/1.1" 404 10 rt=0.020
10.0.0.2 - - [18/Dec/2026:02:10:03 +0000] "GET /c HTTP/1.1" 404 10 rt=1.500
10.0.0.3 - - [18/Dec/2026:02:10:04 +0000] "GET /d HTTP/1.1" 200 99 rt=2.300
10.0.0.1 - - [18/Dec/2026:02:10:05 +0000] "GET /e HTTP/1.1" 200 99 rt=0.050
EOF
cd /tmp/ws09
echo '--- häufigste Adressen mit 404:'
awk '$9==404{print $1}' access.log | sort | uniq -c | sort -rn | head -10
echo '--- Anfragen über 1 Sekunde:'
awk '{split($NF,a,"="); if (a[2] > 1) n++} END{print n+0}' access.log
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
--- häufigste Adressen mit 404:
      2 10.0.0.1
      1 10.0.0.2
--- Anfragen über 1 Sekunde:
2
```

### Aufräumen

```bash
pkill -x nginx; pkill -x apache2; rm -rf /tmp/ws09 && echo entfernt
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
entfernt
```

## Hinweise

- `%D` liefert Mikrosekunden, `$request_time` Sekunden; die Einheiten nicht vermischen.
- Die Beispieldatei in Aufgabe 3 ist erfunden; bei einem echten Format ändern sich die Feldnummern.
- Wird eine Nginx-Protokolldatei umbenannt, schreibt Nginx weiter in die alte Datei, bis es das Protokoll neu öffnet (`nginx -s reopen`).

## Kontrollfragen

1. Warum fehlt `/health` im Protokoll?
2. Wozu dient `escape=json`?
3. Was bedeutet `n+0` in der `awk`-Zeile?
4. Wie öffnest du nach einer Rotation das Protokoll neu?

## Musterlösung

<details>
<summary>Musterlösung anzeigen</summary>

**Aufgabe 1:** Im Protokoll stehen `/index.html` und `/gibtsnicht` mit Dauer am Zeilenende, `/health` fehlt.

**Aufgabe 2:** Fünf JSON-Zeilen; der Filter zeigt die zwei mit Status 502.

**Aufgabe 3:** `10.0.0.1` zweimal, `10.0.0.2` einmal; zwei Anfragen über einer Sekunde.

**Kontrollfragen:** (1) `SetEnvIf` setzt `nolog`, `CustomLog … env=!nolog` überspringt sie. (2) Es sorgt für gültiges JSON. (3) Es gibt 0 statt einer leeren Ausgabe. (4) `nginx -s reopen` oder ein Signal USR1.

</details>

## Erweiterungen

- Schreibe für Nginx dasselbe Format mit `$upstream_response_time` und vergleiche `rt` und `urt`.
- Zähle mit `awk` die Anfragen je Minute.

## Quellen

- Skript: [skript.md](skript.md), Kapitel zu Modul 09, Übungsaufgaben und Lösungen.
- Handbuchseiten (`man`) der verwendeten Werkzeuge auf dem Übungssystem.
