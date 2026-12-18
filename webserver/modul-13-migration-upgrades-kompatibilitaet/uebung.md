# Übung Modul 13: Migration, Upgrades und Kompatibilität

| | |
|---|---|
| **Geschätzte Zeit** | 2 bis 3 Stunden (Schätzung) |
| **Umgebung** | siehe [werkzeuge-einrichten.md](../werkzeuge-einrichten.md) |

> [!WARNING]
> **Entwurf.** Nur in einer Übungsumgebung (VM oder Container) mit erfundenen Daten ausführen. Alle Webserver laufen als eigene Instanz mit Konfiguration unter `/tmp`; der Standarddienst des Systems wird nicht angefasst. Nie auf einem Produktivsystem ausführen.

## Lernziele

- Zwei Apache-Konfigurationen anhand ihrer Modulliste vergleichen.
- Zwei Nginx-Konfigurationen zusammengesetzt vergleichen und Unterschiede im Verhalten mit einer Prüftabelle testen.
- Einen Rollback-Plan aufbauen.

## Voraussetzungen

Apache, Nginx, `curl`, `diff`, `comm`. Skript Modul 13.

## Hintergrund

Vor einem Wechsel oder Upgrade fragst du: **Was ändert sich?** Zwei Wege helfen: die **Konfiguration** vergleichen (zusammengesetzt, nicht Datei für Datei) und das **Verhalten** testen: eine Tabelle aus Adresse und erwartetem Ergebnis, die gegen alte und neue Konfiguration läuft. Gewollte Unterschiede trägst du als erwartet ein, alles andere ist ein Befund.

## Grundbegriffe

| Begriff | Bedeutung |
|---|---|
| **`comm -13`** | zeigt Zeilen, die nur in der zweiten Datei stehen |
| **`-D DUMP_MODULES`** | listet geladene Apache-Module |
| **Regressionstest** | prüft, dass Bekanntes weiter funktioniert |
| **Rollback** | Rückkehr zum alten Stand |

## Material

Arbeitsordner `/tmp/ws13`.

## Aufgabe

### Aufgabe 1: Neue Module finden (Skript Aufgabe 6)

Skript `neue-module.sh`, das Module nennt, die nur in der neuen Konfiguration vorkommen.

### Aufgabe 2: Verhalten vergleichen (Skript Aufgabe 7)

Zwei Nginx-Konfigurationen (302 gegen 301 plus Header) mit Prüftabelle testen.

### Aufgabe 3: Rollback-Plan (Skript Aufgabe 8)

Als Text; nicht ausführbar.

## Schritt für Schritt

*Erstellt am 18.12.2026. Befehle im Container (Ubuntu 24.04, Apache 2.4.58, Nginx 1.24.0, Python 3, OpenSSL, curl) mit eigenen Instanzen unter /tmp ausgeführt; Ausgaben stammen aus diesem Lauf. Ausgeführt wurden 5 Codeblöcke dieser Übung, alle mit dem erwarteten Rückgabewert.*

### Vorbereitung

```bash
mkdir -p /tmp/ws13/{logs,run} && echo angelegt
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
angelegt
```

### Aufgabe 1: Neue Module finden

