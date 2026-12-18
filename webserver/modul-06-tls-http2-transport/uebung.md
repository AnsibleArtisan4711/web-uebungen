# Übung Modul 06: TLS, HTTP-2 und sichere Transportkonfiguration

| | |
|---|---|
| **Geschätzte Zeit** | 3 bis 4 Stunden (Schätzung) |
| **Umgebung** | siehe [werkzeuge-einrichten.md](../werkzeuge-einrichten.md) |

> [!WARNING]
> **Entwurf.** Nur in einer Übungsumgebung (VM oder Container) mit erfundenen Daten ausführen. Alle Webserver laufen als eigene Instanz mit Konfiguration unter `/tmp`; der Standarddienst des Systems wird nicht angefasst. Nie auf einem Produktivsystem ausführen. Zertifikate und Schlüssel entstehen nur zum Üben und werden nicht weiterverwendet.

## Lernziele

- Mit `openssl` eine Test-CA und ein Serverzertifikat mit SAN erzeugen und prüfen.
- Eine Nginx-Instanz mit TLS 1.2/1.3, HSTS und HTTP/2 einrichten und mit `curl` und `openssl s_client` nachweisen.
- Das Verhalten von Apache und Nginx bei einem unpassenden Schlüssel vergleichen.

## Voraussetzungen

Apache, Nginx, `openssl`, `curl`. Skript Modul 06.

## Hintergrund

TLS besteht aus **Zertifikat** (öffentlich, bindet einen Namen an einen Schlüssel), **privatem Schlüssel** (bleibt geheim auf dem Server) und einer **Zertifizierungsstelle**, die das Zertifikat beglaubigt. Browser prüfen nur den Eintrag im **SAN**, nicht den `CN`. Ein Server sollte nur TLS 1.2 und 1.3 mit ECDHE-Verfahren anbieten. Eine Test-CA genügt zum Üben; echte Zertifikate kommen von einer öffentlichen Zertifizierungsstelle.

## Grundbegriffe

| Begriff | Bedeutung |
|---|---|
| **SAN** | Liste der Namen im Zertifikat (`subjectAltName`) |
| **Kette** | Serverzertifikat plus Zwischenzertifikate bis zur Wurzel |
| **HSTS** | Header, der Browser auf HTTPS festlegt |
| **ECDHE** | Schlüsselaustausch mit Vorwärtsgeheimnis |

## Material

Arbeitsordner `/tmp/ws06`.

## Aufgabe

### Aufgabe 1: Test-CA und Zertifikat (Skript Aufgabe 6)

CA und Serverzertifikat für `test.example` und `www.test.example` (30 Tage), mit `x509` und `verify` prüfen, Ablauf in der Zukunft nachweisen.

### Aufgabe 2: Nginx mit HTTPS (Skript Aufgabe 7)

Port 8443, TLS 1.2/1.3, ECDHE-Liste, HSTS, Session-Cache, HTTP/2.

### Aufgabe 3: Apache bei unpassendem Schlüssel (Skript Aufgabe 8)

Schlüssel und Zertifikat absichtlich vertauschen und das Verhalten von `-t` und Start beobachten.

## Schritt für Schritt

*Erstellt am 18.12.2026. Befehle im Container (Ubuntu 24.04, Apache 2.4.58, Nginx 1.24.0, Python 3, OpenSSL, curl) mit eigenen Instanzen unter /tmp ausgeführt; Ausgaben stammen aus diesem Lauf. Ausgeführt wurden 6 Codeblöcke dieser Übung, alle mit dem erwarteten Rückgabewert.*

### Vorbereitung

```bash
mkdir -p /tmp/ws06/{logs,run,htdocs} && cd /tmp/ws06 && echo angelegt
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
angelegt
```

### Aufgabe 1: Test-CA und Zertifikat

Der Name muss im SAN stehen; deshalb gibt es `-addext` beim Antrag und eine Erweiterungsdatei bei der Signatur.

