# Übung Modul 01: Apache HTTP Server Grundlagen und Architektur

| | |
|---|---|
| **Geschätzte Zeit** | 2 bis 3 Stunden (Schätzung) |
| **Umgebung** | siehe [werkzeuge-einrichten.md](../werkzeuge-einrichten.md) |

> [!WARNING]
> **Entwurf.** Nur in einer Übungsumgebung (VM oder Container) mit erfundenen Daten ausführen. Alle Webserver laufen als eigene Instanz mit Konfiguration unter `/tmp`; der Standarddienst des Systems wird nicht angefasst. Nie auf einem Produktivsystem ausführen.

## Lernziele

- Eine minimale Apache-Instanz mit eigener Konfiguration starten und mit `curl` prüfen.
- Einen Reverse-Proxy-Ausschnitt für Apache schreiben und die Syntax prüfen.
- Eine vollständige Nginx-Konfiguration mit Standardserver und lokaler Statusseite schreiben, ohne den Dienst zu starten.
- Aus einer laufenden Apache-Konfiguration ein Inventar erzeugen.

## Voraussetzungen

Apache 2.4 und Nginx als Pakete installiert (die Dienste müssen nicht laufen), `curl`. Skript Modul 01.

## Hintergrund

Ein **Webserver** nimmt HTTP-Anfragen entgegen und liefert Antworten. Apache arbeitet modular: Welche Funktionen er hat, bestimmen die geladenen Module, und genau ein **MPM** (Multi-Processing Module) legt fest, wie er Anfragen auf Prozesse und Threads verteilt. Nginx arbeitet ereignisgesteuert mit wenigen Arbeitsprozessen. Beide lassen sich mit einer eigenen Konfigurationsdatei und eigenen Pfaden starten, ohne den Systemdienst zu verändern; so übst du gefahrlos. Die Syntaxprüfung (`-t`) gehört vor jede Änderung.

## Grundbegriffe

| Begriff | Bedeutung |
|---|---|
| **MPM** | Modul, das die Verarbeitung von Anfragen auf Prozesse und Threads verteilt (`event`, `worker`, `prefork`) |
| **`ServerRoot`** | Basisverzeichnis, relativ zu dem Apache Modulpfade auflöst |
| **Reverse Proxy** | nimmt Anfragen für ein Backend entgegen und leitet sie weiter |
| **`default_server`** | Nginx-Server, der Anfragen ohne passenden Namen beantwortet |
| **`-t`** | prüft nur die Syntax der Konfiguration, ohne zu starten |

## Material

Arbeitsordner `/tmp/ws01`, den die Vorbereitung anlegt.

## Aufgabe

### Aufgabe 1: Minimale Instanz

Starte eine Apache-Instanz auf Port 8080 nur für Loopback und rufe die Seite ab.

### Aufgabe 2: Reverse-Proxy-Ausschnitt (Skript Aufgabe 7)

Schreibe die Direktiven, die `/app/` an `127.0.0.1:3000` weiterleiten, und prüfe die Syntax.

### Aufgabe 3: Nginx-Konfiguration (Skript Aufgabe 8)

Schreibe die vollständige `nginx.conf` mit Standardserver, Server für `www.beispiel.test` und lokaler Statusseite und prüfe sie, ohne zu starten.

### Aufgabe 4: Inventar

Erzeuge mit einem Skript ein Textinventar der Instanz aus Aufgabe 1.

## Schritt für Schritt

*Erstellt am 18.12.2026. Befehle im Container (Ubuntu 24.04, Apache 2.4.58, Nginx 1.24.0, Python 3, OpenSSL, curl) mit eigenen Instanzen unter /tmp ausgeführt; Ausgaben stammen aus diesem Lauf. Ausgeführt wurden 9 Codeblöcke dieser Übung, alle mit dem erwarteten Rückgabewert.*

### Vorbereitung

Lege den Arbeitsordner an. Alle Pfade dieser Übung liegen unter `/tmp/ws01`.

```bash
mkdir -p /tmp/ws01/{htdocs,logs,run,nginx} && cd /tmp/ws01 && echo '<h1>Hallo vom Apache</h1>' > htdocs/index.html && echo angelegt
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
angelegt
```

### Aufgabe 1: Minimale Instanz

Speichere die Konfiguration als `/tmp/ws01/httpd.conf` (`ServerRoot` und die `LoadModule`-Zeilen stehen auf Debian und Ubuntu so; auf anderen Systemen unterscheiden sich die Pfade). Der Pfad hinter `-f` muss **absolut** sein.

