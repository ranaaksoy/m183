## B1 – Stored XSS (DOM-Manipulation)

1. Warum umgeht der Payload die Browser-Sperre, obwohl <script> blockiert wird?

Browser wie Brave filtern gezielt <script>-Tags, weil das der klassischste und bekannteste XSS-Vektor ist. Das onerror-Attribut ist aber ein ganz normales HTML-Event-Attribut (genau wie onclick oder onload), das vom HTML-Parser selbst ausgewertet wird, sobald das Bild nicht geladen werden kann (src="x" existiert nicht). Der Browser führt den darin enthaltenen JavaScript-Code aus, ohne dass ein <script>-Tag im Spiel ist. Die Filterung ist also auf ein bestimmtes Tag fixiert statt auf die eigentliche Gefahr (ausführbarer Code im DOM).

2. Bedeutung, dass der Payload auch beim Verteidiger ausgeführt wird:

Das zeigt, dass es sich um Stored XSS handelt: Der Code liegt in der Datenbank der Applikation und wird bei jedem Seitenaufruf für jeden Benutzer neu ausgeführt. Damit kann ein einziger bösartiger Eintrag potenziell alle Nutzer der Plattform kompromittieren – nicht nur den, der ihn erstellt hat.

3. OWASP Top 10 (2025) Kategorie:

Stored XSS fällt unter A03:2021 / entsprechend in 2025 weiterhin unter „Injection" (XSS wird in den aktuellen OWASP-Versionen als Teil der Injection-Kategorie geführt). Prüfe im Repo-Material/der aktuellen OWASP-Top-10-Liste die exakte Nummerierung für die 2025-Version, da sich die Kategorienbezeichnung je nach Release leicht ändern kann.

4. Was hätte die Applikation tun müssen?

Output Encoding: Beim Anzeigen von benutzergenerierten Inhalten müssen alle HTML-Sonderzeichen (<, >, ", ', &) kontextabhängig kodiert werden (z.B. < → &lt;). Dadurch wird <img src=x onerror=...> nur noch als reiner Text angezeigt statt als ausführbares HTML interpretiert. Zusätzlich sollte Input-Validierung und eine Content-Security-Policy (CSP) eingesetzt werden.

## B2 – Cookies

1. Was kann ein Angreifer mit dem Session-Cookie eines anderen tun?

Er kann den Cookie-Wert in seinem eigenen Browser einsetzen und wird dadurch vom Server als der andere Benutzer erkannt – ohne dessen Passwort zu kennen. Das nennt man Session-Hijacking: voller Zugriff auf das fremde Konto, solange die Session gültig ist.

2. HttpOnly-Flag:

Markiert einen Cookie so, dass er nicht über JavaScript (document.cookie) gelesen oder verändert werden kann – nur der Browser sendet ihn automatisch bei HTTP-Requests. Damit kann ein XSS-Payload den Cookie nicht mehr auslesen oder exfiltrieren, selbst wenn die Seite verwundbar ist.

3. Warum ist localStorage gefährlicher als HttpOnly-Cookies?

localStorage ist für JavaScript immer lesbar – es gibt kein Äquivalent zu HttpOnly. Jeder XSS-Angriff kann also direkt auf gespeicherte Tokens zugreifen und sie exfiltrieren. Bei HttpOnly-Cookies ist dieser Weg versperrt.

## B3 – Session-Hijacking via Exfiltration

1. Warum konnte der Angreifer den Cookie ohne Passwort/Browserzugriff erhalten?

Der XSS-Payload lief im Browser des Opfers (Verteidiger) mit dessen Rechten und Cookies. Der Payload selbst sendete den Cookie aktiv an den Angreifer-Server – das Opfer musste nichts weiter tun als die Seite zu laden.

2. new Image().src-Trick und Same-Origin-Policy:

Das Erzeugen eines Image-Objekts und Setzen von .src löst einen ganz normalen GET-Request aus – Bilder dürfen (anders als z.B. fetch/XHR mit Lesezugriff auf die Antwort) cross-origin geladen werden, das ist von der Same-Origin-Policy ausdrücklich erlaubt. Der Angreifer braucht die Antwort gar nicht zu lesen – die Daten stehen ja schon in der URL, die der Server (Python-HTTP-Server) loggt.

3. Warum war der Serveo-Tunnel nötig?

Gruyere läuft auf HTTPS. Eine HTTPS-Seite darf laut Mixed-Content-Policy keine unverschlüsselten HTTP-Ressourcen nachladen – der Browser hätte den Request zu http://<EC2-IP>:9000 blockiert. Serveo stellt eine öffentliche HTTPS-URL bereit, die per Tunnel an den lokalen HTTP-Server weiterleitet, wodurch das Mixed-Content-Problem umgangen wird.

4. Mindestens zwei Gegenmassnahmen:

Output Encoding / Eingabevalidierung gegen den ursprünglichen XSS (verhindert den Angriff an der Wurzel).
HttpOnly-Flag auf dem Session-Cookie (verhindert das Auslesen via document.cookie).
Zusätzlich denkbar: Content-Security-Policy (CSP), die das Nachladen externer Ressourcen einschränkt.

5. Secure-Flag:
Sorgt dafür, dass der Cookie nur über HTTPS-Verbindungen gesendet wird, nie über unverschlüsseltes HTTP. Das schützt vor Mitlesen des Cookies bei Man-in-the-Middle-Angriffen auf ungesicherten Netzwerken (z.B. offenes WLAN).