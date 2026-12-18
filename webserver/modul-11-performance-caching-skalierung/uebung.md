# Übung Modul 11: Performance, Caching und Skalierung

| | |
|---|---|
| **Geschätzte Zeit** | 2 bis 3 Stunden (Schätzung) |
| **Umgebung** | siehe [werkzeuge-einrichten.md](../werkzeuge-einrichten.md) |

> [!WARNING]
> **Entwurf.** Nur in einer Übungsumgebung (VM oder Container) mit erfundenen Daten ausführen. Alle Webserver laufen als eigene Instanz mit Konfiguration unter `/tmp`; der Standarddienst des Systems wird nicht angefasst. Nie auf einem Produktivsystem ausführen.

## Lernziele

- Wiederverwendete Verbindungen (Keep-Alive) mit `curl` nachweisen.
- Einen Microcache von einer Sekunde bei Nginx einrichten und seinen Status als Header sichtbar machen.
- Anfragen mit `Authorization` oder Sitzungs-Cookie vom Cache ausnehmen.

## Voraussetzungen

Nginx, Python 3, `curl`. Skript Modul 11.

## Hintergrund

**Keep-Alive** spart den Verbindungsaufbau, **Caching** spart die Arbeit des Backends. Ein **Microcache** speichert Antworten nur kurz (hier eine Sekunde): Das entlastet das Backend bei Spitzen, ohne dass Inhalte lange veraltet sind. Gefährlich wird Caching bei personalisierten Antworten: Was ein Nutzer abruft, darf nie ein anderer aus dem Cache bekommen. Deshalb gehören Anfragen mit `Authorization` oder Sitzungs-Cookie ausgenommen.

## Grundbegriffe

| Begriff | Bedeutung |
|---|---|
| **Keep-Alive** | eine Verbindung für mehrere Anfragen |
| **Microcache** | sehr kurze Zwischenspeicherung (Sekunden) |
| **`proxy_cache_bypass`** | Anfrage umgeht den Cache |
| **`$upstream_cache_status`** | `MISS`, `HIT`, `BYPASS`, … |

## Material

Arbeitsordner `/tmp/ws11`; ein Backend auf Port 9101, das bei jeder Anfrage die Anzahl bisheriger Anfragen zurückgibt.

## Aufgabe

### Aufgabe 1: Keep-Alive nachweisen (Skript Aufgabe 2)

Zwei Anfragen in einem `curl`-Aufruf nutzen dieselbe Verbindung.

### Aufgabe 2: Microcache (Skript Aufgabe 6)

Backend-Weiterleitung mit Keep-Alive, Cache von einer Sekunde, Sperre, veraltete Antworten bei Fehlern, Ausnahmen für `Authorization` und Cookie.

## Schritt für Schritt

*Erstellt am 18.12.2026. Befehle im Container (Ubuntu 24.04, Apache 2.4.58, Nginx 1.24.0, Python 3, OpenSSL, curl) mit eigenen Instanzen unter /tmp ausgeführt; Ausgaben stammen aus diesem Lauf. Ausgeführt wurden 4 Codeblöcke dieser Übung, alle mit dem erwarteten Rückgabewert.*

### Vorbereitung

Das Backend zählt seine Anfragen; so siehst du, ob die Antwort aus dem Cache oder vom Backend kam.

```bash
mkdir -p /tmp/ws11/{logs,cache}
cat > /tmp/ws11/zaehler.py <<'EOF'
from http.server import BaseHTTPRequestHandler, HTTPServer
n = 0
class H(BaseHTTPRequestHandler):
    protocol_version = 'HTTP/1.1'
    def do_GET(self):
        global n
        n += 1
        b = ('Anfrage Nr. %d\n' % n).encode()
        self.send_response(200); self.send_header('Content-Length', str(len(b))); self.end_headers(); self.wfile.write(b)
    def log_message(self, *a): pass
HTTPServer(('127.0.0.1', 9101), H).serve_forever()
EOF
nohup python3 /tmp/ws11/zaehler.py > /dev/null 2>&1 &
sleep 1; curl -s http://127.0.0.1:9101/
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
Anfrage Nr. 1
```

### Aufgabe 1: Keep-Alive nachweisen

Mit zwei URLs in einem Aufruf zeigt `curl -v`, dass die zweite Anfrage die bestehende Verbindung nutzt.

```bash
curl -sv http://127.0.0.1:9101/a http://127.0.0.1:9101/b 2>&1 | grep -E 'Connected to|Re-using|left intact'
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
* Connected to 127.0.0.1 (127.0.0.1) port 9101
* Connection #0 to host 127.0.0.1 left intact
* Re-using existing connection with host 127.0.0.1
* Connection #0 to host 127.0.0.1 left intact
```

### Aufgabe 2: Microcache