```bash
cd /tmp/ws06
openssl req -x509 -newkey rsa:2048 -nodes -keyout ca.key -out ca.crt -days 30 -subj "/CN=Test CA" 2>/dev/null
openssl req -newkey rsa:2048 -nodes -keyout srv.key -out srv.csr -subj "/CN=test.example" -addext "subjectAltName=DNS:test.example,DNS:www.test.example" 2>/dev/null
printf "subjectAltName=DNS:test.example,DNS:www.test.example\nextendedKeyUsage=serverAuth\n" > ext.cnf
openssl x509 -req -in srv.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out srv.crt -days 30 -extfile ext.cnf 2>&1 | tail -n 2
openssl x509 -in srv.crt -noout -subject -issuer -dates -ext subjectAltName
openssl verify -CAfile ca.crt srv.crt
openssl verify -CAfile ca.crt -attime 4102444800 srv.crt 2>&1 | tail -n 2; true
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
Certificate request self-signature ok
subject=CN = test.example
subject=CN = test.example
issuer=CN = Test CA
notBefore=Dec 18 08:05:03 2026 GMT
notAfter=Jan 17 08:05:03 2027 GMT
X509v3 Subject Alternative Name: 
    DNS:test.example, DNS:www.test.example
srv.crt: OK
error 10 at 0 depth lookup: certificate has expired
error srv.crt: verification failed
```

### Aufgabe 2: Nginx mit HTTPS

Die Datei `chain.crt` enthält das Serverzertifikat, gefolgt von der CA (hier die ganze Kette).

```bash
cd /tmp/ws06 && cat srv.crt ca.crt > chain.crt
cat > /tmp/ws06/ng.conf <<'EOF'
daemon on;
pid /tmp/ws06/ng.pid;
error_log /tmp/ws06/logs/ng.error.log;
events {}
http {
    access_log off;
    server {
        listen 8443 ssl http2;
        server_name test.example;
        ssl_certificate     /tmp/ws06/chain.crt;
        ssl_certificate_key /tmp/ws06/srv.key;
        ssl_protocols TLSv1.2 TLSv1.3;
        ssl_ciphers ECDHE+AESGCM:ECDHE+CHACHA20;
        ssl_prefer_server_ciphers off;
        ssl_session_cache shared:SSL:10m;
        ssl_session_timeout 1d;
        add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
        location / { return 200 "TLS ok $ssl_protocol $ssl_cipher $server_protocol\n"; }
    }
}
EOF
nginx -t -c /tmp/ws06/ng.conf 2>&1 | tail -n 2 && nginx -c /tmp/ws06/ng.conf; sleep 1
curl -s --noproxy '*' --cacert ca.crt --resolve test.example:8443:127.0.0.1 https://test.example:8443/
curl -sI --noproxy '*' --http2 --cacert ca.crt --resolve test.example:8443:127.0.0.1 https://test.example:8443/ | grep -iE '^HTTP|strict'
for v in tls1_2 tls1_3; do echo "== $v"; openssl s_client -connect 127.0.0.1:8443 -servername test.example -$v </dev/null 2>/dev/null | grep -E 'Protocol|Cipher is|Cipher  '; done
kill $(cat /tmp/ws06/ng.pid)
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
nginx: the configuration file /tmp/ws06/ng.conf syntax is ok
nginx: configuration file /tmp/ws06/ng.conf test is successful
TLS ok TLSv1.3 TLS_AES_256_GCM_SHA384 HTTP/2.0
HTTP/2 200 
strict-transport-security: max-age=31536000; includeSubDomains
== tls1_2
New, TLSv1.2, Cipher is ECDHE-RSA-AES256-GCM-SHA384
    Protocol  : TLSv1.2
    Cipher    : ECDHE-RSA-AES256-GCM-SHA384
== tls1_3
New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384
```

### Aufgabe 3: Apache bei unpassendem Schlüssel

Du erzeugst einen zweiten, fremden Schlüssel und trägst ihn statt `srv.key` ein. Nginx prüft beim Test, Apache beim Start.

```bash
cd /tmp/ws06 && openssl genrsa -out other.key 2048 2>/dev/null
mkdir -p /tmp/ws06/ngbad && cat > /tmp/ws06/ngbad.conf <<'EOF'
pid /tmp/ws06/ngbad.pid;
error_log /tmp/ws06/logs/ngbad.error.log;
events {}
http { server { listen 8444 ssl; ssl_certificate /tmp/ws06/srv.crt; ssl_certificate_key /tmp/ws06/other.key; } }
EOF
echo '--- nginx -t:'; nginx -t -c /tmp/ws06/ngbad.conf 2>&1 | head -n 2 | cut -c1-200
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
--- nginx -t:
2026/12/18 09:05:05 [emerg] 4900#4900: SSL_CTX_use_PrivateKey("/tmp/ws06/other.key") failed (SSL: error:05800074:x509 certificate routines::key values mismatch)
nginx: configuration file /tmp/ws06/ngbad.conf test failed
```

