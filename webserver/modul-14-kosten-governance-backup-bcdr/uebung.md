# Übung Modul 14: Kosten, Governance, Backup und BCDR

| | |
|---|---|
| **Geschätzte Zeit** | 3 Stunden (Schätzung) |
| **Umgebung** | siehe [werkzeuge-einrichten.md](../werkzeuge-einrichten.md) |

> [!WARNING]
> **Entwurf.** Nur in einer Übungsumgebung (VM oder Container) mit erfundenen Daten ausführen. Alle Webserver laufen als eigene Instanz mit Konfiguration unter `/tmp`; der Standarddienst des Systems wird nicht angefasst. Nie auf einem Produktivsystem ausführen.

## Lernziele

- Eine `logrotate`-Konfiguration schreiben und mit `-d` und im Echtlauf testen.
- Ein Sicherungsskript um eine Mindestgröße als Plausibilitätsprüfung erweitern.
- Apache-Regeln nach Nginx übersetzen und mit einer Prüftabelle testen.

## Voraussetzungen

`logrotate`, `tar`, Nginx, `curl`. Skript Modul 14.

## Hintergrund

Betrieb heißt: Protokolle wachsen nicht endlos (**Rotation**), Sicherungen sind **geprüft** (nicht nur vorhanden) und Regeln beim Umzug **bleiben gleich**. Eine Sicherung von nur wenigen Bytes ist meist ein leerer Quellordner. Ein einfacher Plausibilitätstest vergleicht die Größe mit der letzten Sicherung.

## Grundbegriffe

| Begriff | Bedeutung |
|---|---|
| **`logrotate`** | rotiert und löscht Protokolle |
| **`delaycompress`** | packt die jüngste alte Datei erst eine Runde später |
| **USR1** | Signal, mit dem Nginx seine Protokolle neu öffnet |
| **Plausibilitätsprüfung** | einfacher Test auf offensichtlich Falsches |

## Material

Arbeitsordner `/tmp/ws14`; eigener Zustand für `logrotate`, kein Eingriff in `/var/log`.

## Aufgabe

### Aufgabe 1: `logrotate` (Skript Aufgabe 6)

Tägliche Rotation, 14 Generationen, Komprimierung, Neuöffnen per Signal; Test mit `-d` und Echtlauf.

### Aufgabe 2: Sicherungsskript (Skript Aufgabe 7)

Mindestens 80 Prozent der Größe des vorigen Archivs; Test mit leerem Ordner.

### Aufgabe 3: `.htaccess` nach Nginx (Skript Aufgabe 8)

Redirect und Rewrite übersetzen und testen.

## Schritt für Schritt

*Erstellt am 18.12.2026. Befehle im Container (Ubuntu 24.04, Apache 2.4.58, Nginx 1.24.0, Python 3, OpenSSL, curl) mit eigenen Instanzen unter /tmp ausgeführt; Ausgaben stammen aus diesem Lauf. Ausgeführt wurden 6 Codeblöcke dieser Übung, alle mit dem erwarteten Rückgabewert.*

### Vorbereitung

```bash
mkdir -p /tmp/ws14/{logs,quelle,sicherung} && echo angelegt
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
angelegt
```

### Aufgabe 1: logrotate

Die Datei liegt im Arbeitsordner, der Zustand ebenfalls (`-s`). Zuerst Probelauf (`-d`), danach Erzwingen (`-f`). Das Signal an Nginx wird hier durch `echo` ersetzt, weil kein Nginx läuft.

```bash
head -c 3000 /dev/urandom | base64 > /tmp/ws14/logs/access.log
cat > /tmp/ws14/logrotate.conf <<'EOF'
/tmp/ws14/logs/access.log {
    daily
    rotate 14
    missingok
    notifempty
    compress
    delaycompress
    create 0640 root root
    postrotate
        echo "Signal USR1 an Nginx (hier nur Ausgabe)"
    endscript
}
EOF
logrotate -d -s /tmp/ws14/state /tmp/ws14/logrotate.conf 2>&1 | head -n 8
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
warning: logrotate in debug mode does nothing except printing debug messages!  Consider using verbose mode (-v) instead if this is not what you want.

reading config file /tmp/ws14/logrotate.conf
Reading state from file: /tmp/ws14/state
state file /tmp/ws14/state does not exist
Allocating hash table for state file, size 64 entries

Handling 1 logs
```

```bash
logrotate -f -s /tmp/ws14/state /tmp/ws14/logrotate.conf 2>&1; echo '1. Lauf, Dateien:'; ls /tmp/ws14/logs
head -c 2000 /dev/urandom | base64 > /tmp/ws14/logs/access.log
logrotate -f -s /tmp/ws14/state /tmp/ws14/logrotate.conf 2>&1; echo '2. Lauf, Dateien:'; ls /tmp/ws14/logs
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
Signal USR1 an Nginx (hier nur Ausgabe)
1. Lauf, Dateien:
access.log
access.log.1
Signal USR1 an Nginx (hier nur Ausgabe)
2. Lauf, Dateien:
access.log
access.log.1
access.log.2.gz
```

### Aufgabe 2: Sicherungsskript

Das Skript sichert den Quellordner und prüft die Größe gegen das vorige Archiv.

