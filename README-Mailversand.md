# BAUCONNECT – automatischer E-Mail-Versand für GitHub Pages

Die Website ist eine statische HTML-Seite. GitHub Pages führt kein PHP aus.
Deshalb wird für den Formularversand ein Formular-Endpunkt benötigt. Diese
Version ist für Formspree vorbereitet; die Anfrage wird nach Einrichtung direkt
an `technik@ve-log.de` weitergeleitet, ohne das E-Mail-Programm des Besuchers
zu öffnen.

## Einrichtung (einmalig)

1. Bei https://formspree.io/ ein Formular anlegen.
2. Als Empfänger `technik@ve-log.de` festlegen und die Empfängeradresse bei
   Formspree bestätigen.
3. Die Form-ID bzw. Endpoint-URL kopieren (Format: `https://formspree.io/f/xxxxxxxx`).
4. Die Formspree-Formularadresse ist in dieser Version bereits eingetragen: `https://formspree.io/f/mvkrzgal`.
5. `index.html`, `logo.png` und `baustelle-wlan.gif` in das GitHub-Repository hochladen/committen und GitHub Pages veröffentlichen.

## Verhalten

- Der komplette bisherige Anfrageinhalt wird als E-Mail-Nachricht übermittelt.
- Betreff enthält Firma und Baustellenort.
- Kundenadresse wird als E-Mail-Feld mitgeschickt, damit sie im Formularservice
  für Antworten zur Verfügung steht.
- Bei Erfolg erscheint eine Bestätigung; das Formular wird zurückgesetzt.
- Bei Fehler bleibt das Formular ausgefüllt und eine Fehlermeldung erscheint.

## Wichtig

Der Versand funktioniert erst, nachdem das Formspree-Formular eingerichtet wurde und `technik@ve-log.de` als Empfänger bestätigt ist.
Die Endpoint-URL ist öffentlich sichtbar, wie bei jedem statischen Website-
Formular. Aktivieren Sie bei Formspree Spam-Schutz/CAPTCHA und prüfen Sie die
Datenschutzerklärung auf den Einsatz des Dienstes. Keine SMTP-Passwörter oder
sonstigen Geheimnisse in GitHub/JavaScript hinterlegen.

Wenn die Website nur in einem GitHub-Repository liegt, aber nicht mit GitHub
Pages veröffentlicht wird, muss der tatsächliche Hosting-Dienst geprüft werden.
