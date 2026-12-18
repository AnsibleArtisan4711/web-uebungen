# Übung Modul 04: Module, MPMs und dynamische Inhalte

| | |
|---|---|
| **Geschätzte Zeit** | 3 Stunden (Schätzung) |
| **Umgebung** | siehe [werkzeuge-einrichten.md](../werkzeuge-einrichten.md) |

> [!WARNING]
> **Entwurf.** Nur in einer Übungsumgebung (VM oder Container) mit erfundenen Daten ausführen. Alle Webserver laufen als eigene Instanz mit Konfiguration unter `/tmp`; der Standarddienst des Systems wird nicht angefasst. Nie auf einem Produktivsystem ausführen.

## Lernziele

- Eine Apache-Instanz mit `event`-MPM bauen, die ein CGI-Skript ausführt.
- Zwei Ausgabefilter (Textersetzung und gzip) einrichten und ihre Wirkung mit `curl` nachweisen.
- Ein Skript schreiben, das MPM und Prozesszahl meldet.

## Voraussetzungen

Apache 2.4 mit den Modulen `cgid`, `filter`, `deflate`, `substitute` (bei Debian/Ubuntu Teil des Pakets), `curl`, `zcat`. Skript Modul 04.

## Hintergrund

Apache ist ein Baukasten: Jede Funktion ist ein **Modul**, und ein **MPM** bestimmt die Verarbeitung der Verbindungen. **CGI** startet pro Anfrage ein Programm, das zuerst Kopfzeilen, dann eine Leerzeile und danach den Inhalt ausgibt. **Ausgabefilter** verändern die Antwort auf dem Weg zum Client, zum Beispiel durch Ersetzen von Text oder Komprimierung. Wichtig ist die Prüfreihenfolge bei Fehlern: Syntaxtest, Modulliste, Fehlerlog.

## Grundbegriffe

| Begriff | Bedeutung |
|---|---|
| **MPM** | Verarbeitungsmodell des Servers (`event`, `worker`, `prefork`) |
| **CGI** | Schnittstelle: Programm wird je Anfrage gestartet und liefert Kopfzeilen, Leerzeile, Inhalt |
| **`ScriptAlias`** | bildet eine URL auf ein Verzeichnis mit ausführbaren Skripten ab |
| **Ausgabefilter** | verändert die Antwort vor der Auslieferung (`SUBSTITUTE`, `DEFLATE`) |

## Material

Arbeitsordner `/tmp/ws04`.

## Aufgabe

### Aufgabe 1: CGI mit `event`-MPM (Skript Aufgabe 6)

Instanz auf Port 8070, Skript `/cgi/info.sh` gibt Methode, Query und Client-Adresse aus.

### Aufgabe 2: Zwei Filter (Skript Aufgabe 8)

`Testserver` durch `Produktion` ersetzen und gzip einschalten; beides mit `curl` nachweisen.

### Aufgabe 3: `mpm-bericht.sh` (Skript Aufgabe 9)

Aktives MPM und Prozesszahl melden, Exit-Status 1 wenn nicht `event`.

## Schritt für Schritt

*Erstellt am 18.12.2026. Befehle im Container (Ubuntu 24.04, Apache 2.4.58, Nginx 1.24.0, Python 3, OpenSSL, curl) mit eigenen Instanzen unter /tmp ausgeführt; Ausgaben stammen aus diesem Lauf. Ausgeführt wurden 7 Codeblöcke dieser Übung, alle mit dem erwarteten Rückgabewert.*

### Vorbereitung

```bash
mkdir -p /tmp/ws04/{cgi,htdocs,logs,run} && echo '<html><body>Testserver läuft. Dies ist eine ausreichend lange Zeile, damit sich die Komprimierung lohnt: '$(printf 'abc %.0s' $(seq 1 200))'</body></html>' > /tmp/ws04/htdocs/f.html && echo angelegt
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
angelegt
```

### Aufgabe 1: CGI mit `event`-MPM

Das Skript muss ausführbar sein und mit einem Kopf (`Content-Type`) und einer Leerzeile beginnen.

