# Übung Modul 05: Statische Inhalte, MIME, Compression und Caching

| | |
|---|---|
| **Geschätzte Zeit** | 3 Stunden (Schätzung) |
| **Umgebung** | siehe [werkzeuge-einrichten.md](../werkzeuge-einrichten.md) |

> [!WARNING]
> **Entwurf.** Nur in einer Übungsumgebung (VM oder Container) mit erfundenen Daten ausführen. Alle Webserver laufen als eigene Instanz mit Konfiguration unter `/tmp`; der Standarddienst des Systems wird nicht angefasst. Nie auf einem Produktivsystem ausführen.

## Lernziele

- Den Unterschied zwischen `root` und `alias` bei Nginx am Fehlerlog ablesen.
- Komprimierung nach Dateityp und Mindestgröße einrichten und messen.
- Cache-Header bei Apache für zwei Pfade setzen und `set` und `append` unterscheiden.

## Voraussetzungen

Apache und Nginx, `curl`. Skript Modul 05.

## Hintergrund

Bei statischen Inhalten entscheiden vier Header über Verhalten und Last: `Content-Type` (was ist es), `Content-Encoding` (wie ist es verpackt), `Vary` (wovon hängt die Antwort ab) und `Cache-Control` (wie lange darf zwischengespeichert werden). Bei Nginx hängt `root` den Pfad der Anfrage an das Verzeichnis an, `alias` ersetzt den Pfadanfang. Dieser Unterschied ist eine der häufigsten Ursachen unerwarteter 404-Fehler.

## Grundbegriffe

| Begriff | Bedeutung |
|---|---|
| **`root`** | hängt den Anfragepfad an das Verzeichnis an |
| **`alias`** | ersetzt den passenden Pfadanfang durch das Verzeichnis |
| **`gzip_min_length`** | Mindestgröße, ab der Nginx komprimiert |
| **`immutable`** | Datei ändert sich nie unter dieser URL |

## Material

Arbeitsordner `/tmp/ws05`.

## Aufgabe

### Aufgabe 1: `root` gegen `alias` (Skript Aufgabe 6)

Nginx-Instanz auf Port 8051, `/bilder/` per `alias`, `/falsch/` per `root`; den berechneten Pfad im Fehlerlog ablesen.

### Aufgabe 2: Komprimierung (Skript Aufgabe 7)

CSS, JavaScript und JSON komprimieren, kleine Dateien nicht; Bytes vergleichen.

### Aufgabe 3: Cache-Header bei Apache (Skript Aufgabe 8)

30 Tage mit `immutable` für `/assets/`, `no-cache` für `/html/`.

## Schritt für Schritt

*Erstellt am 18.12.2026. Befehle im Container (Ubuntu 24.04, Apache 2.4.58, Nginx 1.24.0, Python 3, OpenSSL, curl) mit eigenen Instanzen unter /tmp ausgeführt; Ausgaben stammen aus diesem Lauf. Ausgeführt wurden 5 Codeblöcke dieser Übung, alle mit dem erwarteten Rückgabewert.*

### Vorbereitung

```bash
mkdir -p /tmp/ws05/{www/assets,www/html,other,logs,run} && echo A > /tmp/ws05/other/a.txt && head -c 10000 /dev/zero | tr '\0' 'x' > /tmp/ws05/www/big.css && echo 'a{}' > /tmp/ws05/www/s.css && echo body > /tmp/ws05/www/assets/app.css && echo '<p>x</p>' > /tmp/ws05/www/html/i.html && echo angelegt
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
angelegt
```

### Aufgabe 1: `root` gegen `alias`

```bash
cat > /tmp/ws05/ng1.conf <<'EOF'
daemon on;
pid /tmp/ws05/ng1.pid;
error_log /tmp/ws05/logs/ng1.error.log;
events {}
http {
    access_log off;
    include /etc/nginx/mime.types;
    server {
        listen 8051;
        root /tmp/ws05/www;
        location /bilder/ { alias /tmp/ws05/other/; }
        location /falsch/ { root /tmp/ws05/other; }
    }
}
EOF
nginx -c /tmp/ws05/ng1.conf; sleep 1
curl -s -w ' -> %{http_code}\n' http://127.0.0.1:8051/bilder/a.txt
curl -s -o /dev/null -w '/falsch/a.txt -> %{http_code}\n' http://127.0.0.1:8051/falsch/a.txt
grep -o 'open() "[^"]*" failed[^,]*' /tmp/ws05/logs/ng1.error.log
kill $(cat /tmp/ws05/ng1.pid)
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
A
 -> 200
/falsch/a.txt -> 404
open() "/tmp/ws05/other/falsch/a.txt" failed (2: No such file or directory)
```

### Aufgabe 2: Komprimierung