```bash
cat > /tmp/ws11/ng.conf <<'EOF'
daemon on;
pid /tmp/ws11/ng.pid;
error_log /tmp/ws11/logs/error.log;
events {}
http {
    access_log off;
    map $http_authorization $skip_auth   { default 1; "" 0; }
    map $http_cookie        $skip_cookie { default 0; ~*sessionid 1; }
    proxy_cache_path /tmp/ws11/cache keys_zone=micro:5m max_size=100m inactive=1m;
    upstream backend {
        server 127.0.0.1:9101;
        keepalive 16;
    }
    server {
        listen 8080;
        add_header X-Cache-Status $upstream_cache_status always;
        location / {
            proxy_pass http://backend;
            proxy_http_version 1.1;
            proxy_set_header Connection "";
            proxy_cache micro;
            proxy_cache_valid 200 1s;
            proxy_cache_lock on;
            proxy_cache_use_stale updating error timeout http_500 http_502 http_503;
            proxy_cache_background_update on;
            proxy_cache_bypass $skip_auth $skip_cookie;
            proxy_no_cache     $skip_auth $skip_cookie;
        }
    }
}
EOF
nginx -t -c /tmp/ws11/ng.conf 2>&1 | tail -n 1 && nginx -c /tmp/ws11/ng.conf; sleep 1
abruf() { curl -s -D - "$@" http://127.0.0.1:8080/x | tr -d '\r' | grep -E 'Anfrage|X-Cache' | tr '\n' ' '; echo; }
echo '--- gleiche Sekunde, ohne Besonderheit:'; abruf; abruf
sleep 2; echo '--- nach 2 Sekunden:'; abruf
echo '--- mit Authorization:'; abruf -H 'Authorization: Bearer x'; abruf -H 'Authorization: Bearer x'
echo '--- mit Cookie sessionid:'; abruf -H 'Cookie: sessionid=1'
kill $(cat /tmp/ws11/ng.pid)
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
nginx: configuration file /tmp/ws11/ng.conf test is successful
--- gleiche Sekunde, ohne Besonderheit:
X-Cache-Status: MISS Anfrage Nr. 4 
X-Cache-Status: HIT Anfrage Nr. 4 
--- nach 2 Sekunden:
X-Cache-Status: STALE Anfrage Nr. 4 
--- mit Authorization:
X-Cache-Status: BYPASS Anfrage Nr. 6 
X-Cache-Status: BYPASS Anfrage Nr. 7 
--- mit Cookie sessionid:
X-Cache-Status: BYPASS Anfrage Nr. 8 
```

### Aufräumen

```bash
pkill -f 'ws11/zaehler.py'; pkill -x nginx; rm -rf /tmp/ws11 && echo entfernt
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
entfernt
```

## Hinweise

- Ohne `proxy_http_version 1.1` und den leeren `Connection`-Header nutzt Nginx keine wiederverwendeten Verbindungen zum Backend.
- `X-Cache-Status` hilft bei der Fehlersuche; im Betrieb nur dort ausgeben, wo es nützt.
- Der Lasttest mit `ab` aus Skript Aufgabe 7 ist nicht ausgeführt, weil `ab` im Container nicht installiert ist.

## Kontrollfragen

1. Wie erkennst du an `curl -v`, dass eine Verbindung wiederverwendet wurde?
2. Warum darf ein Cache keine Antworten mit `Authorization` speichern?
3. Was bewirkt `proxy_cache_lock on`?
4. Wann liefert `proxy_cache_use_stale` veraltete Antworten?

## Musterlösung

<details>
<summary>Musterlösung anzeigen</summary>

**Aufgabe 1:** Die zweite Anfrage zeigt `Re-using existing connection`.

**Aufgabe 2:** Die erste Anfrage `MISS` (Nr. 1), die zweite in derselben Sekunde `HIT` (ebenfalls Nr. 1); nach zwei Sekunden wieder frisch; mit `Authorization` oder Cookie `BYPASS` und jedes Mal eine neue Nummer.

**Kontrollfragen:** (1) An `Re-using existing connection`. (2) Sonst bekäme ein Nutzer die Antwort eines anderen. (3) Er lässt nur eine Anfrage das Backend befragen, die anderen warten. (4) Bei Fehlern des Backends und während der Aktualisierung.

</details>

## Erweiterungen

- Messe mit `xargs -P` 100 parallele Anfragen und zähle, wie viele das Backend wirklich erreichen.
- Setze `expires 1y` auf eine Datei und beschreibe, wie du eine Änderung ausrollst (Dateiname mit Hash).

## Quellen

- Skript: [skript.md](skript.md), Kapitel zu Modul 11, Übungsaufgaben und Lösungen.
- Handbuchseiten (`man`) der verwendeten Werkzeuge auf dem Übungssystem.