```bash
cat > /tmp/ws01/httpd.conf <<'EOF'
ServerRoot "/usr/lib/apache2"
DefaultRuntimeDir "/tmp/ws01/run"
PidFile "/tmp/ws01/run/httpd.pid"
Listen 127.0.0.1:8080
ServerName localhost
LoadModule mpm_event_module modules/mod_mpm_event.so
LoadModule authz_core_module modules/mod_authz_core.so
LoadModule authz_host_module modules/mod_authz_host.so
LoadModule mime_module modules/mod_mime.so
LoadModule dir_module modules/mod_dir.so
User www-data
Group www-data
ErrorLog "/tmp/ws01/logs/error.log"
TypesConfig "/etc/mime.types"
DocumentRoot "/tmp/ws01/htdocs"
<Directory "/tmp/ws01/htdocs">
    Require all granted
</Directory>
EOF
apache2 -f /tmp/ws01/httpd.conf -t
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
Syntax OK
```

Starte die Instanz, rufe die Seite ab und stoppe sie wieder.

```bash
apache2 -f /tmp/ws01/httpd.conf -k start; sleep 1
curl -si http://127.0.0.1:8080/ | head -n 8
apache2 -f /tmp/ws01/httpd.conf -k stop; sleep 1
curl -s -o /dev/null -w 'nach dem Stoppen: %{http_code}\n' http://127.0.0.1:8080/ || true
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
HTTP/1.1 200 OK
Date: Fri, 18 Dec 2026 08:04:47 GMT
Server: Apache/2.4.58 (Ubuntu)
Last-Modified: Fri, 18 Dec 2026 08:04:46 GMT
ETag: "1a-662e3f6201d95"
Accept-Ranges: bytes
Content-Length: 26
Content-Type: text/html
nach dem Stoppen: 000
```

### Aufgabe 2: Reverse-Proxy-Ausschnitt

Ergänze zwei Module und die drei Proxy-Direktiven. `ProxyRequests Off` schaltet den Forward-Proxy ab, `ProxyPassReverse` übersetzt Weiterleitungen des Backends zurück. Auf beiden Seiten steht der Schrägstrich am Ende.

```bash
cat > /tmp/ws01/proxy.conf <<'EOF'
ServerRoot "/usr/lib/apache2"
DefaultRuntimeDir "/tmp/ws01/run"
PidFile "/tmp/ws01/run/httpd.pid"
Listen 127.0.0.1:8081
ServerName localhost
LoadModule mpm_event_module modules/mod_mpm_event.so
LoadModule authz_core_module modules/mod_authz_core.so
LoadModule authz_host_module modules/mod_authz_host.so
LoadModule mime_module modules/mod_mime.so
LoadModule dir_module modules/mod_dir.so
LoadModule proxy_module      modules/mod_proxy.so
LoadModule proxy_http_module modules/mod_proxy_http.so
User www-data
Group www-data
ErrorLog "/tmp/ws01/logs/error.log"
TypesConfig "/etc/mime.types"
ProxyRequests Off
ProxyPass        "/app/" "http://127.0.0.1:3000/"
ProxyPassReverse "/app/" "http://127.0.0.1:3000/"
EOF
apache2 -f /tmp/ws01/proxy.conf -t
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
Syntax OK
```

Zur Kontrolle lässt du dir die geladenen Proxy-Module anzeigen.

```bash
apache2 -f /tmp/ws01/proxy.conf -M 2>&1 | grep -i proxy
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
 proxy_module (shared)
 proxy_http_module (shared)
```

### Aufgabe 3: Nginx-Konfiguration prüfen

Die Konfiguration verwendet Pfade unter `/tmp`, damit sie ohne Rechte geprüft werden kann. `nginx -t -c` testet nur die Syntax. Das Dokumentenverzeichnis `/srv/www` muss für den Test nicht existieren.

```bash
cat > /tmp/ws01/nginx/nginx.conf <<'EOF'
worker_processes auto;
pid /tmp/ws01/nginx/nginx.pid;
error_log /tmp/ws01/nginx/error.log;
events { worker_connections 1024; }

http {
    include /etc/nginx/mime.types;
    access_log /tmp/ws01/nginx/access.log;

    server {                       # Standardserver: unbekannte Hosts
        listen 8080 default_server;
        server_name _;
        return 444;
    }
    server {
        listen 8080;
        server_name www.beispiel.test;
        root /srv/www;
        location / { index index.html; }
    }
    server {                       # Status nur lokal
        listen 127.0.0.1:8081;
        location /status { stub_status; allow 127.0.0.1; deny all; }
    }
}
EOF
nginx -t -c /tmp/ws01/nginx/nginx.conf
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
nginx: the configuration file /tmp/ws01/nginx/nginx.conf syntax is ok
nginx: configuration file /tmp/ws01/nginx/nginx.conf test is successful
```

### Aufgabe 4: Inventar

