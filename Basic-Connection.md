Um Spammern einen Strich durch die Rechnung zu machen, müssen die Bots bei jeder Verbindung ein Passwort mitsenden. Dieses ist in der includes/config.php unter der Variable $bot_pass setzbar. Jegliche Requests werden von der gate.php verarbeitet.
Der Request und dessen Parameter werden über einen normalen GET-Request übergeben, wobei es hierbei vier Arten von Requests gibt.


### Task Request

Um sich ein Command zu holen, wird ein Task Request gesendet. Dieser registriert den Bot oder aktualisiert dessen Onlinezeit. Danach werden die Commands abgefragt und eines davon ausgegeben.

Die Parameter für den Request:
- **hwid:** Die Hardware-ID oder GUID des Bots. Muss einzigartig sein, da dadurch der Bot identifiziert wird.
- **os:** Das Betriebssystem des Bots. Wird im Webpanel angezeigt.
- **pwd:** Das Passwort in $bot_pass.
- **uid:** Die User-ID des besitzenden Users (optional).

Nach der Registrierung bzw. Aktualisierung des Bots, werden die Plugins geladen. Um nun eine fehlerfreie Ausführung zu gewährleisten, sollte man sich eigene Parameter hinzufügen und nach getaner Arbeit die Ausführung über die('') beenden.


### Success/Failed Request

Um dem Webpanel die erfolgreiche Ausführung bzw. Beendigung eines Tasks mitzuteilen, reicht wiederum ein simpler Get-Request. Selbiges gilt für fehlgeschlagene Tasks.

Die Parameter für den Request:
- **success/failor:** Bei Erfolg success, andernfalls failor. Die ID des Tasks.
- **hwid:** Die Hardware-ID oder GUID des Bots. Muss einzigartig sein, da dadurch der Bot identifiziert wird.
- **pwd:** Das Passwort in $bot_pass.


### Debug Request

Sollte ein Fehler auftreten kann dieser über einen Debug Request im Webpanel gespeichert werden. Dort werden sie dann zusammengefasst und aufgelistet.

Die Parameter für den Request:
- **err:** Der Error. Zeilenumbrüche werden automatisch in &lt;br /&gt; umgewandelt. HTML-Tags sind nicht erlaubt.
- **os:** Das Betriebssystem des Bots. Wird im Webpanel angezeigt.
- **pwd:** Das Passwort in $bot_name.