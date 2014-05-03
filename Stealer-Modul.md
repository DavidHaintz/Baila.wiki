Das erste Beispielmodul ist ein Modul für einen Stealer um den Funktionsumfang zu erweitern. Es speichert gestohlene Daten, die dann durchsucht und auch verwaltet werden können. Doppelte Einträge von einem Computer werden natürlich ignoriert.

### Request

Die Parameter für den Request müssen dem [Task Request](https://github.com/IRET0x00/Baila/wiki/Basic-Connection/) angehängt werden.

Die Parameter für den Request:
- **stealer_app:** Die Applikation in der die Daten gespeichert sind.
- **stealer_website:** Die Webseite für die Daten.
- **stealer_user:** Der Benutzer für die Webseite.
- **stealer_pass:** Das Passwort für die Webseite.

Die Daten werden eingetragen und es wird eine leere Seite angezeigt. Tasks werden nicht abgerufen.