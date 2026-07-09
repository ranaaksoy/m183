# KN03: Verschlüsselung & Kryptographie – Abgabe

**Name:** _[hier eintragen]_
**EC2-IP:** `44.193.210.20` (Aufgaben A, C, D, E) / `172.31.12.20` (interne IP)
**Datum:** 09.07.2026

---

## A) Brute-Force-Angriff auf ein Web-Login

Für diese Aufgabe wurde eine bewusst verwundbare Login-App auf meiner EC2-Instanz erstellt. Die App läuft in einem Docker-Container und ist über Port `80` im Browser erreichbar.

Das Ziel dieser Aufgabe war es zu zeigen, wie ein Brute-Force-Angriff gegen ein Web-Login funktioniert. Dabei werden automatisch viele Passwörter ausprobiert, bis das richtige Passwort gefunden wird.

Die App ist absichtlich unsicher, weil es kein **Rate-Limiting** und keinen **Account-Lockout** gibt. Dadurch kann ein Angreifer beliebig viele Login-Versuche durchführen.

### Schritt 1 – Port 80 freigeben

Zuerst wurde in AWS die Security Group `m183-sg` angepasst. Unter **Inbound rules** wurde eine Regel für HTTP hinzugefügt.

Die Regel wurde so gesetzt:

```text
Type: HTTP
Protocol: TCP
Port range: 80
Source: My IP
```

### Login-Seite (vor dem Angriff)

![Login-Seite mit Fehler](<Bildschirmfoto 2026-07-09 um 21.34.21.png>)

Ein Login-Versuch mit falschem Passwort zeigt `Ungültiger Benutzername oder Passwort.` – **keine Sperre, kein Rate-Limiting** sichtbar.

### Brute-Force-Script – Ausgabe

![Brute-Force-Ausgabe](<Bildschirmfoto 2026-07-09 um 21.34.30.png>)

Das Script fand das Passwort `sunshine` nach **13 Versuchen in 0.05 Sekunden**.

### Login mit gefundenem Passwort – erfolgreich

![Login erfolgreich](<Bildschirmfoto 2026-07-09 um 21.34.56.png>)

### Antworten

**1. Wie viele Versuche/Sekunden? Hochrechnung auf 1 Mio. bzw. rockyou.txt (14 Mio.)?**
Gemessen wurden **13 Versuche in 0.05 s**, das entspricht einer Rate von rund **260 Requests/Sekunde**. Bei einer Liste mit 1 Million Einträgen würde ein vollständiger Durchlauf im ungünstigsten Fall ca. `1'000'000 / 260 ≈ 3'850 s ≈ 64 Minuten` dauern. Mit der echten `rockyou.txt` (14 Mio. Einträge) wären es im ungünstigsten Fall `14'000'000 / 260 ≈ 53'850 s ≈ ca. 15 Stunden` – liegt das Passwort früh in der Liste (wie hier bei `sunshine`), geht es aber weiterhin sehr schnell.

**2. Zwei technische Massnahmen gegen den Angriff:**
- **Rate-Limiting** – z. B. maximal 5 Login-Versuche pro Minute pro IP-Adresse.
- **Account-Lockout** – temporäre Sperre des Kontos nach mehreren Fehlversuchen (alternativ ein CAPTCHA nach z. B. 3 Fehlversuchen).

Diese Massnahmen fehlen im PHP-Code laut Kommentar bewusst (`// SICHERHEITSLÜCKE: Kein Rate-Limiting, kein Account-Lockout`).

**3. Warum ist `sunshine` schwach?**
Weil es ein **Wörterbuch-Wort** ist, das in gängigen Passwortlisten vorkommt – wie hier gezeigt, wurde es innerhalb von Millisekunden gefunden. Entscheidend für Passwortsicherheit ist nicht der „Eindruck" von Komplexität, sondern **Länge + Zufälligkeit** (also: kommt es in keiner Wortliste vor).

---

## B) AES-256 symmetrische Verschlüsselung

### Skript-Ausgabe

![AES-Ausgabe](<Bildschirmfoto 2026-07-09 um 21.36.08.png>)

```
Klartext:        Dies ist eine geheime Nachricht fuer M183!
Schlüssel (hex):  f73e1bcb22406c4318989b49ded8888471d5cf261f6e2f16598282c3b79cc729
Nonce (hex):      fbe713b11c5d5095ee0994fa
Ciphertext (hex): 4a95ad5bbc34f0763958a3e72f2da6ffe25f09470f47ce568834b9b0757b1ad63ca881fd6840f67f5b9f2ea8d475c7d2e4b283dd6cf23c53280f
Ciphertext-Länge: 58 Bytes

Entschlüsselt:    Dies ist eine geheime Nachricht fuer M183!

Manipulations-Test:
→ GCM-Modus hat die Manipulation erkannt!
```