```bash
cat > /tmp/ws13/alt.conf <<'EOF'
ServerRoot "/usr/lib/apache2"
DefaultRuntimeDir "/tmp/ws13/run"
PidFile "/tmp/ws13/run/httpd.pid"
Listen 127.0.0.1:8070
ServerName localhost
LoadModule mpm_event_module modules/mod_mpm_event.so
LoadModule authz_core_module modules/mod_authz_core.so
LoadModule authz_host_module modules/mod_authz_host.so
LoadModule mime_module modules/mod_mime.so
LoadModule dir_module modules/mod_dir.so
User www-data
Group www-data
ErrorLog "/tmp/ws13/logs/error.log"
TypesConfig "/etc/mime.types"
EOF
cat > /tmp/ws13/neu.conf <<'EOF'
ServerRoot "/usr/lib/apache2"
DefaultRuntimeDir "/tmp/ws13/run"
PidFile "/tmp/ws13/run/httpd.pid"
Listen 127.0.0.1:8070
ServerName localhost
LoadModule mpm_event_module modules/mod_mpm_event.so
LoadModule authz_core_module modules/mod_authz_core.so
LoadModule authz_host_module modules/mod_authz_host.so
LoadModule mime_module modules/mod_mime.so
LoadModule dir_module modules/mod_dir.so
LoadModule rewrite_module modules/mod_rewrite.so
LoadModule headers_module modules/mod_headers.so
User www-data
Group www-data
ErrorLog "/tmp/ws13/logs/error.log"
TypesConfig "/etc/mime.types"
EOF
cat > /tmp/ws13/neue-module.sh <<'EOF'
#!/usr/bin/env bash
# neue-module.sh ALT.conf NEU.conf
mods() { apache2 -f "$1" -t -D DUMP_MODULES 2>&1 | grep -E '_module \(' | sed 's/^ *//' | sort; }
comm -13 <(mods "$1") <(mods "$2")
EOF
chmod +x /tmp/ws13/neue-module.sh
/tmp/ws13/neue-module.sh /tmp/ws13/alt.conf /tmp/ws13/neu.conf
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
headers_module (shared)
rewrite_module (shared)
```

### Aufgabe 2: Verhalten vergleichen

Zwei Konfigurationen auf den Ports 8081 (alt) und 8082 (neu): Die neue leitet mit 301 statt 302 weiter und setzt einen Header.

```bash
cat > /tmp/ws13/alt-ng.conf <<'EOF'
daemon on;
pid /tmp/ws13/alt-ng.conf.pid;
error_log /tmp/ws13/logs/alt-ng.conf.error.log;
events {}
http {
    access_log off;
    server {
        listen 8081;
        location = /alt { return 302 /neu; }
        location = /neu { return 200 "seite\n"; }
        location = /gleich { return 200 "x\n"; }
    }
}
EOF
cat > /tmp/ws13/neu-ng.conf <<'EOF'
daemon on;
pid /tmp/ws13/neu-ng.conf.pid;
error_log /tmp/ws13/logs/neu-ng.conf.error.log;
events {}
http {
    access_log off;
    server {
        listen 8082;
        location = /alt { return 301 /neu; }
        location = /neu { add_header X-Frame-Options DENY; return 200 "seite\n"; }
        location = /gleich { return 200 "x\n"; }
    }
}
EOF
diff <(nginx -T -c /tmp/ws13/alt-ng.conf 2>/dev/null | sed -n '/^http/,$p') <(nginx -T -c /tmp/ws13/neu-ng.conf 2>/dev/null | sed -n '/^http/,$p')
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
4,6c4,6
<         listen 8081;
<         location = /alt { return 302 /neu; }
<         location = /neu { return 200 "seite\n"; }
---
>         listen 8082;
>         location = /alt { return 301 /neu; }
>         location = /neu { add_header X-Frame-Options DENY; return 200 "seite\n"; }
```

Die Prüftabelle enthält je Zeile Adresse, Statuscode und Header. Das Skript fragt beide Instanzen ab und vergleicht. Die gewollten Unterschiede stehen als `ERWARTET` in der Tabelle.

```bash
cat > /tmp/ws13/checks.tsv <<'EOF'
/alt	ERWARTET
/neu	ERWARTET
/gleich	gleich
EOF
cat > /tmp/ws13/regress.sh <<'EOF'
#!/bin/bash
while IFS=$'\t' read -r pfad soll; do
  a=$(curl -s -o /dev/null -D - http://127.0.0.1:8081$pfad | tr -d '\r' | grep -Ei '^(HTTP|X-Frame)' | tr '\n' ' ')
  b=$(curl -s -o /dev/null -D - http://127.0.0.1:8082$pfad | tr -d '\r' | grep -Ei '^(HTTP|X-Frame)' | tr '\n' ' ')
  if [ "$a" = "$b" ]; then erg=gleich; else erg=ERWARTET; fi
  if [ "$erg" = "$soll" ]; then echo "OK       $pfad ($erg)"; else echo "BEFUND   $pfad (ist: $erg, soll: $soll)"; fi
  [ "$erg" = "$soll" ] || exit 1
done < /tmp/ws13/checks.tsv
EOF
chmod +x /tmp/ws13/regress.sh
for k in alt-ng neu-ng; do nginx -c /tmp/ws13/$k.conf; done; sleep 1
/tmp/ws13/regress.sh; echo "Rückgabecode: $?"
printf '/alt\tgleich\n' > /tmp/ws13/checks.tsv
echo '--- falsche Erwartung:'; /tmp/ws13/regress.sh; echo "Rückgabecode: $?"
for k in alt-ng neu-ng; do kill $(cat /tmp/ws13/$k.conf.pid); done
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
OK       /alt (ERWARTET)
OK       /neu (ERWARTET)
OK       /gleich (gleich)
Rückgabecode: 0
--- falsche Erwartung:
BEFUND   /alt (ist: ERWARTET, soll: gleich)
Rückgabecode: 1
```

