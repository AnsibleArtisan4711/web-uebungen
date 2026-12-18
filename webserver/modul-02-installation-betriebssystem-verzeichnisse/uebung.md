# Übung Modul 02: Installation, Betriebssystemintegration und Verzeichnisstruktur

| | |
|---|---|
| **Geschätzte Zeit** | 2 bis 3 Stunden (Schätzung) |
| **Umgebung** | siehe [werkzeuge-einrichten.md](../werkzeuge-einrichten.md) |

> [!WARNING]
> **Entwurf.** Nur in einer Übungsumgebung (VM oder Container) mit erfundenen Daten ausführen. Alle Webserver laufen als eigene Instanz mit Konfiguration unter `/tmp`; der Standarddienst des Systems wird nicht angefasst. Nie auf einem Produktivsystem ausführen.

## Lernziele

- Eine zweite, unabhängige Apache-Instanz mit eigenen PID-, Log- und Laufzeitdateien bauen.
- Ein systemd-Drop-in für Prozessgrenzen schreiben und erklären.
- Eine Nginx-Site im Debian-Stil (`sites-available`/`sites-enabled`) anlegen und prüfen.
- Rechte-Fehler mit `namei -l` finden.

## Voraussetzungen

Apache und Nginx als Pakete, `curl`, `ss`. Skript Modul 02.

## Hintergrund

Die Paketformen unterscheiden sich: Debian und Ubuntu verteilen die Konfiguration auf Dateien mit `a2enmod`/`a2ensite` und `sites-enabled`, RHEL-Systeme nutzen `conf.d`. Entscheidend ist die **Verzeichnisstruktur**: `ServerRoot` ist die Basis aller relativen Pfade, und Rechte entlang des gesamten Pfades entscheiden, ob der Serverprozess eine Datei lesen darf. Eine zweite Instanz mit eigenen Pfaden ist der sicherste Übungsweg.

## Grundbegriffe

| Begriff | Bedeutung |
|---|---|
| **`ServerRoot`** | Basisverzeichnis für relative Pfade |
| **Drop-in** | Ergänzungsdatei zu einer systemd-Unit, die das Paket nicht überschreibt |
| **`sites-enabled`** | Verzeichnis mit Verknüpfungen auf aktive Sites (Debian-Stil) |
| **`namei -l`** | zeigt die Rechte jedes Verzeichnisses eines Pfades |

## Material

Arbeitsordner `/tmp/ws02`.

## Aufgabe

### Aufgabe 1: Zweite Apache-Instanz (Skript Aufgabe 7)

Port 8082 nur auf Loopback, Dokumentenverzeichnis `/tmp/ws02/htdocs`, MPM `event`, kein Verzeichnislisting; prüfen, starten, abrufen, mit `ss` den Port zeigen.

### Aufgabe 2: Nginx-Site im Debian-Stil (Skript Aufgabe 8)

Site `intern.test` mit `allow 10.0.0.0/8`, in `sites-available` anlegen, per Verknüpfung aktivieren, prüfen.

### Aufgabe 3: systemd-Drop-in (Skript Aufgabe 6)

Drop-in mit `LimitNOFILE=65535` schreiben; die Befehle sind im Container nicht ausführbar.

### Aufgabe 4: Rechtefehler suchen

Mit `namei -l` das fehlende Ausführungsrecht eines Verzeichnisses finden.

## Schritt für Schritt

*Erstellt am 18.12.2026. Befehle im Container (Ubuntu 24.04, Apache 2.4.58, Nginx 1.24.0, Python 3, OpenSSL, curl) mit eigenen Instanzen unter /tmp ausgeführt; Ausgaben stammen aus diesem Lauf. Ausgeführt wurden 7 Codeblöcke dieser Übung, alle mit dem erwarteten Rückgabewert.*

### Vorbereitung

```bash
mkdir -p /tmp/ws02/{htdocs,logs,run} && echo '<h1>Instanz 2</h1>' > /tmp/ws02/htdocs/index.html && echo angelegt
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
angelegt
```

### Aufgabe 1: Zweite Apache-Instanz

Die Konfiguration unterscheidet sich von der Standardinstanz in allen Pfaden. `Options -Indexes` verbietet das Verzeichnislisting; es wirkt nur zusammen mit dem Modul `autoindex`, das ein Listing erzeugen würde (ohne dieses Modul gäbe es für ein Verzeichnis ohne `index.html` einen 404).

