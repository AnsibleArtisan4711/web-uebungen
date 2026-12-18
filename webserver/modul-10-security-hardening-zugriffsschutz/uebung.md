# Übung Modul 10: Security Hardening und Zugriffsschutz

| | |
|---|---|
| **Geschätzte Zeit** | 3 Stunden (Schätzung) |
| **Umgebung** | siehe [werkzeuge-einrichten.md](../werkzeuge-einrichten.md) |

> [!WARNING]
> **Entwurf.** Nur in einer Übungsumgebung (VM oder Container) mit erfundenen Daten ausführen. Alle Webserver laufen als eigene Instanz mit Konfiguration unter `/tmp`; der Standarddienst des Systems wird nicht angefasst. Nie auf einem Produktivsystem ausführen. Angriffsähnliche Tests nur gegen die eigene Testinstanz.

## Lernziele

- Zugriff nach Adresse **oder** Passwort mit `satisfy any` regeln.
- Eine Ratenbegrenzung für `/login` einrichten und ihre Wirkung messen.
- Die TLS-Prüfung zum Backend (`proxy_ssl_verify`) einschalten und den Unterschied nachweisen.

## Voraussetzungen

Nginx, `curl`, `openssl`, Python 3. Skript Modul 10.

## Hintergrund

Härtung heißt: so wenig Angriffsfläche und Rechte wie möglich. Zugriffsschutz kombiniert Adresse und Passwort; mit `satisfy any` genügt eine Bedingung, mit `satisfy all` müssen beide erfüllt sein. Eine **Ratenbegrenzung** bremst Wiederholungsversuche, ihr Status ist `429`. Eine Verbindung zum Backend per `https://` ist zunächst nur verschlüsselt, nicht geprüft: Ohne `proxy_ssl_verify` akzeptiert Nginx jedes Zertifikat.

## Grundbegriffe

| Begriff | Bedeutung |
|---|---|
| **`satisfy any`** | eine von mehreren Zugriffsbedingungen genügt |
| **`limit_req`** | begrenzt Anfragen pro Zeit |
| **`burst`** | kurzer Überschuss, der noch durchgelassen wird |
| **`proxy_ssl_verify`** | prüft das Zertifikat des Backends |

## Material

Arbeitsordner `/tmp/ws10`.

## Aufgabe

### Aufgabe 1: Adresse oder Passwort (Skript Aufgabe 6)

`/verwaltung/` nur aus `10.0.0.0/8`, sonst mit Passwort.

### Aufgabe 2: Ratenbegrenzung (Skript Aufgabe 7)

`/login` mit einer Anfrage pro Sekunde, Burst 3, Status 429.

### Aufgabe 3: Backend-TLS prüfen (Skript Aufgabe 9)

Ohne und mit `proxy_ssl_verify` gegen ein Backend mit eigenem Zertifikat.

## Schritt für Schritt

*Erstellt am 18.12.2026. Befehle im Container (Ubuntu 24.04, Apache 2.4.58, Nginx 1.24.0, Python 3, OpenSSL, curl) mit eigenen Instanzen unter /tmp ausgeführt; Ausgaben stammen aus diesem Lauf. Ausgeführt wurden 6 Codeblöcke dieser Übung, alle mit dem erwarteten Rückgabewert.*

### Vorbereitung

```bash
mkdir -p /tmp/ws10/{logs,htdocs} && echo geheim > /tmp/ws10/htdocs/index.html && printf 'admin:%s\n' "$(openssl passwd -apr1 'Test-Passwort-1')" > /tmp/ws10/htpasswd && echo angelegt
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
angelegt
```

### Aufgabe 1: Adresse oder Passwort

Die Anfragen kommen von `127.0.0.1`, also **nicht** aus `10.0.0.0/8`. Ohne Passwort wird abgewiesen, mit Passwort klappt es. Eine zweite Konfiguration erlaubt `127.0.0.0/8`, dann genügt die Adresse.

