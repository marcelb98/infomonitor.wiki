Die grundlegenden Einstellungen des Infomonitors erfolgen über die Datei `config.php`. Die einzelnen Werte werden im folgenden beschrieben.

## Hinterlegung der Werte
Die meisten Werte sind über Konstanten hinterlegt (PHP: define). Diese haben immer folgenden Aufbau:  
`define("NAME", "WERT");`
Der Inhalt von `NAME` wird vom Programm und auch auf dieser Seite als Bezeichnung verwendet. `WERT` stellt den Inhalt dar, der vom Nutzer geändert werden kann/muss. Der `NAME` darf auf keinen Fall geändert werden.

## Admin-Login
Der Nutzername und das Passwort für den Admin-Login des Infomonitors werden in den Feldern `ADMIN_LOGIN` (Nutzername) und `ADMIN_PW` (Passwort festgelgt). Es kann nur ein Nutzer festgelegt werden.