```bash
cat > /tmp/ws02/httpd.conf <<'EOF'
ServerRoot "/usr/lib/apache2"
DefaultRuntimeDir "/tmp/ws02/run"
PidFile "/tmp/ws02/run/httpd.pid"
Listen 127.0.0.1:8082
ServerName localhost
LoadModule mpm_event_module modules/mod_mpm_event.so
LoadModule authz_core_module modules/mod_authz_core.so
LoadModule authz_host_module modules/mod_authz_host.so
LoadModule mime_module modules/mod_mime.so
LoadModule dir_module modules/mod_dir.so
LoadModule autoindex_module modules/mod_autoindex.so
User www-data
Group www-data
ErrorLog "/tmp/ws02/logs/error.log"
TypesConfig "/etc/mime.types"
DocumentRoot "/tmp/ws02/htdocs"
<Directory "/tmp/ws02/htdocs">
    Require all granted
    Options -Indexes
</Directory>
EOF
apache2 -f /tmp/ws02/httpd.conf -t
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
Syntax OK
```

Starte die Instanz, rufe die Seite ab, prüfe mit `ss` den lauschenden Port und stoppe wieder.

```bash
apache2 -f /tmp/ws02/httpd.conf -k start; sleep 1
curl -s http://127.0.0.1:8082/
ss -ltn | grep 8082
mkdir -p /tmp/ws02/htdocs/leer
curl -s -o /dev/null -w 'Verzeichnis ohne index.html: %{http_code}\n' http://127.0.0.1:8082/leer/
apache2 -f /tmp/ws02/httpd.conf -k stop
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
<h1>Instanz 2</h1>
LISTEN 0      511        127.0.0.1:8082       0.0.0.0:*          
Verzeichnis ohne index.html: 403
```

### Aufgabe 2: Nginx-Site im Debian-Stil

Die Übung baut das Debian-Muster unter einem eigenen Präfix nach: `sites-available` enthält die Datei, `sites-enabled` die Verknüpfung, die Hauptdatei bindet `sites-enabled/*` ein.

```bash
mkdir -p /tmp/ws02/ng/{sites-available,sites-enabled} /srv/intern-test
cat > /tmp/ws02/ng/sites-available/intern.conf <<'EOF'
server {
    listen 8083;
    server_name intern.test;
    root /srv/intern-test;
    index index.html;

    allow 10.0.0.0/8;
    deny all;
}
EOF
ln -s /tmp/ws02/ng/sites-available/intern.conf /tmp/ws02/ng/sites-enabled/intern.conf
cat > /tmp/ws02/ng/nginx.conf <<'EOF'
pid /tmp/ws02/ng/nginx.pid;
error_log /tmp/ws02/ng/error.log;
events {}
http {
    access_log off;
    include /tmp/ws02/ng/sites-enabled/*;
}
EOF
nginx -t -c /tmp/ws02/ng/nginx.conf
ls -l /tmp/ws02/ng/sites-enabled
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
nginx: the configuration file /tmp/ws02/ng/nginx.conf syntax is ok
nginx: configuration file /tmp/ws02/ng/nginx.conf test is successful
total 0
lrwxrwxrwx 1 root root 40 Dec 18 09:04 intern.conf -> /tmp/ws02/ng/sites-available/intern.conf
```

Zum Test startest du Nginx kurz: Ein Zugriff von `127.0.0.1` liegt nicht in `10.0.0.0/8` und wird mit 403 abgewiesen.

```bash
echo '<h1>intern</h1>' > /srv/intern-test/index.html
nginx -c /tmp/ws02/ng/nginx.conf -g 'daemon on;'; sleep 1
curl -s -o /dev/null -w 'von 127.0.0.1: %{http_code}\n' http://127.0.0.1:8083/
nginx -c /tmp/ws02/ng/nginx.conf -s stop; sleep 1
rm -rf /srv/intern-test
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
von 127.0.0.1: 403
2026/12/18 09:04:50 [notice] 4346#4346: signal process started
```

### Aufgabe 3: systemd-Drop-in

Auf einem System mit systemd legst du das Drop-in so an. Die Befehle ändern den echten Dienst und sind deshalb im Container nicht ausgeführt worden.

