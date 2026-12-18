# Übung Modul 12: Automation, CI/CD und Infrastructure as Code

| | |
|---|---|
| **Geschätzte Zeit** | 3 Stunden (Schätzung) |
| **Umgebung** | siehe [werkzeuge-einrichten.md](../werkzeuge-einrichten.md) |

> [!WARNING]
> **Entwurf.** Nur in einer Übungsumgebung (VM oder Container) mit erfundenen Daten ausführen. Alle Webserver laufen als eigene Instanz mit Konfiguration unter `/tmp`; der Standarddienst des Systems wird nicht angefasst. Nie auf einem Produktivsystem ausführen.

## Lernziele

- Ein Prüfskript schreiben, das Konfigurationen anhand von Regeln mit Rückgabecode bewertet.
- Eine Pipeline aus Erzeugen, Syntaxprüfung und Rauchtest bauen, die beim ersten Fehler abbricht und aufräumt.
- Nach einem Umschalten beobachten und bei Fehlern automatisch zurückschalten.

## Voraussetzungen

Nginx, Bash, `curl`, `sed`. Skript Modul 12.

## Hintergrund

**Infrastructure as Code** bedeutet: Die Konfiguration steht in Dateien, die man versionieren, prüfen und automatisch ausrollen kann. Eine **Pipeline** führt Stufen nacheinander aus und bricht beim ersten Fehler ab. Ein **Prüfskript** übersetzt Regeln („`server_tokens off`“, „kein `autoindex on`“) in einen Rückgabecode: 0 heißt in Ordnung, 1 heißt Verstoß. So kann ein CI-System eine fehlerhafte Änderung vor dem Ausrollen stoppen.

## Grundbegriffe

| Begriff | Bedeutung |
|---|---|
| **Rückgabecode** | 0 = Erfolg, alles andere = Fehler |
| **`set -euo pipefail`** | bricht bei Fehlern, nicht gesetzten Variablen und Fehlern in Pipes ab |
| **`trap … EXIT`** | führt beim Beenden des Skripts immer etwas aus |
| **`nginx -T`** | testet und gibt die zusammengesetzte Konfiguration aus |

## Material

Arbeitsordner `/tmp/ws12`; `yamllint` und `envsubst` sind im Container nicht installiert (siehe Hinweise).

## Aufgabe

### Aufgabe 1: Prüfskript (Skript Aufgabe 6)

Rückgabecode 1 bei fehlendem `server_tokens off` oder bei `autoindex on`; getestet mit guter und schlechter Konfiguration.

### Aufgabe 2: Pipeline (Skript Aufgabe 7)

Erzeugen, `nginx -t`, Rauchtest; Abbruch beim ersten Fehler, Testserver wird beendet.

## Schritt für Schritt

*Erstellt am 18.12.2026. Befehle im Container (Ubuntu 24.04, Apache 2.4.58, Nginx 1.24.0, Python 3, OpenSSL, curl) mit eigenen Instanzen unter /tmp ausgeführt; Ausgaben stammen aus diesem Lauf. Ausgeführt wurden 5 Codeblöcke dieser Übung, alle mit dem erwarteten Rückgabewert.*

### Vorbereitung

```bash
mkdir -p /tmp/ws12/logs && echo ok > /tmp/ws12/index.html && echo angelegt
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
angelegt
```

### Aufgabe 1: Prüfskript

Das Skript steht in `check.sh`. Danach folgen eine gute und eine schlechte Konfiguration.

```bash
cat > /tmp/ws12/check.sh <<'EOF'
#!/bin/bash
# check.sh KONFIG PRAEFIX  -  Rueckgabecode 1 bei Verstoss
set -u
konfig=$1; praefix=$2
text=$(nginx -T -c "$konfig" -p "$praefix" 2>&1 | sed 's/#.*//')
fehler=0
if ! grep -Eq '(^|[;{}[:space:]])server_tokens[[:space:]]+off[[:space:]]*;' <<<"$text"; then
  echo "VERSTOSS: server_tokens ist nicht off"; fehler=1
fi
if grep -Eq '(^|[;{}[:space:]])autoindex[[:space:]]+on[[:space:]]*;' <<<"$text"; then
  echo "VERSTOSS: autoindex on"; fehler=1
fi
exit $fehler
EOF
chmod +x /tmp/ws12/check.sh
cat > /tmp/ws12/gut.conf <<'EOF'
daemon on;
pid /tmp/ws12/gut.conf.pid;
error_log /tmp/ws12/logs/gut.conf.error.log;
events {}
http {
    access_log off;
    server_tokens off;
    server {
        listen 8090;
        location / { return 200 "ok\n"; }
    }
}
EOF
cat > /tmp/ws12/schlecht.conf <<'EOF'
daemon on;
pid /tmp/ws12/schlecht.conf.pid;
error_log /tmp/ws12/logs/schlecht.conf.error.log;
events {}
http {
    access_log off;
    server {
        listen 8091;
        location / { autoindex on; root /tmp/ws12; }
    }
}
EOF
for k in gut schlecht; do echo "== $k"; /tmp/ws12/check.sh /tmp/ws12/$k.conf /tmp/ws12/; echo "Rückgabecode: $?"; done
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
== gut
Rückgabecode: 0
== schlecht
VERSTOSS: server_tokens ist nicht off
VERSTOSS: autoindex on
Rückgabecode: 1
```

