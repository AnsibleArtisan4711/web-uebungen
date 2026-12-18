# Übung Modul 03: Grundkonfiguration, Virtual Hosts und .htaccess

| | |
|---|---|
| **Geschätzte Zeit** | 3 Stunden (Schätzung) |
| **Umgebung** | siehe [werkzeuge-einrichten.md](../werkzeuge-einrichten.md) |

> [!WARNING]
> **Entwurf.** Nur in einer Übungsumgebung (VM oder Container) mit erfundenen Daten ausführen. Alle Webserver laufen als eigene Instanz mit Konfiguration unter `/tmp`; der Standarddienst des Systems wird nicht angefasst. Nie auf einem Produktivsystem ausführen.

## Lernziele

- Einen Standard-Host und zwei Virtual Hosts bei Apache einrichten und mit `curl -H "Host: …"` prüfen.
- Ein Skript schreiben, das eine Nginx-Konfiguration prüft, sichert und erst dann neu lädt.
- Bei Nginx Server-Namen (exakt, regulär, Platzhalter) nachweisen.

## Voraussetzungen

Apache und Nginx als Pakete, `curl`, `tar`. Skript Modul 03.

## Hintergrund

Ein **Virtual Host** erlaubt mehrere Websites auf einem Server; welcher antwortet, entscheidet der `Host`-Header der Anfrage. Passt kein Name, antwortet der **erste** Block (Apache) beziehungsweise der als Standard markierte Server (Nginx). Deshalb gehört ein bewusst gestalteter Standard-Host an den Anfang. Änderungen laufen immer in der Reihenfolge prüfen, sichern, sanft neu laden.

## Grundbegriffe

| Begriff | Bedeutung |
|---|---|
| **Virtual Host** | eine von mehreren Websites auf demselben Server |
| **`Host`-Header** | Name, unter dem der Client die Seite aufruft |
| **Standard-Host** | antwortet, wenn kein Name passt |
| **`return 444`** | Nginx schließt die Verbindung ohne Antwort |

## Material

Arbeitsordner `/tmp/ws03`.

## Aufgabe

### Aufgabe 1: Apache-Virtual-Hosts (Skript Aufgabe 6)

Standard-Host mit 403, `a.example` und `b.example` mit 200, Nachweis mit `curl -H Host`.

### Aufgabe 2: `nginx-laden.sh` (Skript Aufgabe 7)

Prüfen, bei Fehler abbrechen, sichern, dann neu laden.

### Aufgabe 3: Nginx-Servernamen (Skript Aufgabe 8)

Standardserver, `shop.example`, reguläre Subdomain, Platzhalter hinten; jeden Fall mit `curl` prüfen.

## Schritt für Schritt

*Erstellt am 18.12.2026. Befehle im Container (Ubuntu 24.04, Apache 2.4.58, Nginx 1.24.0, Python 3, OpenSSL, curl) mit eigenen Instanzen unter /tmp ausgeführt; Ausgaben stammen aus diesem Lauf. Ausgeführt wurden 8 Codeblöcke dieser Übung, alle mit dem erwarteten Rückgabewert.*

### Vorbereitung

```bash
mkdir -p /tmp/ws03/{leer,a,b,logs,run,ng,backup} && echo '<h1>A</h1>' > /tmp/ws03/a/index.html && echo '<h1>B</h1>' > /tmp/ws03/b/index.html && echo angelegt
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
angelegt
```

### Aufgabe 1: Apache-Virtual-Hosts

Der **erste** Block ist der Standard; er verweigert alles. Die beiden echten Hosts folgen.

```bash
cat > /tmp/ws03/httpd.conf <<'EOF'
ServerRoot "/usr/lib/apache2"
DefaultRuntimeDir "/tmp/ws03/run"
PidFile "/tmp/ws03/run/httpd.pid"
Listen 127.0.0.1:8080
ServerName localhost
LoadModule mpm_event_module modules/mod_mpm_event.so
LoadModule authz_core_module modules/mod_authz_core.so
LoadModule authz_host_module modules/mod_authz_host.so
LoadModule mime_module modules/mod_mime.so
LoadModule dir_module modules/mod_dir.so
User www-data
Group www-data
ErrorLog "/tmp/ws03/logs/error.log"
TypesConfig "/etc/mime.types"
<VirtualHost *:8080>
    ServerName default.invalid
    DocumentRoot "/tmp/ws03/leer"
    <Directory "/tmp/ws03/leer">
        Require all denied
    </Directory>
</VirtualHost>
<VirtualHost *:8080>
    ServerName a.example
    DocumentRoot "/tmp/ws03/a"
    <Directory "/tmp/ws03/a">
        Require all granted
    </Directory>
</VirtualHost>
<VirtualHost *:8080>
    ServerName b.example
    DocumentRoot "/tmp/ws03/b"
    <Directory "/tmp/ws03/b">
        Require all granted
    </Directory>
</VirtualHost>
EOF
apache2 -f /tmp/ws03/httpd.conf -t
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
Syntax OK
```

