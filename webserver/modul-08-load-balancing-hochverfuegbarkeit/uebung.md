# Übung Modul 08: Load Balancing, Hochverfügbarkeit und Traffic Steering

| | |
|---|---|
| **Geschätzte Zeit** | 3 Stunden (Schätzung) |
| **Umgebung** | siehe [werkzeuge-einrichten.md](../werkzeuge-einrichten.md) |

> [!WARNING]
> **Entwurf.** Nur in einer Übungsumgebung (VM oder Container) mit erfundenen Daten ausführen. Alle Webserver laufen als eigene Instanz mit Konfiguration unter `/tmp`; der Standarddienst des Systems wird nicht angefasst. Nie auf einem Produktivsystem ausführen.

## Lernziele

- Einen `upstream`-Block mit Gewichten, `least_conn` und Reserve bauen und die Verteilung zählen.
- Eine Canary-Auswahl per Header mit `map` einrichten.
- Den Verkehr per `reload` umschalten, ohne laufende Anfragen zu verlieren.

## Voraussetzungen

Nginx, Python 3, `curl`. Skript Modul 08.

## Hintergrund

Ein Lastverteiler erhöht **Kapazität**, **Ausfallsicherheit** hängt davon ab, was bei einem Ausfall passiert. `weight` verteilt nach Gewicht, `backup` springt nur bei Ausfall der anderen ein, `down` nimmt einen Server aus der Rotation, ohne die Zeile zu löschen. Mit einer **Canary-Auswahl** (`map` auf einen Header) testest du eine neue Version zuerst an wenigen Anfragen; das Umschalten geschieht per Konfigurationsänderung und sanftem `reload`.

## Grundbegriffe

| Begriff | Bedeutung |
|---|---|
| **`upstream`** | Gruppe von Backends |
| **`least_conn`** | bevorzugt den Server mit den wenigsten Verbindungen |
| **`backup`** | Reserve, nur bei Ausfall der anderen |
| **Canary** | neue Version für wenige Anfragen |

## Material

Arbeitsordner `/tmp/ws08`; drei Backends auf 9001–9003.

## Aufgabe

### Aufgabe 1: Gewichte, `least_conn`, Reserve (Skript Aufgabe 6)

Drei Server (Gewicht 2, 1, Reserve), Zählschleife über 100 Anfragen.

### Aufgabe 2: Canary (Skript Aufgabe 7)

`X-Canary: 1` führt zu Grün; danach Gesamtumschaltung per `reload`.

## Schritt für Schritt

*Erstellt am 18.12.2026. Befehle im Container (Ubuntu 24.04, Apache 2.4.58, Nginx 1.24.0, Python 3, OpenSSL, curl) mit eigenen Instanzen unter /tmp ausgeführt; Ausgaben stammen aus diesem Lauf. Ausgeführt wurden 6 Codeblöcke dieser Übung, alle mit dem erwarteten Rückgabewert.*

### Vorbereitung

```bash
mkdir -p /tmp/ws08/logs
cat > /tmp/ws08/backend.py <<'EOF'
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
for p in 9001:eins 9002:zwei 9003:reserve; do nohup python3 /tmp/ws08/backend.py ${p%%:*} ${p##*:} > /dev/null 2>&1 & done
sleep 1; for p in 9001 9002 9003; do curl -s http://127.0.0.1:$p/ | head -n 1; done
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
eins
zwei
reserve
```

### Aufgabe 1: Gewichte, `least_conn`, Reserve

```bash
cat > /tmp/ws08/ng.conf <<'EOF'
daemon on;
pid /tmp/ws08/ng.conf.pid;
error_log /tmp/ws08/logs/ng.conf.error.log;
events {}
http {
    access_log off;
    upstream shop {
        least_conn;
        server 127.0.0.1:9001 weight=2;
        server 127.0.0.1:9002;
        server 127.0.0.1:9003 backup;
    }
    server {
        listen 8080;
        location /shop/ { proxy_pass http://shop/; }
    }
}
EOF
nginx -t -c /tmp/ws08/ng.conf 2>&1 | tail -n 1 && nginx -c /tmp/ws08/ng.conf; sleep 1
for i in $(seq 1 100); do curl -s http://127.0.0.1:8080/shop/x | head -1; done | sort | uniq -c
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
nginx: configuration file /tmp/ws08/ng.conf test is successful
     67 eins
     33 zwei
```

Fällt `eins` aus, übernimmt zuerst `zwei`; erst wenn beide ausfallen, antwortet die Reserve.

```bash
pkill -f 'backend.py 9001'; sleep 1
for i in $(seq 1 20); do curl -s http://127.0.0.1:8080/shop/x | head -1; done | sort | uniq -c
pkill -f 'backend.py 9002'; sleep 1
for i in $(seq 1 10); do curl -s http://127.0.0.1:8080/shop/x | head -1; done | sort | uniq -c
kill $(cat /tmp/ws08/ng.conf.pid)
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
     20 zwei
     10 reserve
```