### Antworten

**1. Was ist ein Nonce und warum muss er neu generiert werden?**
Ein Nonce ("Number used once") ist ein Wert, der **pro Verschlüsselung nur einmal** verwendet werden darf. Er wird zusammen mit dem Schlüssel genutzt, um den Keystream zu erzeugen. Würde derselbe Nonce mit demselben Schlüssel zweimal verwendet, könnte ein Angreifer durch XOR-Vergleich zweier Ciphertexte den Keystream extrahieren – die Vertraulichkeit wäre komplett gebrochen.

**2. DES (56 Bit) vs. AES-256 (256 Bit) – Brute-Force-Resistenz:**
DES hat 2^56 ≈ 7,2 · 10^16 mögliche Schlüssel – mit moderner Hardware in Stunden bis Tagen durchprobierbar. AES-256 hat 2^256 mögliche Schlüssel, eine so gigantische Zahl, dass sie mit der gesamten heute verfügbaren Rechenleistung praktisch nie vollständig durchprobiert werden kann.

**3. Was zeigt der Manipulations-Test? Vorteil von GCM ggü. CBC?**
Der Test zeigt, dass ein einzelnes verändertes Byte im Ciphertext dazu führt, dass die Entschlüsselung mit einem Fehler abbricht – GCM erkennt die Manipulation sofort (bestätigt durch `→ GCM-Modus hat die Manipulation erkannt!`). AES-CBC bietet **nur** Vertraulichkeit, keine Integritätsprüfung – manipulierte Ciphertexte würden dort unbemerkt "entschlüsselt". GCM liefert **Vertraulichkeit + Integrität in einem Schritt** (Authenticated Encryption).

---

## C) PKI-Zertifikatskette mit OpenSSL

![PKI-Kette Terminal](image.png)

Relevanter Ausschnitt:
```
Certificate request self-signature ok
subject=C=CH, ST=Zuerich, O=TBZ-M183, CN=44.193.210.20
        Issuer: C=CH, ST=Zuerich, O=TBZ-M183-CA, CN=M183 Root CA
        Validity
            Not Before: Jul  9 19:41:07 2026 GMT
            Not After : Jul  9 19:41:07 2027 GMT
        Subject: C=CH, ST=Zuerich, O=TBZ-M183, CN=44.193.210.20
        Public Key Algorithm: rsaEncryption (2048 bit)
        Signature Algorithm: sha256WithRSAEncryption
server/server.crt: OK
```

Die Zertifikatskette wurde erfolgreich verifiziert (`server/server.crt: OK`).

### Antworten

**1. Selbstsigniertes vs. CA-signiertes Zertifikat:**
Bei einem **selbstsignierten** Zertifikat sind Aussteller und Inhaber identisch – niemand Drittes bürgt für die Identität. Ein **CA-signiertes** Zertifikat wird von einer Zertifizierungsstelle geprüft und signiert; Browser vertrauen dieser CA, weil ihr Root-Zertifikat im Trust-Store installiert ist. Hier ist gut sichtbar: `Issuer` (M183 Root CA) unterscheidet sich vom `Subject` (44.193.210.20) – das Server-Zertifikat wurde also von der eigenen CA signiert, nicht selbstsigniert.

**2. Was enthält ein CSR und wozu dient er?**
Ein CSR enthält den **öffentlichen Schlüssel** des Antragstellers sowie Identitätsangaben (CN = hier die EC2-IP, Organisation, Land) – aber **nicht** den privaten Schlüssel. Er ist der „Antrag" an die CA, die die Angaben prüft und darauf basierend ein signiertes Zertifikat ausstellt.

**3. Warum vertraut der Browser dem Zertifikat trotzdem nicht?**
Weil die selbst erstellte **Root CA (`M183 Root CA`) nicht im vertrauenswürdigen Zertifikatsspeicher** des Betriebssystems/Browsers eingetragen ist – siehe Aufgabe D, wo genau diese Warnung auftritt.

---

## D) Nginx mit TLS konfigurieren

### Zertifikatswarnung im Browser

![Zertifikatswarnung](<Bildschirmfoto 2026-07-09 um 21.49.36.png>)

