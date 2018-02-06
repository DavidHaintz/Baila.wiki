Das erste Beispielmodul ist ein Modul für einen Password Safe um den Funktionsumfang zu erweitern. Es speichert Passwort-Daten, die dann durchsucht und auch verwaltet werden können. Doppelte Einträge von einem Computer werden natürlich ignoriert.

### Request

Die Parameter für den Request müssen dem [Task Request](https://github.com/DavidHaintz/Baila/wiki/Basic-Connection/) angehängt werden.

Die Parameter für den Request:
- **pwsafe_app:** Die Applikation in der die Daten gespeichert sind.
- **pwsafe_website:** Die Webseite für die Daten.
- **pwsafe_user:** Der Benutzer für die Webseite.
- **pwsafe_pass:** Das Passwort für die Webseite.

Die Daten werden eingetragen und es wird eine leere Seite angezeigt. Tasks werden nicht abgerufen.