### Aufgabe 2: Canary

Blau ist Standard (Port 9001), Grün (Port 9002) bekommt Anfragen mit `X-Canary: 1`. Zuerst starten wir die beiden Backends neu.

```bash
nohup python3 /tmp/ws08/backend.py 9001 blau > /dev/null 2>&1 &
nohup python3 /tmp/ws08/backend.py 9002 gruen > /dev/null 2>&1 &
sleep 1
cat > /tmp/ws08/canary.conf <<'EOF'
daemon on;
pid /tmp/ws08/canary.conf.pid;
error_log /tmp/ws08/logs/canary.conf.error.log;
events {}
http {
    access_log off;
    upstream blue  { server 127.0.0.1:9001; }
    upstream green { server 127.0.0.1:9002; }
    map $http_x_canary $pool { default blue; "1" green; }
    server {
        listen 8081;
        location /app/ { proxy_pass http://$pool; }
    }
}
EOF
nginx -t -c /tmp/ws08/canary.conf 2>&1 | tail -n 1 && nginx -c /tmp/ws08/canary.conf; sleep 1
echo 'ohne Header:'; curl -s http://127.0.0.1:8081/app/x | head -n 1
echo 'mit X-Canary: 1:'; curl -s -H 'X-Canary: 1' http://127.0.0.1:8081/app/x | head -n 1
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
nginx: configuration file /tmp/ws08/canary.conf test is successful
ohne Header:
blau
mit X-Canary: 1:
gruen
```

Umschalten: `default green;` setzen, prüfen, sanft neu laden. Während des Neuladens läuft eine Schleife mit 40 Anfragen; es darf keine ausfallen.

```bash
( for i in $(seq 1 40); do curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8081/app/x; sleep 0.05; done > /tmp/ws08/schleife.txt ) &
SCHLEIFE=$!
sleep 0.5
sed -i 's/default blue;/default green;/' /tmp/ws08/canary.conf
nginx -t -c /tmp/ws08/canary.conf 2>&1 | tail -n 1 && nginx -c /tmp/ws08/canary.conf -s reload
wait $SCHLEIFE
echo "Antworten insgesamt: $(wc -l < /tmp/ws08/schleife.txt), davon 200: $(grep -c 200 /tmp/ws08/schleife.txt)"
curl -s http://127.0.0.1:8081/app/x | head -n 1
kill $(cat /tmp/ws08/canary.conf.pid)
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
nginx: configuration file /tmp/ws08/canary.conf test is successful
2026/12/18 09:05:17 [notice] 5375#5375: signal process started
Antworten insgesamt: 40, davon 200: 40
gruen
```

### Aufräumen

```bash
pkill -f 'ws08/backend.py'; pkill -x nginx; rm -rf /tmp/ws08 && echo entfernt
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
entfernt
```

## Hinweise

- Die Gewichte gelten bei `least_conn` nur ungefähr, weil kurze Anfragen schnell enden.
- Ein `reload` ist graceful: Alte Arbeitsprozesse beenden laufende Anfragen.
- `down` nimmt einen Server aus der Rotation, ohne die Zeile zu löschen.

## Kontrollfragen

1. Worin unterscheiden sich Kapazität und Ausfallsicherheit?
2. Wann springt der `backup`-Server ein?
3. Wie wählt die `map` das Ziel?
4. Warum gehen beim `reload` keine Anfragen verloren?

## Musterlösung

<details>
<summary>Musterlösung anzeigen</summary>

**Aufgabe 1:** Etwa zwei Drittel der Anfragen gehen an `eins`, ein Drittel an `zwei`, keine an `reserve`; fällt `eins` aus, antwortet `zwei`, fallen beide aus, antwortet `reserve`.

**Aufgabe 2:** Ohne Header `blau`, mit Header `gruen`; nach dem Umschalten antwortet ohne Header `gruen`, alle 40 Anfragen der Schleife liefern 200.

**Kontrollfragen:** (1) Kapazität ist Durchsatz, Ausfallsicherheit das Verhalten bei Ausfall. (2) Wenn alle anderen Server ausgefallen sind. (3) Über den Wert des Headers `X-Canary`. (4) Alte Arbeitsprozesse arbeiten laufende Anfragen ab.

</details>

## Erweiterungen

- Setze an `eins` `down` und prüfe, dass es keine Anfragen mehr bekommt.
- Ersetze `least_conn` durch `ip_hash` und teste, warum hinter einem Proxy alle Besucher beim selben Server landen können.

## Quellen

- Skript: [skript.md](skript.md), Kapitel zu Modul 08, Übungsaufgaben und Lösungen.
- Handbuchseiten (`man`) der verwendeten Werkzeuge auf dem Übungssystem.