```bash
cat > /tmp/ws04/cgi/info.sh <<'EOF'
#!/bin/bash
echo "Content-Type: text/plain"
echo
echo "Methode: $REQUEST_METHOD"
echo "Query:   $QUERY_STRING"
echo "Client:  $REMOTE_ADDR"
EOF
chmod 755 /tmp/ws04/cgi/info.sh
cat > /tmp/ws04/cgi.conf <<'EOF'
ServerRoot "/usr/lib/apache2"
DefaultRuntimeDir "/tmp/ws04/run"
PidFile "/tmp/ws04/run/httpd.pid"
Listen 127.0.0.1:8070
ServerName localhost
LoadModule mpm_event_module modules/mod_mpm_event.so
LoadModule authz_core_module modules/mod_authz_core.so
LoadModule authz_host_module modules/mod_authz_host.so
LoadModule mime_module modules/mod_mime.so
LoadModule dir_module modules/mod_dir.so
LoadModule cgid_module modules/mod_cgid.so
LoadModule alias_module modules/mod_alias.so
User www-data
Group www-data
ErrorLog "/tmp/ws04/logs/error.log"
TypesConfig "/etc/mime.types"
ScriptAlias "/cgi/" "/tmp/ws04/cgi/"
<Directory "/tmp/ws04/cgi">
    Require all granted
</Directory>
DocumentRoot "/tmp/ws04/htdocs"
<Directory "/tmp/ws04/htdocs">
    Require all granted
</Directory>
EOF
apache2 -f /tmp/ws04/cgi.conf -t
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
Syntax OK
```

Starte die Instanz und rufe das Skript auf. Danach nimmst du das Ausführungsrecht weg und siehst den Fehler im Fehlerlog.

```bash
apache2 -f /tmp/ws04/cgi.conf -k start; sleep 1
curl -s 'http://127.0.0.1:8070/cgi/info.sh?a=1'
chmod 644 /tmp/ws04/cgi/info.sh
curl -s -o /dev/null -w 'ohne x-Recht: %{http_code}\n' http://127.0.0.1:8070/cgi/info.sh
grep -E 'AH01241|exec of' /tmp/ws04/logs/error.log | tail -n 2 | cut -c1-200
chmod 755 /tmp/ws04/cgi/info.sh
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
Methode: GET
Query:   a=1
Client:  127.0.0.1
ohne x-Recht: 500
[Fri Dec 18 09:04:58.272904 2026] [cgid:error] [pid 4616:tid 140439631284096] (13)Permission denied: AH01241: exec of '/tmp/ws04/cgi/info.sh' failed
```

### Aufgabe 2: Zwei Filter

Die Konfiguration lädt `filter`, `deflate` und `substitute`. Der Filter `SUBSTITUTE` läuft vor `DEFLATE`, weil er zuerst deklariert ist.

```bash
apache2 -f /tmp/ws04/cgi.conf -k stop; sleep 1
cat > /tmp/ws04/filter.conf <<'EOF'
ServerRoot "/usr/lib/apache2"
DefaultRuntimeDir "/tmp/ws04/run"
PidFile "/tmp/ws04/run/httpd.pid"
Listen 127.0.0.1:8070
ServerName localhost
LoadModule mpm_event_module modules/mod_mpm_event.so
LoadModule authz_core_module modules/mod_authz_core.so
LoadModule authz_host_module modules/mod_authz_host.so
LoadModule mime_module modules/mod_mime.so
LoadModule dir_module modules/mod_dir.so
LoadModule filter_module     modules/mod_filter.so
LoadModule deflate_module    modules/mod_deflate.so
LoadModule substitute_module modules/mod_substitute.so
User www-data
Group www-data
ErrorLog "/tmp/ws04/logs/error.log"
TypesConfig "/etc/mime.types"
DocumentRoot "/tmp/ws04/htdocs"
<Directory "/tmp/ws04/htdocs">
    Require all granted
</Directory>
<Location "/">
    AddOutputFilterByType SUBSTITUTE text/html
    Substitute "s/Testserver/Produktion/n"
    AddOutputFilterByType DEFLATE text/html
</Location>
EOF
apache2 -f /tmp/ws04/filter.conf -t
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
Syntax OK
```

Prüfe beide Filter: den ersetzten Text (ohne gzip), dann die Kodierung und die übertragene Größe mit gzip.

