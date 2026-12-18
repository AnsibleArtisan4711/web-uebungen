# Übung Modul 07: Reverse Proxy, Load Balancing und Backend-Integration

| | |
|---|---|
| **Geschätzte Zeit** | 3 Stunden (Schätzung) |
| **Umgebung** | siehe [werkzeuge-einrichten.md](../werkzeuge-einrichten.md) |

> [!WARNING]
> **Entwurf.** Nur in einer Übungsumgebung (VM oder Container) mit erfundenen Daten ausführen. Alle Webserver laufen als eigene Instanz mit Konfiguration unter `/tmp`; der Standarddienst des Systems wird nicht angefasst. Nie auf einem Produktivsystem ausführen.

## Lernziele

- Einen Apache-Reverse-Proxy mit Pfadabbildung, Ausnahme für lokale Dateien und `X-Forwarded-Proto` bauen.
- Eine Nginx-Konfiguration für WebSocket-Durchleitung schreiben und die weitergereichten Header prüfen.
- Die Pfadumschreibung bei `proxy_pass` mit und ohne Schrägstrich unterscheiden.

## Voraussetzungen

Apache, Nginx, Python 3, `curl`. Skript Modul 07.

## Hintergrund

Ein **Reverse Proxy** nimmt Anfragen im Auftrag eines Backends entgegen. Dabei muss er drei Dinge richtig machen: den **Pfad** abbilden, **Weiterleitungen** des Backends zurückübersetzen und dem Backend **Angaben zum Original** mitgeben (zum Beispiel, dass der Besucher HTTPS nutzt). Für die Übung liefert ein kleines Python-Programm als Backend und gibt die Header zurück, die es empfangen hat.

## Grundbegriffe

| Begriff | Bedeutung |
|---|---|
| **`ProxyPass`** | bildet einen URL-Pfad auf ein Backend ab |
| **`ProxyPassReverse`** | übersetzt Weiterleitungen des Backends zurück |
| **`proxy_pass`** | Nginx-Direktive für das Backend |
| **Upgrade** | Header, mit dem ein Client auf WebSocket wechseln will |

## Material

Arbeitsordner `/tmp/ws07`; ein Backend auf `127.0.0.1:9001`.

## Aufgabe

### Aufgabe 1: Apache-Proxy (Skript Aufgabe 6)

`/app/` an `127.0.0.1:9001`, `/app/assets/` lokal ausliefern, `X-Forwarded-Proto: https` setzen.

### Aufgabe 2: Nginx-WebSocket (Skript Aufgabe 7)

`/ws/` mit `Upgrade`-Headern und Timeout von einer Stunde.

### Aufgabe 3: Pfad mit und ohne Schrägstrich (Skript Aufgabe 2)

Das Backend sieht `/api/users` oder `/users`; nachweisen.

## Schritt für Schritt

*Erstellt am 18.12.2026. Befehle im Container (Ubuntu 24.04, Apache 2.4.58, Nginx 1.24.0, Python 3, OpenSSL, curl) mit eigenen Instanzen unter /tmp ausgeführt; Ausgaben stammen aus diesem Lauf. Ausgeführt wurden 5 Codeblöcke dieser Übung, alle mit dem erwarteten Rückgabewert.*

### Vorbereitung

Das Backend ist ein kurzes Python-Programm, das seinen Namen, den Pfad und einige Header zurückgibt.