```bash
cat > /tmp/ws10/ng.conf <<'EOF'
daemon on;
pid /tmp/ws10/ng.conf.pid;
error_log /tmp/ws10/logs/ng.conf.error.log;
events {}
http {
    access_log off;
    server {
        listen 8080;
        root /tmp/ws10/htdocs;
        location /verwaltung/ {
            satisfy any;
            allow 10.0.0.0/8;
            deny  all;
            auth_basic           "Verwaltung";
            auth_basic_user_file /tmp/ws10/htpasswd;
        }
    }
}
EOF
mkdir -p /tmp/ws10/htdocs/verwaltung && echo intern > /tmp/ws10/htdocs/verwaltung/index.html
nginx -c /tmp/ws10/ng.conf; sleep 1
curl -s -o /dev/null -w 'ohne Passwort: %{http_code}\n' http://127.0.0.1:8080/verwaltung/
curl -s -o /dev/null -w 'falsches Passwort: %{http_code}\n' -u admin:falsch http://127.0.0.1:8080/verwaltung/
curl -s -o /dev/null -w 'richtiges Passwort: %{http_code}\n' -u admin:Test-Passwort-1 http://127.0.0.1:8080/verwaltung/
kill $(cat /tmp/ws10/ng.conf.pid); sleep 1
sed -i 's#allow 10.0.0.0/8;#allow 127.0.0.0/8;#' /tmp/ws10/ng.conf
nginx -c /tmp/ws10/ng.conf; sleep 1
curl -s -o /dev/null -w 'mit allow 127.0.0.0/8, ohne Passwort: %{http_code}\n' http://127.0.0.1:8080/verwaltung/
kill $(cat /tmp/ws10/ng.conf.pid)
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
ohne Passwort: 401
falsches Passwort: 401
richtiges Passwort: 200
mit allow 127.0.0.0/8, ohne Passwort: 200
```

### Aufgabe 2: Ratenbegrenzung

Die Zone verfolgt Adressen; `burst=3 nodelay` lässt kurz einige Anfragen mehr durch, danach kommt `429`.

```bash
cat > /tmp/ws10/rate.conf <<'EOF'
daemon on;
pid /tmp/ws10/rate.conf.pid;
error_log /tmp/ws10/logs/rate.conf.error.log;
events {}
http {
    access_log off;
    limit_req_zone $binary_remote_addr zone=login:1m rate=1r/s;
    limit_req_status 429;
    server {
        listen 8081;
        location = /login {
            root /tmp/ws10/htdocs;
            limit_req zone=login burst=3 nodelay;
        }
    }
}
EOF
echo ok > /tmp/ws10/htdocs/login
nginx -c /tmp/ws10/rate.conf; sleep 1
for i in $(seq 1 10); do curl -s -o /dev/null -w '%{http_code} ' http://127.0.0.1:8081/login; done; echo
sleep 2
echo 'nach 2 Sekunden Pause:'; for i in 1 2 3; do curl -s -o /dev/null -w '%{http_code} ' http://127.0.0.1:8081/login; done; echo
grep -c 'limiting requests' /tmp/ws10/logs/rate.conf.error.log
kill $(cat /tmp/ws10/rate.conf.pid)
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
200 200 200 200 429 429 429 429 429 429 
nach 2 Sekunden Pause:
200 200 429 
7
```

### Aufgabe 3: Backend-TLS prüfen

Als Backend dient ein zweiter Nginx mit einem selbst ausgestellten Zertifikat für `backend.internal`. Zuerst erzeugst du CA und Zertifikat.

```bash
cd /tmp/ws10
openssl req -x509 -newkey rsa:2048 -nodes -keyout ca.key -out ca.crt -days 30 -subj '/CN=Intern CA' 2>/dev/null
openssl req -newkey rsa:2048 -nodes -keyout b.key -out b.csr -subj '/CN=backend.internal' -addext 'subjectAltName=DNS:backend.internal' 2>/dev/null
printf 'subjectAltName=DNS:backend.internal\n' > ext.cnf
openssl x509 -req -in b.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out b.crt -days 30 -extfile ext.cnf 2>/dev/null
cat > /tmp/ws10/back.conf <<'EOF'
daemon on;
pid /tmp/ws10/back.conf.pid;
error_log /tmp/ws10/logs/back.conf.error.log;
events {}
http {
    access_log off;
    server {
        listen 8444 ssl;
        ssl_certificate     /tmp/ws10/b.crt;
        ssl_certificate_key /tmp/ws10/b.key;
        location / { return 200 "backend ok\n"; }
    }
}
EOF
nginx -c /tmp/ws10/back.conf; sleep 1; echo 'Backend gestartet'
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
Backend gestartet
```

Erster Proxy **ohne** Prüfung (nur `https://`), zweiter **mit** `proxy_ssl_verify`. Der dritte Versuch nennt keine passende CA und scheitert.