```bash
cat > /tmp/ws05/ng2.conf <<'EOF'
daemon on;
pid /tmp/ws05/ng2.pid;
error_log /tmp/ws05/logs/ng2.error.log;
events {}
http {
    access_log off;
    include /etc/nginx/mime.types;
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_types text/css application/javascript application/json;
    server { listen 8052; root /tmp/ws05/www; }
}
EOF
nginx -c /tmp/ws05/ng2.conf; sleep 1
for f in big.css s.css; do echo "== $f"; curl -s -D - -o /dev/null -H 'Accept-Encoding: gzip' http://127.0.0.1:8052/$f | grep -iE 'content-encoding|vary|content-length'; echo "übertragene Bytes: $(curl -s -H 'Accept-Encoding: gzip' http://127.0.0.1:8052/$f | wc -c)"; done
kill $(cat /tmp/ws05/ng2.pid)
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
== big.css
Vary: Accept-Encoding
Content-Encoding: gzip
übertragene Bytes: 45
== s.css
Content-Length: 4
übertragene Bytes: 4
```

### Aufgabe 3: Cache-Header bei Apache

`mod_expires` setzt `max-age`; `Header append` ergänzt den Wert, `Header set` würde ihn ersetzen.

```bash
cat > /tmp/ws05/httpd.conf <<'EOF'
ServerRoot "/usr/lib/apache2"
DefaultRuntimeDir "/tmp/ws05/run"
PidFile "/tmp/ws05/run/httpd.pid"
Listen 127.0.0.1:8070
ServerName localhost
LoadModule mpm_event_module modules/mod_mpm_event.so
LoadModule authz_core_module modules/mod_authz_core.so
LoadModule authz_host_module modules/mod_authz_host.so
LoadModule mime_module modules/mod_mime.so
LoadModule dir_module modules/mod_dir.so
LoadModule expires_module modules/mod_expires.so
LoadModule headers_module modules/mod_headers.so
User www-data
Group www-data
ErrorLog "/tmp/ws05/logs/error.log"
TypesConfig "/etc/mime.types"
DocumentRoot "/tmp/ws05/www"
<Directory "/tmp/ws05/www">
    Require all granted
</Directory>
<Location "/assets/">
    ExpiresActive On
    ExpiresDefault "access plus 30 days"
    Header append Cache-Control "public, immutable"
</Location>
<Location "/html/">
    Header set Cache-Control "no-cache"
</Location>
EOF
apache2 -f /tmp/ws05/httpd.conf -t && apache2 -f /tmp/ws05/httpd.conf -k start; sleep 1
curl -sI http://127.0.0.1:8070/assets/app.css | grep -iE 'cache-control|expires'
curl -sI http://127.0.0.1:8070/html/i.html | grep -i cache-control
apache2 -f /tmp/ws05/httpd.conf -k stop
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
Syntax OK
Cache-Control: max-age=2592000, public, immutable
Expires: Sun, 17 Jan 2027 08:05:03 GMT
Cache-Control: no-cache
```

### Aufräumen

```bash
pkill -x nginx; pkill -x apache2; rm -rf /tmp/ws05 && echo entfernt
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
entfernt
```

## Hinweise

- Im Fehlerlog zeigt `open() "…" failed (2: No such file or directory)` den berechneten Pfad; bei jedem unerwarteten 404 ist das die erste Anlaufstelle.
- `curl` entpackt nur mit `--compressed`; `wc -c` zählt deshalb die übertragenen Bytes.
- `Header append` setzt voraus, dass schon ein Wert da ist, sonst entsteht ein neuer.

## Kontrollfragen

1. Was ist der Unterschied zwischen `root` und `alias`?
2. Warum bleibt `s.css` unkomprimiert?
3. Wann nimmst du `Header set`, wann `Header append`?
4. Wozu dient `immutable`?

## Musterlösung

<details>
<summary>Musterlösung anzeigen</summary>

**Aufgabe 1:** `bilder/a.txt` liefert den Inhalt, `/falsch/a.txt` 404; das Fehlerlog nennt `/tmp/ws05/other/falsch/a.txt`.

**Aufgabe 2:** `big.css` trägt `Content-Encoding: gzip` und `Vary: Accept-Encoding` und überträgt nur wenige Dutzend Bytes statt 10 000; `s.css` bleibt unkomprimiert.

**Aufgabe 3:** Für `/assets/` steht `max-age=2592000, public, immutable`, für `/html/` `no-cache`.

**Kontrollfragen:** (1) `root` hängt den Pfad an, `alias` ersetzt den Anfang. (2) Sie ist kleiner als `gzip_min_length`. (3) `set` ersetzt, `append` ergänzt. (4) Die Datei ändert sich unter dieser URL nie; Browser fragen nicht nach.

</details>

## Erweiterungen

- Entferne `include mime.types` und prüfe den `Content-Type` (Skript Aufgabe 3).
- Schreibe `asset-check2.sh` aus Skript Aufgabe 9 und lass es über beide Server laufen.

## Quellen

- Skript: [skript.md](skript.md), Kapitel zu Modul 05, Übungsaufgaben und Lösungen.
- Handbuchseiten (`man`) der verwendeten Werkzeuge auf dem Übungssystem.