`NET::ERR_CERT_AUTHORITY_INVALID` – der Browser kennt/vertraut der `M183 Root CA` nicht.

### Seite nach "Weiter zu..."

![TLS-Seite geladen](<Bildschirmfoto 2026-07-09 um 21.49.09.png>)

Die Seite wird über **HTTPS** ausgeliefert (`M183 KN03 – TLS funktioniert!`). Die falsch dargestellten Sonderzeichen (`â€"`, `Ã¼`) entstehen, weil der `Content-Type`-Header in der Nginx-Konfiguration kein `charset=utf-8` mitgibt – ein kleiner, aber typischer Konfigurationsdetail, der die TLS-Funktion selbst nicht beeinträchtigt.

### Zertifikat-Dialog

```
Ausgestellt für:  CN = 44.193.210.20, O = TBZ-M183
Ausgestellt von:  CN = M183 Root CA, O = TBZ-M183-CA
Gültig:           09.07.2026 – 09.07.2027
```

![alt text](<Bildschirmfoto 2026-07-09 um 21.49.30.png>)

### Antworten

**1. Welche Informationen zeigt der Zertifikat-Dialog? Was wurde selbst definiert?**
Sichtbar sind: **Common Name (CN)**, **Organisation**, **Aussteller (Issuer)**, **Gültigkeitszeitraum** und **SHA-256-Fingerabdrücke**. Selbst definiert wurden in Aufgabe C: der CN (`44.193.210.20`), die Organisation (`TBZ-M183`), das Land, die Gültigkeitsdauer (365 Tage) sowie der Issuer (die eigene `M183 Root CA`).

**2. Warum erscheint trotzdem eine Sicherheitswarnung?**
Weil die eigene Root CA nicht im Trust-Store des Betriebssystems/Browsers als vertrauenswürdig eingetragen ist – technisch ist das Zertifikat korrekt aufgebaut (siehe `openssl verify: OK` in Aufgabe C), der Browser kennt aber nur „echte" öffentliche CAs wie Let's Encrypt oder DigiCert.