Dieselbe Paarung bei Apache.

```bash
cd /tmp/ws06
cat > /tmp/ws06/httpd.conf <<'EOF'
ServerRoot "/usr/lib/apache2"
DefaultRuntimeDir "/tmp/ws06/run"
PidFile "/tmp/ws06/run/httpd.pid"
Listen 127.0.0.1:8446
ServerName test.example
LoadModule mpm_event_module modules/mod_mpm_event.so
LoadModule authz_core_module modules/mod_authz_core.so
LoadModule ssl_module modules/mod_ssl.so
User www-data
Group www-data
ErrorLog "/tmp/ws06/logs/error.log"
<VirtualHost *:8446>
    ServerName test.example
    SSLEngine on
    SSLCertificateFile /tmp/ws06/srv.crt
    SSLCertificateKeyFile /tmp/ws06/other.key
</VirtualHost>
EOF
echo '--- apache2 -t:'; apache2 -f /tmp/ws06/httpd.conf -t 2>&1 | tail -n 2
echo '--- apache2 -k start:'; apache2 -f /tmp/ws06/httpd.conf -k start 2>&1 | tail -n 3 | cut -c1-220; sleep 1
echo '--- Fehlerlog:'; grep -E 'AH02565|AH00016' /tmp/ws06/logs/error.log | cut -c1-230
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
--- apache2 -t:
Syntax OK
--- apache2 -k start:
--- Fehlerlog:
[Fri Dec 18 09:05:05.232332 2026] [ssl:emerg] [pid 4906:tid 139884624975744] AH02565: Certificate and private key test.example:443:0 from /tmp/ws06/srv.crt and /tmp/ws06/other.key do not match
AH00016: Configuration Failed
```

### Aufräumen

```bash
pkill -x nginx; pkill -x apache2; rm -rf /tmp/ws06 && echo entfernt
```

*Ausgabe im Container* (Zahlen, Zeiten und Pfade können bei dir abweichen):

```text
entfernt
```

## Hinweise

- In einer Umgebung mit Proxy braucht `curl` die Option `--noproxy '*'`, sonst läuft die Anfrage nicht über die lokale Adresse.
- Die Zertifikate sind nur zum Üben; der private Schlüssel gehört bei einem echten Betrieb nie in ein Repository.
- `ssl_ciphers` gilt für TLS 1.2; TLS 1.3 hat eigene Verfahren.

## Kontrollfragen

1. Warum muss der Name im SAN stehen?
2. Welche Datei darf den Server nie verlassen?
3. Wie unterscheiden sich Apache und Nginx bei einem unpassenden Schlüssel?
4. Was bewirkt HSTS?

## Musterlösung

<details>
<summary>Musterlösung anzeigen</summary>

**Aufgabe 1:** Betreff `CN = test.example`, Aussteller `CN = Test CA`, beide Namen im SAN; `verify` meldet `OK`, mit `-attime` im Jahr 2100 `certificate has expired`.

**Aufgabe 2:** Antwort `TLS ok TLSv1.3 … HTTP/2.0`, `HTTP/2 200` und `strict-transport-security`; `s_client` verbindet mit TLS 1.2 und 1.3.

**Aufgabe 3:** Nginx meldet schon beim Test `key values mismatch`; Apache meldet beim Test `Syntax OK` und scheitert erst beim Start mit `AH02565`.

**Kontrollfragen:** (1) Browser prüfen nur das SAN. (2) Der private Schlüssel. (3) Nginx prüft beim Test, Apache erst beim Start; vor dem Neustart auf einer Ersatzinstanz probestarten. (4) Er legt Browser auf HTTPS für die angegebene Zeit fest.

</details>

## Erweiterungen

- Richte dieselbe Site mit Apache auf Port 8446 mit passendem Schlüssel ein (`Protocols h2 http/1.1`).
- Lies mit `openssl s_client -showcerts` die Kette aus und zähle die Zertifikate.

## Quellen

- Skript: [skript.md](skript.md), Kapitel zu Modul 06, Übungsaufgaben und Lösungen.
- Handbuchseiten (`man`) der verwendeten Werkzeuge auf dem Übungssystem.