Starte die Instanz und weise die drei Fälle nach. `-S` zeigt die Zuordnung.

```bash
apache2 -f /tmp/ws03/httpd.conf -k start; sleep 1
for h in a.example b.example fremd.example; do printf '%s -> ' $h; curl -s -o /dev/null -w '%{http_code}\n' -H "Host: $h" http://127.0.0.1:8080/; done
apache2 -f /tmp/ws03/httpd.conf -S 2>&1 | grep -E 'default server|namevhost'
apache2 -f /tmp/ws03/httpd.conf -k stop
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
a.example -> 200
b.example -> 200
fremd.example -> 403
         default server default.invalid (/tmp/ws03/httpd.conf:15)
         port 8080 namevhost default.invalid (/tmp/ws03/httpd.conf:15)
         port 8080 namevhost a.example (/tmp/ws03/httpd.conf:22)
         port 8080 namevhost b.example (/tmp/ws03/httpd.conf:29)
```

### Aufgabe 2: `nginx-laden.sh`

Das Skript nimmt den Pfad zur Konfiguration als Parameter. Die Reihenfolge ist entscheidend: Test, Sicherung, erst dann Neuladen. Für die Übung läuft ein Nginx mit einer kleinen Konfiguration; das Sicherungsverzeichnis kann über `BACKUP_DIR` umgestellt werden.

```bash
cat > /tmp/ws03/ng/nginx.conf <<'EOF'
pid /tmp/ws03/ng/nginx.pid;
error_log /tmp/ws03/ng/error.log;
events {}
http {
    access_log off;
    server { listen 8095; return 200 "v1\n"; }
}
EOF
cat > /tmp/ws03/nginx-laden.sh <<'EOF'
#!/bin/bash
# nginx-laden.sh -- prüfen, sichern, neu laden
set -eu
CONF="${1:?Aufruf: $0 /pfad/zur/nginx.conf}"
ZIEL="${BACKUP_DIR:-/var/backups/nginx}"

if ! nginx -t -q -c "$CONF"; then
    echo "Test fehlgeschlagen - nichts verändert." >&2
    exit 1
fi
mkdir -p "$ZIEL"
tar czf "$ZIEL/nginx-$(date +%Y%m%d-%H%M%S).tar.gz" \
    -C "$(dirname "$CONF")" .
nginx -c "$CONF" -s reload
echo "Konfiguration gesichert und neu geladen."
EOF
chmod +x /tmp/ws03/nginx-laden.sh
nginx -c /tmp/ws03/ng/nginx.conf; sleep 1
curl -s http://127.0.0.1:8095/
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
v1
```

Erster Lauf mit gültiger Konfiguration: gesichert und neu geladen. Danach ändere die Antwort auf `v2`, lade erneut und prüfe.

```bash
export BACKUP_DIR=/tmp/ws03/backup
/tmp/ws03/nginx-laden.sh /tmp/ws03/ng/nginx.conf; echo "Rückgabewert: $?"
sed -i 's/v1/v2/' /tmp/ws03/ng/nginx.conf
/tmp/ws03/nginx-laden.sh /tmp/ws03/ng/nginx.conf; sleep 1
curl -s http://127.0.0.1:8095/
ls /tmp/ws03/backup | wc -l
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
2026/12/18 09:04:54 [notice] 4476#4476: signal process started
Konfiguration gesichert und neu geladen.
Rückgabewert: 0
2026/12/18 09:04:54 [notice] 4487#4487: signal process started
Konfiguration gesichert und neu geladen.
v2
1
```

Zweiter Lauf mit **kaputter** Konfiguration (fehlendes Semikolon): Das Skript bricht ab, ohne zu sichern oder neu zu laden.