Speichere das Skript und lasse es über die Instanz aus Aufgabe 1 laufen.

```bash
cat > /tmp/ws01/httpd-inventar.sh <<'EOF'
#!/bin/bash
# httpd-inventar.sh -- Bestandsaufnahme einer Apache-Instanz
set -eu
CONF="${1:?Aufruf: $0 /pfad/zur/httpd.conf}"
BIN="${HTTPD_BIN:-apache2}"

echo "# Inventar vom $(date +%F)"
echo "## Version";                "$BIN" -f "$CONF" -v | head -n 1
echo "## Module und MPM";         "$BIN" -f "$CONF" -M 2>&1
echo "## Virtual Hosts";          "$BIN" -f "$CONF" -S 2>&1
echo "## Konfigurationsdateien";  "$BIN" -f "$CONF" -t -D DUMP_INCLUDES 2>&1
EOF
chmod +x /tmp/ws01/httpd-inventar.sh
/tmp/ws01/httpd-inventar.sh /tmp/ws01/httpd.conf | head -n 24
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
# Inventar vom 2026-12-18
## Version
Server version: Apache/2.4.58 (Ubuntu)
## Module und MPM
Loaded Modules:
 core_module (static)
 so_module (static)
 watchdog_module (static)
 http_module (static)
 log_config_module (static)
 logio_module (static)
 version_module (static)
 unixd_module (static)
 mpm_event_module (shared)
 authz_core_module (shared)
 authz_host_module (shared)
 mime_module (shared)
 dir_module (shared)
## Virtual Hosts
VirtualHost configuration:
ServerRoot: "/usr/lib/apache2"
Main DocumentRoot: "/tmp/ws01/htdocs"
Main ErrorLog: "/tmp/ws01/logs/error.log"
Mutex default: dir="/tmp/ws01/run/" mechanism=default 
```

Ohne Parameter bricht das Skript mit der Hilfemeldung ab (Rückgabewert 1).

```bash
/tmp/ws01/httpd-inventar.sh; echo "Rückgabewert: $?"
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
/tmp/ws01/httpd-inventar.sh: line 4: 1: Aufruf: /tmp/ws01/httpd-inventar.sh /pfad/zur/httpd.conf
Rückgabewert: 1
```

### Aufräumen

```bash
rm -rf /tmp/ws01 && echo entfernt
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
entfernt
```

## Hinweise

- Der Pfad hinter `apache2 -f` muss absolut sein, sonst sucht Apache die Datei unter dem Standard-`ServerRoot`.
- Auf RHEL heißt das Programm `httpd`, und die Module liegen in `/usr/lib64/httpd/modules`; setze dort `ServerRoot` entsprechend (in dieser Übung nicht ausgeführt).
- `nginx -t` prüft nur die Syntax, nicht ob Verzeichnisse wie `/srv/www` existieren oder Ports frei sind.

## Kontrollfragen

1. Warum muss der Pfad hinter `-f` absolut sein?
2. Was bewirkt `ProxyRequests Off`, und was `ProxyPassReverse`?
3. Was passiert mit einer Anfrage mit unbekanntem `Host`-Header, wenn ein `default_server` mit `return 444` existiert?
4. Wozu dient `-t`, und was prüft es nicht?

## Musterlösung

<details>
<summary>Musterlösung anzeigen</summary>

**Aufgabe 1:** Die Ausgabe zeigt `HTTP/1.1 200 OK` und die Seite; nach dem Stoppen antwortet nichts mehr (`000`).

**Aufgabe 2:** `Syntax OK`; `proxy_module` und `proxy_http_module` stehen in der Modulliste.

**Aufgabe 3:** `syntax is ok` und `test is successful`.

**Aufgabe 4:** Das Inventar nennt Version, MPM `mpm_event_module` und die Konfigurationsdatei.

**Kontrollfragen:** (1) Ein relativer Pfad wird gegen den Standard-`ServerRoot` aufgelöst. (2) Er schaltet den Forward-Proxy ab; die Reverse-Variante übersetzt Weiterleitungen des Backends zurück. (3) Der Server schließt die Verbindung ohne Antwort. (4) Es prüft die Syntax, nicht die Erreichbarkeit von Ports oder Verzeichnissen.

</details>

## Erweiterungen

- Starte den Proxy aus Aufgabe 2 wirklich und lasse `python3 -m http.server 3000` als Backend laufen; rufe `/app/` ab.
- Ergänze die Nginx-Konfiguration um ein Zugriffsprotokoll mit eigenem Format.

## Quellen

- Skript: [skript.md](skript.md), Kapitel zu Modul 01, Übungsaufgaben und Lösungen.
- Handbuchseiten (`man`) der verwendeten Werkzeuge auf dem Übungssystem.