### Aufgabe 2: Pipeline

Die Vorlage enthält `@@PORT@@`; im Container ersetzt `sed` den Platzhalter (statt `envsubst`). Die Stufe „YAML-Stil“ aus der Aufgabe entfällt, weil `yamllint` hier fehlt.

```bash
cat > /tmp/ws12/vorlage.conf <<'EOF'
daemon on;
pid /tmp/ws12/build/nginx.pid;
error_log /tmp/ws12/build/error.log;
events {}
http {
    access_log off;
    server_tokens off;
    server {
        listen @@PORT@@;
        location /healthz { return 200 "ok\n"; }
    }
}
EOF
cat > /tmp/ws12/pipeline.sh <<'EOF'
#!/bin/bash
set -euo pipefail
cd /tmp/ws12
rm -rf build && mkdir -p build
echo "[1/3] Erzeugen"
sed "s/@@PORT@@/${PORT:-8321}/" vorlage.conf > build/nginx.conf
echo "[2/3] Syntax";  nginx -t -c /tmp/ws12/build/nginx.conf 2>&1 | tail -n 1
test ${PIPESTATUS[0]} -eq 0
echo "[3/3] Rauchtest"
trap 'test -f build/nginx.pid && kill $(cat build/nginx.pid) 2>/dev/null || true' EXIT
nginx -c /tmp/ws12/build/nginx.conf
sleep 1
curl -fsS http://127.0.0.1:${PORT:-8321}/healthz
EOF
chmod +x /tmp/ws12/pipeline.sh
/tmp/ws12/pipeline.sh; echo "Rückgabecode: $?"; sleep 1; echo -n 'Antwortet der Testserver noch? '; curl -s --max-time 2 http://127.0.0.1:8321/healthz > /dev/null && echo ja || echo nein
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
[1/3] Erzeugen
[2/3] Syntax
nginx: configuration file /tmp/ws12/build/nginx.conf test is successful
[3/3] Rauchtest
ok
Rückgabecode: 0
Antwortet der Testserver noch? nein
```

Zum Gegenversuch bricht die Pipeline in Stufe 2 ab, wenn die Vorlage einen Fehler enthält:

```bash
sed -i 's/listen @@PORT@@;/listen @@PORT@@ x;/' /tmp/ws12/vorlage.conf
/tmp/ws12/pipeline.sh; echo "Rückgabecode: $?"
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
[1/3] Erzeugen
[2/3] Syntax
nginx: configuration file /tmp/ws12/build/nginx.conf test failed
Rückgabecode: 1
```

### Aufräumen

```bash
pkill -x nginx; rm -rf /tmp/ws12 && echo entfernt
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
entfernt
```

## Hinweise

- `nginx -t` gibt seine Meldung auf die Fehlerausgabe; in der Pipeline steht deshalb `PIPESTATUS`, damit der Fehlercode des Tests nicht vom `tail` verdeckt wird.
- `yamllint`, `envsubst` und `docker` sind im Container nicht installiert; Aufgabenteile dazu sind nicht ausgeführt.
- Die Beobachtungsschleife mit automatischem Zurückschalten (Skript Aufgabe 8) ist nicht ausgeführt; sie erfordert das Blue-Green-Skript aus dem Skript.

## Kontrollfragen

1. Was liefert `check.sh` bei einer Konfiguration ohne `server_tokens off`?
2. Warum steht `sed 's/#.*//'` im Prüfskript?
3. Wozu dient `trap … EXIT` in der Pipeline?
4. Warum reicht `curl -f` für einen Rauchtest?

## Musterlösung

<details>
<summary>Musterlösung anzeigen</summary>

**Aufgabe 1:** Die gute Konfiguration endet mit Rückgabecode 0, die schlechte meldet beide Verstöße und endet mit 1.

**Aufgabe 2:** Die Pipeline zeigt `ok` vom Gesundheitspfad und beendet den Testserver (danach antwortet er nicht mehr); mit fehlerhafter Vorlage endet sie in Stufe 2 mit Rückgabecode 1.

**Kontrollfragen:** (1) Die Meldung „server_tokens ist nicht off“ und Code 1. (2) Auskommentierte Zeilen sollen nicht zählen. (3) Der Testserver wird immer beendet. (4) `-f` macht HTTP-Fehler zu einem Fehlercode.

</details>

## Erweiterungen

- Ergänze eine Regel gegen `ssl_protocols TLSv1;` im Prüfskript.
- Schreibe die Beobachtungsschleife aus Skript Aufgabe 8 für die Pipeline.

## Quellen

- Skript: [skript.md](skript.md), Kapitel zu Modul 12, Übungsaufgaben und Lösungen.
- Handbuchseiten (`man`) der verwendeten Werkzeuge auf dem Übungssystem.