```bash
sudo systemctl edit nginx
# im Editor eintragen und speichern:
[Service]
LimitNOFILE=65535
# neu starten, damit der Prozess die Grenze bekommt
sudo systemctl restart nginx
systemctl cat nginx
grep "open files" /proc/$(cat /run/nginx.pid)/limits
```

*[nicht ausgeführt]* Im Container läuft kein systemd und kein Systemdienst `nginx`.

Erwartet nach dem Neustart: `Max open files 65535 65535 files`. Ein `restart` ist nötig, weil Prozessgrenzen beim Start gesetzt werden; zusätzlich braucht Nginx `worker_rlimit_nofile`.

### Aufgabe 4: Rechtefehler suchen

Das Verzeichnis `intern` hat kein Ausführungsrecht für andere. Der Webserver-Benutzer kommt nicht hindurch.

```bash
mkdir -p /tmp/ws02/srv/intern && echo pdf > /tmp/ws02/srv/intern/daten.pdf
chmod 755 /tmp/ws02/srv /tmp/ws02 && chmod 700 /tmp/ws02/srv/intern
namei -l /tmp/ws02/srv/intern/daten.pdf
su -s /bin/sh www-data -c 'cat /tmp/ws02/srv/intern/daten.pdf' 2>&1 || true
chmod 711 /tmp/ws02/srv/intern
su -s /bin/sh www-data -c 'cat /tmp/ws02/srv/intern/daten.pdf' 2>&1 || true
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
f: /tmp/ws02/srv/intern/daten.pdf
drwxr-xr-x root root /
drwxrwxrwt root root tmp
drwxr-xr-x root root ws02
drwxr-xr-x root root srv
drwx------ root root intern
-rw-r--r-- root root daten.pdf
cat: /tmp/ws02/srv/intern/daten.pdf: Permission denied
pdf
```

### Aufräumen

```bash
rm -rf /tmp/ws02 && echo entfernt
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
entfernt
```

## Hinweise

- Pfade und Befehle gelten für Debian und Ubuntu; unter RHEL liegen Module in `/usr/lib64/httpd/modules` und Konfigurationen in `conf.d`.
- Das Verzeichnis `/srv/intern-test` legt die Übung nur kurz an und entfernt es wieder.
- `nginx -s reload` wirkt auf den laufenden Prozess, `-t` nur auf die Datei.

## Kontrollfragen

1. Warum braucht ein Verzeichnis das Ausführungsrecht, damit der Webserver Dateien darin lesen kann?
2. Welche Datei legt `systemctl edit` an, und warum ist ein Drop-in besser als eine Änderung der Paket-Unit?
3. Warum genügt für `LimitNOFILE` kein `reload`?
4. Wie aktivierst du eine Nginx-Site im Debian-Stil?

## Musterlösung

<details>
<summary>Musterlösung anzeigen</summary>

**Aufgabe 1:** `Syntax OK`, die Seite `<h1>Instanz 2</h1>`, `ss` zeigt `127.0.0.1:8082`; ein Verzeichnis ohne `index.html` liefert 403, weil `-Indexes` gilt.

**Aufgabe 2:** `nginx -t` meldet `successful`; der Zugriff von 127.0.0.1 liefert 403.

**Aufgabe 3:** Das Drop-in liegt in `/etc/systemd/system/nginx.service.d/override.conf`; Prozessgrenzen gelten erst nach `restart`.

**Aufgabe 4:** Ohne `x` auf `intern` scheitert `cat` mit `Permission denied`; nach `chmod 711` klappt es.

**Kontrollfragen:** (1) Zum Durchlaufen eines Verzeichnisses ist `x` nötig. (2) `override.conf`; Paketupdates überschreiben die Unit, nicht das Drop-in. (3) Prozessgrenzen werden beim Start gesetzt. (4) Datei in `sites-available`, Verknüpfung in `sites-enabled`, dann `nginx -t` und Neuladen.

</details>

## Erweiterungen

- Setze `worker_rlimit_nofile` in der Nginx-Konfiguration und erkläre das Zusammenspiel mit `LimitNOFILE`.
- Lege eine dritte Apache-Instanz auf Port 8084 an und lass beide gleichzeitig laufen.

## Quellen

- Skript: [skript.md](skript.md), Kapitel zu Modul 02, Übungsaufgaben und Lösungen.
- Handbuchseiten (`man`) der verwendeten Werkzeuge auf dem Übungssystem.