```bash
export BACKUP_DIR=/tmp/ws03/backup
sed -i 's/return 200 "v2\\n";/return 200 "v2\\n"/' /tmp/ws03/ng/nginx.conf
/tmp/ws03/nginx-laden.sh /tmp/ws03/ng/nginx.conf; echo "Rückgabewert: $?"
ls /tmp/ws03/backup | wc -l
curl -s http://127.0.0.1:8095/
kill $(cat /tmp/ws03/ng/nginx.pid); sleep 1; echo gestoppt
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
2026/12/18 09:04:55 [emerg] 4495#4495: unexpected "}" in /tmp/ws03/ng/nginx.conf:6
nginx: configuration file /tmp/ws03/ng/nginx.conf test failed
Test fehlgeschlagen - nichts verändert.
Rückgabewert: 1
1
v2
gestoppt
```

### Aufgabe 3: Nginx-Servernamen

Die Konfiguration enthält einen Standardserver, einen exakten Namen, eine reguläre Subdomain mit benannter Gruppe und einen Platzhalter am Ende.

```bash
cat > /tmp/ws03/ng/namen.conf <<'EOF'
pid /tmp/ws03/ng/namen.pid;
error_log /tmp/ws03/ng/namen.error.log;
events {}
http {
    access_log off;
    server {
        listen 8090 default_server;
        server_name _;
        return 444;
    }
    server {
        listen 8090;
        server_name shop.example;
        return 200 "shop\n";
    }
    server {
        listen 8090;
        server_name ~^(?<sub>[a-z0-9]+)\.kunden\.example$;
        return 200 "kunde=$sub\n";
    }
    server {
        listen 8090;
        server_name www.example.*;
        return 200 "wildcard-hinten\n";
    }
}
EOF
nginx -t -c /tmp/ws03/ng/namen.conf && nginx -c /tmp/ws03/ng/namen.conf; sleep 1
for h in shop.example abc.kunden.example www.example.net x.test; do printf '%s -> ' $h; curl -s -H "Host: $h" http://127.0.0.1:8090/ || echo '(keine Antwort, Verbindung geschlossen)'; done
nginx -c /tmp/ws03/ng/namen.conf -s stop
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
nginx: the configuration file /tmp/ws03/ng/namen.conf syntax is ok
nginx: configuration file /tmp/ws03/ng/namen.conf test is successful
shop.example -> shop
abc.kunden.example -> kunde=abc
www.example.net -> wildcard-hinten
x.test -> (keine Antwort, Verbindung geschlossen)
2026/12/18 09:04:57 [notice] 4511#4511: signal process started
```

### Aufräumen

```bash
pkill -x nginx; rm -rf /tmp/ws03 && echo entfernt
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
entfernt
```

## Hinweise

- `curl -H "Host: …"` ersetzt eine DNS-Auflösung; so testest du Virtual Hosts ohne Einträge in `/etc/hosts`.
- `nginx -s reload` nimmt kein `-c`; im Skript wird der Pfad mit angegeben, damit es zur Übungsinstanz passt. Auf einem echten System gilt die Konfiguration des laufenden Dienstes.
- Das Sicherungsverzeichnis ist in der Übung `/tmp/ws03/backup`; im Betrieb ist es `/var/backups/nginx`.

## Kontrollfragen

1. Welcher Block antwortet bei Apache, wenn kein `ServerName` passt?
2. Warum sichert das Skript erst nach bestandenem Test?
3. Was liefert `curl` bei `return 444`?
4. Wozu dienen die Anker `^` und `$` im regulären Servernamen?

## Musterlösung

<details>
<summary>Musterlösung anzeigen</summary>

**Aufgabe 1:** `a.example` und `b.example` liefern 200, `fremd.example` 403; `-S` zeigt den ersten Block als `default server`.

**Aufgabe 2:** Beim gültigen Lauf entsteht ein Archiv und `curl` zeigt danach `v2`; beim kaputten Lauf endet das Skript mit Rückgabewert 1, es entsteht kein weiteres Archiv, und die Antwort bleibt `v2`.

**Aufgabe 3:** `shop`, `kunde=abc`, `wildcard-hinten`; `x.test` endet ohne Antwort.

**Kontrollfragen:** (1) Der erste `VirtualHost` für diese Adresse und diesen Port. (2) Das Archiv soll einen gültigen Stand enthalten. (3) Eine leere Antwort (`Empty reply`). (4) Sie verhindern, dass auch längere Namen wie `x.abc.kunden.example.evil` passen.

</details>

## Erweiterungen

- Teste mit `curl -H "Host:"` (ohne Namen), welcher Block bei Apache antwortet.
- Erweitere `nginx-laden.sh` um die Option, nur die letzten fünf Sicherungen zu behalten.

## Quellen

- Skript: [skript.md](skript.md), Kapitel zu Modul 03, Übungsaufgaben und Lösungen.
- Handbuchseiten (`man`) der verwendeten Werkzeuge auf dem Übungssystem.
