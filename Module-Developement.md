Die Module wurden sehr einfach gehalten, um eine lange Einlesezeit zu vermeiden und schnelles Entwickeln zu ermöglichen. Es werden die Standard-Funktionen genutzt werden, wobei zusätzliche Funktionen und Variablen zu Verfügung stehen.

**Verfügbare Funktionen:**
- **db_query($query, ...)** ermöglicht einen sicheren Datenbankzugriff. Parameter werden in $query mit :1, :2, ..., :n markiert und dann wie bei printf() eingefügt.
- **db_table_exists($table)** gibt true zurück, wenn die Tabelle existiert, andernfalls false.
- **db_table_empty($table)** gibt true zurück, wenn die Tabelle leer ist, andernfalls false.
- **isLoggedIn()** gibt true zurück, wenn der User angemeldet ist, andernfalls false.
- **getUID()** gibt die User-ID zurück, wenn der User angemeldet ist, andernfalls -1.
- **getRole($uid)** gibt die Rolle (1 root, 2 user, 3 guest) des Users mit der ID $uid zurück. Ist $uid nicht gesetzt oder -1, wird die eigene ID verwendet. Tritt ein Fehler auf, wird -1 zurückgegeben.

**Verfügbare Variabeln:**
- **$GLOBALS['db_host']** Datenbankhost.
- **$GLOBALS['db_name']** Datenbankname.
- **$GLOBALS['db_user']** Datenbankbenutzer.
- **$GLOBALS['db_pass']** Datenbankpasswort.
- **$GLOBALS['bot_pass']** Passwort mit dem sich der Bot anmeldet.
- **$GLOBALS['bot_name']** Name des Bots.
- **$GLOBALS['conn_int']** Verbindungsintervall der Bots in Minuten.
- **$GLOBALS['dead_int']** Zeitspanne nach der ein Bot als tot angezeigt wird.
- **$TEMPLATE['site']** Name der Seite.
- **$TEMPLATE['text']** Ausgabe der Seite.
- **$TEMPLATE['js']** Javascript für die Seite.


# Struktur

Die Module werden im Ordner modules gespeichert. Der Name des Ordners kann Leerzeichen enthalten und stellt den Namen in der Menüleiste dar. In diesem Ordner müssen sich eine gate.php und eine page.php befinden.

## page.php

Die page.php stellt das Interface für das Modul dar und wird im Webpanel aufgerufen. Es muss das $TEMPLATE-Array ausgefüllt werden. Das Minimum ist folgendes.

```php
<?php
$TEMPLATE['site'] = 'Testmodul';
$TEMPLATE['text'] = 'Testtext';
$TEMPLATE['js'] = '<script>/*Javascript*/</script>';
?>
```


## gate.php

Die gate.php wird nach der Anmeldung des Bots und vor der Taskausgabe aufgerufen. Sollte bei Aufrufung des Moduls eine Taskausgabe also unerwünscht sein, dann muss der Entwickler die Ausführung mit _die('')_ beenden.

Um die ungewünschte Ausführung zu vermeiden, wird empfohlen einen eindeutigen Get-Parameter zu wählen. Für unser Testmodul wäre ein passender Parameter _$_GET['testmodul_moduldata']_.

Es wird empfohlen am Anfang des Skripts über _include_once('../../includes/all.inc')_ die verfügbaren Funktionen zu laden, um eventuelle Unterschiede in den PHP-Interpretern auszugleichen.

Beispiel:
```php
<?php
include_once('../../includes/all.inc');

if (isset($_GET['testmodul_moduldata']))
{
	// Process data
	die('');
}
?>
```