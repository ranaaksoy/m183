# KN03: Sessionhandling & Authentifizierung absichern

Zusammenfassung der Übung inkl. gefundener Sicherheitslücken, durchgeführter Fixes und aller Antworten.

---

## A) Setup

- Security Group `m183-sg` um Inbound-Regel **HTTP / TCP / Port 80 / Source: My IP** erweitert.

![alt text](<Bildschirmfoto 2026-07-08 um 12.29.44.png>)

- Repo geklont:
  ```bash
  git clone https://gitlab.com/ch-tbz-it/Stud/m183/m183.git
  ```
- PHP-Apache-Container gestartet:
  ```bash
  docker run -d \
    --name m183-session \
    -p 80:80 \
    -v ~/m183/"2 Sessionhandling, Authentifizierung und Autorisierung"/Sessionhandling/AufgabeSource:/var/www/html \
    php:8.2-apache
  ```
- App erreichbar unter `http://<EC2-IP>`.

---

## B) Gefundene Sicherheitslücken

| # | Lücke | Problem | Schutzziel / OWASP |
|---|---|---|---|
| 1 | Keine Passwortprüfung | `$_POST['password']` wird nie ausgewertet, Login gelingt mit beliebigem Passwort | Vertraulichkeit; OWASP A07:2021 – Identification and Authentication Failures |
| 2 | Rollenvergabe über blossen Benutzernamen | `if($_SESSION['username'] == 'admin')` vergibt Admin-Rechte ohne echte Authentifizierung | Integrität/Zugriffskontrolle; OWASP A01:2021 – Broken Access Control |
| 3 | Keine Session-ID-Erneuerung nach Login | Fehlendes `session_regenerate_id()` → Session Fixation möglich | Integrität/Vertraulichkeit; OWASP A07:2021 |
| 4 | Keine Cookie-Sicherheitsflags | `session_start()` ohne vorheriges `session_set_cookie_params()` → kein `HttpOnly`/`Secure`/`SameSite` | Vertraulichkeit; OWASP A05:2021 – Security Misconfiguration |
| 5 | Offene Session-Ausgabe & fehlender CSRF-Schutz | `var_dump($_SESSION)` zeigt alle Daten im HTML; Formulare (Login, Speichern, Logout) haben keinen CSRF-Token | Vertraulichkeit (Info-Leak) & Integrität (CSRF); OWASP A01:2021 / CSRF |

---

## C) Session-Fixation-Angriff

![alt text](<Bildschirmfoto 2026-07-08 um 13.03.19.png>)

**Vorgehen:** Gleiche `PHPSESSID` in zwei Browsern gesetzt, in Browser 1 eingeloggt, Browser 2 neu geladen.

**1. Was ist passiert?**
Ja, Browser 2 hatte nach dem Reload Zugriff auf die Session von Browser 1, da beide dieselbe Session-ID nutzten und diese nach dem Login nicht erneuert wurde.

**2. Warum ist das ein Sicherheitsproblem?**
Ein Angreifer kann dem Opfer vorab eine bekannte Session-ID unterschieben und nach dessen Login mit dieser ID die authentifizierte Sitzung übernehmen (Session Hijacking), ohne das Passwort zu kennen.

**3. Welche Massnahme hätte den Angriff verhindert?**
`session_regenerate_id(true)` direkt nach erfolgreichem Login.

---

## D) Durchgeführte Fixes

### Fix 1 – Session-ID nach Login erneuern
```php
session_regenerate_id(true);
```

### Fix 2 – Passwort-Hashing mit Argon2ID
```php
$users = [
    'admin'  => password_hash('geheim123', PASSWORD_ARGON2ID),
    'alice'  => password_hash('passwort', PASSWORD_ARGON2ID),
];

if(isset($_POST['login'])) {
    $username = $_POST['username'];
    $password = $_POST['password'];

    if(isset($users[$username]) && password_verify($password, $users[$username])) {
        session_regenerate_id(true);
        $_SESSION['username'] = $username;
        $_SESSION['role'] = ($username === 'admin') ? 'admin' : 'user';
    }
}
```

### Fix 3 – Cookie-Flags setzen (vor `session_start()`!)
```php
session_set_cookie_params([
    'lifetime' => 900,
    'secure'   => true,
    'httponly' => true,
    'samesite' => 'Strict',
]);
```
<video controls src="cookie-flags.mov" title="Title"></video> <video controls src="login-test.mov" title="Title"></video>


### Fragen

**1. Was bewirkt `HttpOnly`? Gegen welchen Angriff schützt es?**
Verhindert den Zugriff auf den Cookie via JavaScript (`document.cookie`). Schützt gegen **XSS**-basiertes Session-Hijacking.

**2. Was bewirkt `SameSite=Strict`? Gegen welchen Angriff schützt es?**
Der Cookie wird nur bei Requests von der eigenen Domain mitgesendet, nicht bei Cross-Site-Requests. Schützt gegen **CSRF**.

**3. Warum Argon2ID statt MD5/SHA-1?**
MD5/SHA-1 sind schnell berechenbar und ohne eingebauten Salt konzipiert → anfällig für Brute-Force und Rainbow-Tables. Argon2ID ist absichtlich langsam und speicherintensiv, salzt automatisch und erschwert dadurch Brute-Force-Angriffe erheblich, auch auf GPUs/ASICs.

---

## E) MFA-Faktoren

| Kategorie | Beschreibung | Beispiel 1 | Beispiel 2 |
|---|---|---|---|
| **Wissen** | Etwas, das man weiss | Passwort | PIN |
| **Besitz** | Etwas, das man hat | Smartphone (Authenticator-App/TOTP) | Hardware-Token (z.B. YubiKey) |
| **Inhärenz** | Etwas, das man ist | Fingerabdruck | Gesichtserkennung |
| **Ort** | Wo man sich befindet | GPS-Standort | Bekannte IP-Adresse/Netzwerk |

**1. Ist «Passwort + PIN» echtes MFA?**
Nein – beide gehören zur Kategorie "Wissen". Echtes MFA erfordert mindestens zwei **unterschiedliche** Kategorien.

**2. Ist «Passwort + SMS-Code» echtes MFA?**
Ja – Passwort ("Wissen") und SMS-Code an ein Gerät ("Besitz") sind zwei verschiedene Kategorien. (Gilt trotzdem als vergleichsweise schwacher zweiter Faktor, u.a. wegen SIM-Swapping.)

**3. Welchem MFA-Prinzip ähnelt AWS STS?**
Ähnelt am ehesten dem Faktor **"Besitz"** mit zeitlich befristeten Tokens (wie TOTP-Codes). Die temporären Zugangsdaten verlieren nach kurzer Zeit automatisch ihre Gültigkeit, was das Risiko bei Diebstahl reduziert – analog zum Prinzip von Least Privilege, angewendet auf die zeitliche Dimension.

---

## Dateien

- `index.php` – gefixte Version der Applikation
- `index_original.php` – Backup der ursprünglichen, verwundbaren Version