```bash
cat > /tmp/ws14/backup.sh <<'EOF'
#!/bin/bash
set -u
src=/tmp/ws14/quelle; dst=/tmp/ws14/sicherung
arc="$dst/web-$(date +%s%N).tar.gz"
tar -czf "$arc" -C "$src" .
neu=$(stat -c %s "$arc")
alt=$(ls -t "$dst"/web-*.tar.gz | sed -n 2p)
if [ -n "$alt" ]; then
  a=$(stat -c %s "$alt")
  if [ $((neu * 100)) -lt $((a * 80)) ]; then
    echo "FEHLER: Archiv ($neu) kleiner als 80 Prozent des vorigen ($a)"; exit 1
  fi
fi
echo "OK: $neu Bytes"
EOF
chmod +x /tmp/ws14/backup.sh
for i in 1 2 3 4 5; do head -c 2000 /dev/urandom | base64 > /tmp/ws14/quelle/datei$i.txt; done
/tmp/ws14/backup.sh; echo "Rückgabecode: $?"
rm /tmp/ws14/quelle/*; sleep 1
/tmp/ws14/backup.sh; echo "Rückgabecode (leerer Ordner): $?"
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
OK: 10505 Bytes
Rückgabecode: 0
FEHLER: Archiv (105) kleiner als 80 Prozent des vorigen (10505)
Rückgabecode (leerer Ordner): 1
```

### Aufgabe 3: .htaccess nach Nginx

Übersetzt werden (a) `Redirect 301 /blog /news` und (b) `RewriteRule ^produkt/([0-9]+)$ /shop.php?id=$1 [L]`; Teil (c) aus dem Skript ist hier nicht übersetzt. Als Ziel dient eine statische Antwort, die die Parameter anzeigt.

```bash
cat > /tmp/ws14/ng.conf <<'EOF'
daemon on;
pid /tmp/ws14/ng.conf.pid;
error_log /tmp/ws14/logs/ng.conf.error.log;
events {}
http {
    access_log off;
    server {
        listen 8085;
        location ~ ^/blog(/.*)?$ { return 301 /news$1; }
        location ~ ^/produkt/([0-9]+)$ { rewrite ^/produkt/([0-9]+)$ /shop?id=$1 last; }
        location = /shop { return 200 "shop id=$arg_id\n"; }
    }
}
EOF
nginx -c /tmp/ws14/ng.conf; sleep 1
for u in /blog /blog/x /produkt/42 /produkt/abc; do curl -s -o /dev/null -D - http://127.0.0.1:8085$u | tr -d '\r' | grep -E '^(HTTP|Location)' | tr '\n' ' '; echo " <- $u"; done
curl -s http://127.0.0.1:8085/produkt/42
kill $(cat /tmp/ws14/ng.conf.pid)
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
HTTP/1.1 301 Moved Permanently Location: http://127.0.0.1:8085/news  <- /blog
HTTP/1.1 301 Moved Permanently Location: http://127.0.0.1:8085/news/x  <- /blog/x
HTTP/1.1 200 OK  <- /produkt/42
HTTP/1.1 404 Not Found  <- /produkt/abc
shop id=42
```

### Aufräumen

```bash
rm -rf /tmp/ws14 && echo entfernt
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
entfernt
```

## Hinweise

- Mit `logrotate -d` wird nichts verändert; erst `-f` rotiert tatsächlich.
- Bei `delaycompress` bleibt die jüngste rotierte Datei (`access.log.1`) unkomprimiert; erst beim nächsten Lauf wird sie zu `.gz`.
- Das Beispiel (c) aus Skript Aufgabe 8 ist nicht übersetzt; die Regel hängt vom Original ab.

## Kontrollfragen

1. Was bewirkt `delaycompress`?
2. Warum schickt man nach der Rotation USR1 an Nginx?
3. Was prüft das Skript, und was prüft es nicht?
4. Wie unterscheiden sich `Redirect` bei Apache und `return 301` bei Nginx?

## Musterlösung

<details>
<summary>Musterlösung anzeigen</summary>

**Aufgabe 1:** Probelauf `-d` zeigt den Plan; nach dem ersten Lauf liegt `access.log.1` vor, nach dem zweiten `access.log.1` und `access.log.2.gz`.

**Aufgabe 2:** Der erste Lauf meldet `OK`, der Lauf mit leerem Ordner endet mit `FEHLER` und Code 1.

**Aufgabe 3:** `/blog` und `/blog/x` antworten 301 mit `Location` auf `/news` beziehungsweise `/news/x`; `/produkt/42` zeigt `shop id=42`; `/produkt/abc` liefert 404.

**Kontrollfragen:** (1) Die jüngste rotierte Datei bleibt unkomprimiert. (2) Damit Nginx die neue Datei öffnet. (3) Nur eine Größe, nicht den Inhalt. (4) Praktisch gleich, aber die Pfadabbildung unterscheidet sich je nach Konfiguration.

</details>

## Erweiterungen

- Ergänze `dateext` in der logrotate-Datei und beschreibe den Unterschied.
- Prüfe zusätzlich, dass das Archiv mindestens eine Datei enthält (`tar -tzf`).

## Quellen

- Skript: [skript.md](skript.md), Kapitel zu Modul 14, Übungsaufgaben und Lösungen.
- Handbuchseiten (`man`) der verwendeten Werkzeuge auf dem Übungssystem.