### Aufgabe 3: Rollback-Plan

Ein Plan ist Text. Vorschlag für den Wechsel von Nginx 1.24 auf eine neuere Version mit Binärwechsel im Betrieb:

1. Konfiguration und alte Programmdatei sichern; Prüfpunkt: Sicherungen vorhanden und lesbar.
2. Neue Version im Test mit `nginx -t` und der Prüftabelle prüfen; Prüfpunkt: alle Zeilen `OK`.
3. Neue Programmdatei bereitlegen, alte nicht überschreiben; Prüfpunkt: beide Dateien vorhanden.
4. Binärwechsel im Betrieb auslösen; Prüfpunkt: alter und neuer Hauptprozess laufen gleichzeitig.
5. Beobachten; Auslöser für den Rückfall: mehr als eine festgelegte Zahl Fehlerantworten.
6. Rückfall: alten Hauptprozess wieder aufnehmen und den neuen beenden; Prüfpunkt: Prüftabelle gegen den alten Stand.
7. Wenn der neue Hauptprozess nicht startet: alter Prozess läuft weiter, nichts ist umgeschaltet.

Die genauen Signale für den Binärwechsel stehen in der Nginx-Dokumentation und im Skript; sie sind hier nicht ausgeführt.

### Aufräumen

```bash
pkill -x nginx; rm -rf /tmp/ws13 && echo entfernt
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
entfernt
```

## Hinweise

- `nginx -T` liefert auch Kommentarzeilen mit Dateinamen; das `diff` zeigt deshalb zuerst die Unterschiede in den Direktiven.
- Der Plan zu Aufgabe 3 ist nicht ausgeführt, weil er einen laufenden Produktionsbetrieb voraussetzt.
- Auf einem echten System liegen die Dateien an anderen Orten (Paketstruktur).

## Kontrollfragen

1. Warum vergleichst du zusammengesetzte Konfigurationen und nicht einzelne Dateien?
2. Was steht in der Spalte `ERWARTET`?
3. Woran erkennst du, dass die Prüftabelle einen Befund meldet?
4. Was ist der Auslöser für einen Rückfall im Plan?

## Musterlösung

<details>
<summary>Musterlösung anzeigen</summary>

**Aufgabe 1:** Das Skript nennt `headers_module` und `rewrite_module`.

**Aufgabe 2:** `diff` zeigt `return 302` gegen `return 301` und den zusätzlichen Header; `regress.sh` meldet `OK` für alle drei Zeilen (`/alt` und `/neu` unterscheiden sich gewollt, `/gleich` nicht); mit falscher Erwartung `BEFUND` und Code 1.

**Aufgabe 3:** Siehe Plan oben.

**Kontrollfragen:** (1) Weil Includes die Konfiguration verteilen. (2) Ein gewollter Unterschied. (3) `BEFUND` und Rückgabecode 1. (4) Eine festgelegte Zahl Fehlerantworten.

</details>

## Erweiterungen

- Ergänze die Tabelle um eine Zeile mit einem Pfad, der 404 liefert.
- Lass `regress.sh` zusätzlich die Dauer messen.

## Quellen

- Skript: [skript.md](skript.md), Kapitel zu Modul 13, Übungsaufgaben und Lösungen.
- Handbuchseiten (`man`) der verwendeten Werkzeuge auf dem Übungssystem.