```bash
mkdir -p /tmp/ws07/{logs,run,assets} && echo 'lokale Datei' > /tmp/ws07/assets/a.txt
cat > /tmp/ws07/backend.py <<'EOF'
import sys
from http.server import BaseHTTPRequestHandler, HTTPServer
name = sys.argv[2]
class H(BaseHTTPRequestHandler):
    def do_GET(self):
        zeilen = [name, 'Pfad: ' + self.path]
        for k in ('X-Forwarded-Proto', 'Upgrade', 'Connection', 'X-Real-IP'):
            if self.headers.get(k): zeilen.append(k + ': ' + self.headers[k])
        b = ('\n'.join(zeilen) + '\n').encode()
        self.send_response(200); self.send_header('Content-Length', str(len(b))); self.end_headers(); self.wfile.write(b)
    def log_message(self, *a): pass
HTTPServer(('127.0.0.1', int(sys.argv[1])), H).serve_forever()
EOF
nohup python3 /tmp/ws07/backend.py 9001 backend > /dev/null 2>&1 &
sleep 1; curl -s http://127.0.0.1:9001/test
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
backend
Pfad: /test
```

### Aufgabe 1: Apache-Proxy

Die Ausnahme für `/app/assets/` steht vor der allgemeinen Regel, sonst würde sie nie greifen. Lokal ausgeliefert wird mit `Alias`.

```bash
cat > /tmp/ws07/httpd.conf <<'EOF'
ServerRoot "/usr/lib/apache2"
DefaultRuntimeDir "/tmp/ws07/run"
PidFile "/tmp/ws07/run/httpd.pid"
Listen 127.0.0.1:8070
ServerName localhost
LoadModule mpm_event_module modules/mod_mpm_event.so
LoadModule authz_core_module modules/mod_authz_core.so
LoadModule authz_host_module modules/mod_authz_host.so
LoadModule mime_module modules/mod_mime.so
LoadModule dir_module modules/mod_dir.so
LoadModule proxy_module      modules/mod_proxy.so
LoadModule proxy_http_module modules/mod_proxy_http.so
LoadModule headers_module    modules/mod_headers.so
LoadModule alias_module      modules/mod_alias.so
User www-data
Group www-data
ErrorLog "/tmp/ws07/logs/error.log"
TypesConfig "/etc/mime.types"
ProxyRequests Off
Alias "/app/assets/" "/tmp/ws07/assets/"
<Directory "/tmp/ws07/assets">
    Require all granted
</Directory>
ProxyPass        "/app/assets/" "!"
ProxyPass        "/app/" "http://127.0.0.1:9001/"
ProxyPassReverse "/app/" "http://127.0.0.1:9001/"
RequestHeader set X-Forwarded-Proto "https"
EOF
apache2 -f /tmp/ws07/httpd.conf -t && apache2 -f /tmp/ws07/httpd.conf -k start; sleep 1
curl -s http://127.0.0.1:8070/app/seite
curl -s http://127.0.0.1:8070/app/assets/a.txt
apache2 -f /tmp/ws07/httpd.conf -k stop
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
Syntax OK
backend
Pfad: /seite
X-Forwarded-Proto: https
Connection: Keep-Alive
lokale Datei
```

### Aufgabe 2: Nginx-WebSocket

Das `map` steht im `http`-Kontext. Ohne `proxy_http_version 1.1` und die beiden Header kämen die Upgrade-Angaben nicht beim Backend an. Ob das Backend wirklich auf WebSocket umschaltet, zeigt dieses einfache Backend nicht; geprüft wird, dass die Header ankommen.

```bash
cat > /tmp/ws07/ng.conf <<'EOF'
daemon on;
pid /tmp/ws07/ng.conf.pid;
error_log /tmp/ws07/logs/ng.conf.error.log;
events {}
http {
    access_log off;
    map $http_upgrade $connection_upgrade {
        default upgrade;
        ''      close;
    }
    server {
        listen 8071;
        location /ws/ {
            proxy_pass http://127.0.0.1:9001/;
            proxy_http_version 1.1;
            proxy_set_header Upgrade    $http_upgrade;
            proxy_set_header Connection $connection_upgrade;
            proxy_read_timeout 1h;
        }
    }
}
EOF
nginx -t -c /tmp/ws07/ng.conf 2>&1 | tail -n 1 && nginx -c /tmp/ws07/ng.conf; sleep 1
echo '--- mit Upgrade-Header:'; curl -s -H 'Upgrade: websocket' -H 'Connection: Upgrade' http://127.0.0.1:8071/ws/chat
echo '--- ohne:'; curl -s http://127.0.0.1:8071/ws/chat
kill $(cat /tmp/ws07/ng.conf.pid)
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
nginx: configuration file /tmp/ws07/ng.conf test is successful
--- mit Upgrade-Header:
backend
Pfad: /chat
Upgrade: websocket
Connection: upgrade
--- ohne:
backend
Pfad: /chat
Connection: close
```