**3. Wie funktioniert hybride Verschlüsselung bei diesem Setup?**
Beim Verbindungsaufbau (TLS-Handshake) tauschen Client und Server per **asymmetrischer Kryptographie** (RSA/ECDHE, hier via das RSA-2048-Server-Zertifikat aus Aufgabe C) einen gemeinsamen, zufälligen **Session Key** aus. Danach wird die eigentliche Kommunikation (der HTML-Inhalt „TLS funktioniert!") **symmetrisch** mit AES verschlüsselt übertragen – asymmetrisch nur für den Schlüsselaustausch, symmetrisch für die eigentlichen Daten, da das deutlich performanter ist.

---

## E) HTTP vs. HTTPS – Traffic live mitlesen

### Schritt 1 – nmap-Scan

![nmap-Ausgabe](<Bildschirmfoto 2026-07-09 um 21.55.00.png>)

```
PORT    STATE SERVICE  VERSION
22/tcp  open  ssh      OpenSSH 10.2p1 Ubuntu 2ubuntu3.2 (Ubuntu Linux; protocol 2.0)
80/tcp  open  http     Apache httpd 2.4.67 ((Debian))
443/tcp open  ssl/http nginx 1.31.2
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel
```

### Schritt 2/3 – curl-Requests

![curl-Befehl](<Bildschirmfoto 2026-07-09 um 22.08.06.png>)

```bash
curl -s -o /dev/null -k -X POST http://44.193.210.20/ -d "username=admin&password=sunshine"
```

### tcpdump-Mitschnitt

![tcpdump-Ausgabe](<Bildschirmfoto 2026-07-09 um 22.03.37.png>)

> **Hinweis:** Der vorliegende Screenshot zeigt vor allem die **TCP-Handshake- und Verbindungsabbau-Pakete** (SYN, FIN/ACK) sowie IP-/Port-Header-Informationen — keine ASCII-lesbaren Nutzdaten mit `username=`/`password=`. Für die vollständige Abgabe von Schritt 2 (Port 80, Klartext-Payload sichtbar) sollte zusätzlich der Moment des eigentlichen POST-Requests im `tcpdump`-Fenster erfasst werden (die Zeile mit `POST / HTTP/1.1` gefolgt von `username=admin&password=sunshine` im Klartext). Falls dieser Screenshot bereits existiert, bitte ergänzen; ansonsten Schritt 2 kurz wiederholen und dabei den Moment des `curl`-Aufrufs im `tcpdump`-Fenster mitschneiden.

### Antworten

**1. Was zeigt nmap? Welche Info erhält ein Angreifer vor der ersten Anfrage an die App?**
nmap zeigt die **offenen Ports** (22, 80, 443) sowie die **erkannten Dienste inklusive Versionsnummern** (Apache 2.4.67, nginx 1.31.2, OpenSSH 10.2p1). Ein Angreifer erfährt damit bereits vor jeder Interaktion mit der Anwendung, **welche Software mit welcher Version** läuft – das ermöglicht eine gezielte Suche nach bekannten Schwachstellen (CVEs) für genau diese Versionen.

**2. Was ist im tcpdump-Output auf Port 80 sichtbar?**
Grundsätzlich ist der komplette HTTP-Request im **Klartext** sichtbar, inklusive der Zeile `username=admin&password=sunshine` – Benutzername und Passwort stehen unverschlüsselt im Payload (siehe Hinweis oben zur Vollständigkeit des Screenshots).

**3. Was müsste ein Angreifer in einem realen Netzwerk tun, um mitzulesen?**
Er müsste sich aktiv in den Übertragungsweg einklinken, z. B. via **ARP-Spoofing** (sich als Gateway ausgeben, um Traffic über den eigenen Rechner umzuleiten) oder durch Kontrolle eines Netzwerkknotens (offenes WLAN, kompromittierter Router) – klassisches **Man-in-the-Middle**.

**4. Unterschied Port 80 vs. Port 443 im tcpdump-Output?**
Bei Port 80 ist lesbarer ASCII-Text sichtbar, bei Port 443 (siehe Screenshot oben) nur binäre, zufällig wirkende Bytes des TLS-Handshakes bzw. verschlüsselter Nutzdaten – kein Benutzername, kein Passwort erkennbar.

**5. Was passiert beim TLS-Handshake vor der Datenübertragung?**
Client und Server einigen sich auf TLS-Version und Cipher-Suite, der Server sendet sein Zertifikat (aus Aufgabe C/D), der Client verifiziert es und beide leiten per asymmetrischer Kryptographie (ECDHE) einen gemeinsamen **symmetrischen Session Key** ab. Erst danach werden die Nutzdaten mit diesem Key (AES) verschlüsselt übertragen – hybride Verschlüsselung wie in Aufgabe D beschrieben.

**6. Warum bleiben IP-Adressen trotz Verschlüsselung sichtbar?**
IP-Adressen stehen im **Header der IP-Pakete (Netzwerkschicht)**, nicht im verschlüsselten Payload (Anwendungsschicht). TLS verschlüsselt nur die Nutzdaten oberhalb des Transport-Layers – Router und Switches müssen Quelle/Ziel-IP weiterhin lesen können, um das Paket zuzustellen. Das ist auch im Screenshot erkennbar: IPs wie `ip-172-31-12-20.ec2.internal` und `adsl-178-38-67-240.adslplus.ch` bleiben lesbar, obwohl der restliche Inhalt verschlüsselt ist.

---

## F) Hash-Funktionen: MD5 cracken mit Python

### Schritt 3 – erster Angriff (20 Wörter)

![Erster Crack-Versuch](<Bildschirmfoto 2026-07-09 um 22.12.33.png>)

```
Ziel-Hashes:  6
Wörterbuch:   20 Einträge
------------------------------------------
  ✓  dave        0d107d09f5bbe40cade3de5c71e9e9b7  →  'letmein'
  ✓  bob         8621ffdbc5698829397d97767ac13db3  →  'dragon'
  ✓  carol       f25a2fc72690b780b2a14e140ef6a9e0  →  'iloveyou'
  ✓  alice       0571749e2ac330a7455809c6b0e7af90  →  'sunshine'
------------------------------------------
Geknackt: 4/6 | Zeit: 0.1 ms
Hashes/Sekunde: 191,521
```

4 von 6 Passwörtern wurden sofort geknackt; **eve** und **frank** blieben (noch) unentdeckt.

### Schritt 4 – Warum ist frank sicher?

![frank md5sum-Check](<Bildschirmfoto 2026-07-09 um 22.16.34.png>)

```bash
echo -n "correcthorsebatterystaple" | md5sum
# e9f5bd2bae1c70770ff8c6e6cf2d7b76
```

Der Hash stimmt exakt mit franks Hash überein – franks Passwort ist also `correcthorsebatterystaple`.

### Schritt 5 – erweiterte Wortliste (30 Wörter)

![Erweiterter Angriff](<Bildschirmfoto 2026-07-09 um 22.16.57.png>)

```
Wörterbuch:   30 Einträge
------------------------------------------
  ✓  dave    → 'letmein'
  ✓  bob     → 'dragon'
  ✓  carol   → 'iloveyou'
  ✓  alice   → 'sunshine'
------------------------------------------
Geknackt: 4/6 | Zeit: 0.1 ms
```

Auch mit den 10 zusätzlichen Wörtern (`starwars`, `football`, `baseball`, `princess`, `abc123`, `passw0rd1`, `liverpool`, `qwertyuiop`, `654321`, `mustang`) wurden **keine neuen Passwörter** gefunden – `eve` und `frank` bleiben ungeknackt, da ihre Passwörter offensichtlich nicht in gängigen Wortlisten stehen.

### Schritt 6 – MD5 vs. scrypt

![MD5 vs scrypt](<Bildschirmfoto 2026-07-09 um 22.20.17.png>)

```
MD5:            1,518,191 Hashes/Sekunde
scrypt:              20.1 Hashes/Sekunde

MD5 ist 75,449x schneller als scrypt.

rockyou.txt (14 Mio. Einträge) cracken:
  Mit MD5:    9.2 Sekunden
  Mit scrypt: 193 Stunden
```

### Antworten (Schritt 4)

**1. Welche Passwörter wurden geknackt, welche nicht? Unterschied zu franks Passwort?**
Geknackt: `dave → letmein`, `bob → dragon`, `carol → iloveyou`, `alice → sunshine`. Nicht geknackt: `eve` und `frank`. Der entscheidende Unterschied: Die geknackten Passwörter sind **kurze, gängige Wörterbuchwörter**, die in praktisch jeder Standard-Wortliste vorkommen. Franks Passwort (`correcthorsebatterystaple`) ist dagegen **lang (26 Zeichen) und eine ungewöhnliche Wortkombination**, die in keiner gängigen Wortliste steht – es ist nicht "härter" zu hashen, aber praktisch nicht per Wörterbuch-Angriff auffindbar.

**2. Hochrechnung: Wie lange würde derselbe Angriff mit rockyou.txt (14 Mio.) dauern?**
Gemessen wurden **191'521 Hashes/Sekunde** (Schritt 3) bzw. **1'518'191 Hashes/Sekunde** (Schritt 6, reine MD5-Berechnung ohne I/O-Overhead). Bei rund 1,5 Mio. Hashes/Sekunde würde das Prüfen von 14 Mio. Passwörtern ca. `14'000'000 / 1'518'191 ≈ 9.2 Sekunden` dauern (exakt der in Schritt 6 gemessene Wert) – MD5 ist so schnell, dass selbst eine 700'000-mal grössere Wortliste kein nennenswertes Hindernis darstellt.

**3. Welche zwei Massnahmen aus KN04 machen gestohlene Hashes unbrauchbar?**
- **Salting** – ein zufälliger, pro Passwort einzigartiger Wert wird vor dem Hashen angehängt. Dadurch sind vorberechnete Wortlisten/Rainbow-Tables wirkungslos, und identische Passwörter erzeugen unterschiedliche Hashes.
- **Langsamer, speicherintensiver Algorithmus** (z. B. **Argon2ID**, scrypt, bcrypt) statt eines schnellen Hash wie MD5. Der Geschwindigkeitsunterschied ist enorm: Laut Messung ist MD5 **75'449× schneller** als scrypt – ein Angriff, der mit MD5 9.2 Sekunden dauert, würde mit scrypt **193 Stunden (über 8 Tage)** benötigen.

---

## Zusammenfassung der Nachweise

| Aufgabe | Nachweis vorhanden | Bemerkung |
|---|---|---|
| A | ✅ vollständig | Security Group, Fehlversuch, Brute-Force-Log, erfolgreicher Login |
| B | ✅ vollständig | AES-Skript-Ausgabe inkl. Manipulations-Test |
| C | ✅ vollständig | `openssl verify: OK`, Subject/Issuer/Validity sichtbar |
| D | ✅ vollständig | Zertifikatswarnung, geladene Seite, Zertifikat-Dialog |
| E | ⚠️ teilweise | nmap ✅, curl-Befehl ✅, tcpdump-Screenshot zeigt aktuell keinen lesbaren Klartext-Payload auf Port 80 – ggf. ergänzen |
| F | ✅ vollständig | Erster Angriff, frank-Verifikation, erweiterte Liste, MD5-vs-scrypt-Vergleich |