```bash
cat /dev/null
cat > /tmp/ws10/p1.conf <<'EOF'
daemon on;
pid /tmp/ws10/p1.conf.pid;
error_log /tmp/ws10/logs/p1.conf.error.log;
events {}
http {
    access_log off;
    server {
        listen 8082;
        location / { proxy_pass https://127.0.0.1:8444/; }
    }
}
EOF
cat > /tmp/ws10/p2.conf <<'EOF'
daemon on;
pid /tmp/ws10/p2.conf.pid;
error_log /tmp/ws10/logs/p2.conf.error.log;
events {}
http {
    access_log off;
    server {
        listen 8083;
        location / {
            proxy_pass https://backend.internal:8444/;
            proxy_ssl_verify              on;
            proxy_ssl_trusted_certificate /tmp/ws10/ca.crt;
            proxy_ssl_name                backend.internal;
            proxy_ssl_server_name         on;
            resolver 127.0.0.1;
        }
    }
}
EOF
cat > /tmp/ws10/p3.conf <<'EOF'
daemon on;
pid /tmp/ws10/p3.conf.pid;
error_log /tmp/ws10/logs/p3.conf.error.log;
events {}
http {
    access_log off;
    server {
        listen 8084;
        location / {
            proxy_pass https://127.0.0.1:8444/;
            proxy_ssl_verify              on;
            proxy_ssl_trusted_certificate /tmp/ws10/ca.crt;
        }
    }
}
EOF
for k in p1 p3; do nginx -c /tmp/ws10/$k.conf; done; sleep 1
printf 'ohne Prüfung (8082): '; curl -s http://127.0.0.1:8082/
printf 'mit Prüfung, IP statt Name (8084): '; curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8084/
grep -o 'upstream SSL certificate[^,]*' /tmp/ws10/logs/p3.conf.error.log | head -n 1
for k in p1 p3; do kill $(cat /tmp/ws10/$k.conf.pid); done
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
ohne Prüfung (8082): backend ok
mit Prüfung, IP statt Name (8084): 502
upstream SSL certificate does not match "127.0.0.1" while SSL handshaking to upstream
```

### Aufräumen

```bash
pkill -x nginx; rm -rf /tmp/ws10 && echo entfernt
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
entfernt
```

## Hinweise

- `return` wird in Nginx schon in der Rewrite-Phase ausgeführt, also **vor** `limit_req`; in einem Test mit `return 200` würde nie begrenzt. Deshalb liefert die Übung eine Datei aus.
- Die Ratenbegrenzung zählt je Verbindungsadresse; hinter einem Lastverteiler sieht Nginx nur dessen Adresse (siehe `set_real_ip_from`).
- `proxy_ssl_verify` braucht ein Zertifikat, dessen SAN zum Namen passt; eine reine IP-Adresse scheitert ohne passenden SAN-Eintrag.
- Das Zertifikat in dieser Übung ist nur zum Üben bestimmt.

## Kontrollfragen

1. Worin unterscheiden sich `satisfy any` und `satisfy all`?
2. Warum gibt `burst=3 nodelay` anfangs mehrere `200`?
3. Warum ist `proxy_pass https://…` ohne `proxy_ssl_verify` „verschlüsselt, aber nicht gesichert“?
4. Welches Risiko birgt eine zu weite Vertrauensliste bei `set_real_ip_from`?

## Musterlösung

<details>
<summary>Musterlösung anzeigen</summary>

**Aufgabe 1:** Ohne Passwort 401, mit falschem 401, mit richtigem 200; mit `allow 127.0.0.0/8` genügt die Adresse (200).

**Aufgabe 2:** Etwa vier `200` (eine Anfrage plus Burst), danach `429`; nach zwei Sekunden Pause sind wieder zwei Anfragen frei (200 200 429); das Fehlerlog meldet die begrenzten Anfragen.

**Aufgabe 3:** Ohne Prüfung antwortet das Backend; mit Prüfung und IP-Adresse scheitert die Verbindung (502) mit einer Zertifikatsmeldung im Fehlerlog.

**Kontrollfragen:** (1) Eine Bedingung gegen beide. (2) Der Burst lässt kurz mehr durch. (3) Ein Angreifer im Netz könnte sich als Backend ausgeben. (4) Ein Angreifer könnte seine Adresse über einen gefälschten Header vortäuschen.

</details>

## Erweiterungen

- Prüfe, dass `p2` (mit Namen) zwar die Prüfung besteht, aber `backend.internal` aufgelöst werden muss (Eintrag in `/etc/hosts`).
- Ergänze Sicherheits-Header mit `always` und prüfe `curl -I`.

## Quellen

- Skript: [skript.md](skript.md), Kapitel zu Modul 10, Übungsaufgaben und Lösungen.
- Handbuchseiten (`man`) der verwendeten Werkzeuge auf dem Übungssystem.