### Aufgabe 3: Pfad mit und ohne Schrägstrich

```bash
cat > /tmp/ws07/ng2.conf <<'EOF'
daemon on;
pid /tmp/ws07/ng2.conf.pid;
error_log /tmp/ws07/logs/ng2.conf.error.log;
events {}
http {
    access_log off;
    server {
        listen 8072;
        location /api/ { proxy_pass http://127.0.0.1:9001; }
    }
    server {
        listen 8073;
        location /api/ { proxy_pass http://127.0.0.1:9001/; }
    }
}
EOF
nginx -c /tmp/ws07/ng2.conf; sleep 1
echo 'ohne Schrägstrich am Ziel:'; curl -s http://127.0.0.1:8072/api/users | sed -n 2p
echo 'mit Schrägstrich am Ziel:'; curl -s http://127.0.0.1:8073/api/users | sed -n 2p
kill $(cat /tmp/ws07/ng2.conf.pid)
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
ohne Schrägstrich am Ziel:
Pfad: /api/users
mit Schrägstrich am Ziel:
Pfad: /users
```

### Aufräumen

```bash
pkill -f 'ws07/backend.py'; pkill -x nginx; pkill -x apache2; rm -rf /tmp/ws07 && echo entfernt
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
entfernt
```

## Hinweise

- Mit `proxy_pass http://127.0.0.1:9001` (ohne URI) bleibt der Pfad unverändert; mit Schrägstrich wird der Präfix der `location` ersetzt.
- Echte WebSocket-Verbindungen brauchen ein Backend, das `101 Switching Protocols` antwortet; das ist in dieser Übung nicht ausgeführt.
- Bei Apache liefert ein nicht erreichbares Backend 503, bei Nginx 502.

## Kontrollfragen

1. Warum steht `ProxyPass … "!"` vor der allgemeinen Regel?
2. Was sieht das Backend bei `proxy_pass …:9001;` und bei `proxy_pass …:9001/;`?
3. Welche Header braucht eine WebSocket-Durchleitung?
4. Wozu dient `X-Forwarded-Proto`?

## Musterlösung

<details>
<summary>Musterlösung anzeigen</summary>

**Aufgabe 1:** `/app/seite` zeigt `backend`, den Pfad `/seite` und `X-Forwarded-Proto: https`; `/app/assets/a.txt` liefert die lokale Datei.

**Aufgabe 2:** Mit den Headern erscheinen `Upgrade: websocket` und `Connection: upgrade` im Backend, ohne sie nicht.

**Aufgabe 3:** Ohne Schrägstrich `/api/users`, mit Schrägstrich `/users`.

**Kontrollfragen:** (1) Sonst greift die Ausnahme nie. (2) Siehe Aufgabe 3. (3) `Upgrade` und `Connection` sowie HTTP/1.1. (4) Das Backend erfährt, dass der Besucher HTTPS nutzt.

</details>

## Erweiterungen

- Starte das Backend nicht und vergleiche die Statuscodes von Apache (503) und Nginx (502).
- Ergänze `proxy_redirect` und prüfe eine Weiterleitung des Backends.

## Quellen

- Skript: [skript.md](skript.md), Kapitel zu Modul 07, Übungsaufgaben und Lösungen.
- Handbuchseiten (`man`) der verwendeten Werkzeuge auf dem Übungssystem.