```bash
apache2 -f /tmp/ws04/filter.conf -k start; sleep 1
curl -s http://127.0.0.1:8070/f.html | cut -c1-40
curl -s -D - -o /tmp/ws04/f.gz -H 'Accept-Encoding: gzip' http://127.0.0.1:8070/f.html | grep -iE 'content-encoding|vary'
zcat /tmp/ws04/f.gz | cut -c1-40
echo "Bytes unkomprimiert: $(curl -s http://127.0.0.1:8070/f.html | wc -c), gzip: $(wc -c < /tmp/ws04/f.gz)"
apache2 -f /tmp/ws04/filter.conf -k stop
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
<html><body>Produktion läuft. Dies ist 
Vary: Accept-Encoding
Content-Encoding: gzip
<html><body>Produktion läuft. Dies ist 
Bytes unkomprimiert: 921, gzip: 136
```

### Aufgabe 3: `mpm-bericht.sh`

`apache2ctl -V` nennt das MPM in der Zeile `Server MPM`. Das Skript zählt Prozesse mit genau dem Namen `apache2`.

```bash
cat > /tmp/ws04/mpm-bericht.sh <<'EOF'
#!/bin/bash
# mpm-bericht.sh -- aktives MPM und Prozesszahl melden
CTL="${HTTPD_CTL:-apache2ctl}"
BIN="${HTTPD_PROC:-apache2}"
mpm=$("$CTL" -V 2>/dev/null | awk -F': *' '/Server MPM/ {print $2}')
anz=$(pgrep -c -x "$BIN" || true)
echo "MPM: ${mpm:-unbekannt}"
echo "Prozesse ($BIN): ${anz:-0}"
[ "$mpm" = "event" ] || { echo "Warnung: nicht event" >&2; exit 1; }
EOF
chmod +x /tmp/ws04/mpm-bericht.sh
/tmp/ws04/mpm-bericht.sh; echo "Rückgabewert: $?"
HTTPD_CTL=/bin/false /tmp/ws04/mpm-bericht.sh; echo "Rückgabewert: $?"
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
MPM: event
Prozesse (apache2): 1
Rückgabewert: 0
MPM: unbekannt
Prozesse (apache2): 1
Warnung: nicht event
Rückgabewert: 1
```

### Aufräumen

```bash
apache2 -f /tmp/ws04/filter.conf -k stop 2>/dev/null; pkill -x apache2; rm -rf /tmp/ws04 && echo entfernt
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
httpd (no pid file) not running
entfernt
```

## Hinweise

- `chmod 755` am Skript ist Pflicht; sonst `AH01241 exec of … failed` und 500.
- Ohne `Content-Type` und Leerzeile meldet das Fehlerlog `malformed header from script`.
- Die Prozesszahl schwankt, weil das event-MPM beim Start mehrere Prozesse anlegt.

## Kontrollfragen

1. Warum liefert ein CGI-Skript 500, wenn es nur `Hallo` ausgibt?
2. Wozu dient `Vary: Accept-Encoding`?
3. Warum steht der Filter `SUBSTITUTE` vor `DEFLATE`?
4. Was meldet `mpm-bericht.sh`, wenn das MPM nicht `event` ist?

## Musterlösung

<details>
<summary>Musterlösung anzeigen</summary>

**Aufgabe 1:** Die Antwort enthält `Methode: GET`, `Query: a=1`, `Client: 127.0.0.1`; ohne Ausführungsrecht 500 mit `AH01241`.

**Aufgabe 2:** Ohne gzip steht `Produktion`; mit gzip erscheinen `Content-Encoding: gzip` und `Vary: Accept-Encoding`, die übertragenen Bytes sind deutlich weniger.

**Aufgabe 3:** `MPM: event`, Rückgabewert 0; mit unbrauchbarem `apache2ctl` `unbekannt` und Rückgabewert 1.

**Kontrollfragen:** (1) Es fehlt der Kopf mit Leerzeile. (2) Es sagt Caches, dass die Antwort von `Accept-Encoding` abhängt. (3) Ersetzen wirkt auf Klartext; danach wird komprimiert. (4) Eine Warnung und Rückgabewert 1.

</details>

## Erweiterungen

- Aktiviere `Options +IncludesNOEXEC` und eine `.shtml`-Seite mit `include virtual` (Skript Aufgabe 7).
- Setze `ServerLimit 3`, `ThreadsPerChild 20`, `MaxRequestWorkers 100` und lies die Warnung `AH00515`.

## Quellen

- Skript: [skript.md](skript.md), Kapitel zu Modul 04, Übungsaufgaben und Lösungen.
- Handbuchseiten (`man`) der verwendeten Werkzeuge auf dem Übungssystem.
