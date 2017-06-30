Die Adminoberfläche wird aufgerufen, indem an die URL des Infomonitors `/admin` angehängt wird (z.B. `http://example.org/infomonitor/admin`). Die Logindaten wurden in der [Konfigurationsdatei](Konfigurationsdatei) festgelegt.

## Ticker
Der Inhalt des Tickers wird über den Bereich "Infoticker" festgelegt.  
In dem Textfeld wird der Text eingegeben, der als Ticker durchlaufen soll. Dieser Text kann per HTML formatiert werden. Nachdem der Inhalt des Textfeldes geändert wurde, erscheint darunter eine Vorschau des formatierten Textes.  
Über die Buttons "B", "I", "U" können die HTML-Befehle für fetten, kursiven bzw. unterstrichenen Text eingefügt werden.  
Der Ticker wird nach einem Klick auf "Speichern" aktualisiert.

## Dateiupload
Bevor Dateien über den Infomonitor angezeigt werden können, müssen diese hochgeladen werden. Dazu dient der Bereich "Dateien".  
Über das Formular kann eine neue Datei hochgeladen werden. Soll die Datei überschrieben werden, wenn sie bereits auf dem Server vorhanden ist, muss der entsprechende Haken gesetzt werden.

Unter dem Formular wird eine Liste mit allen hochgeladenen Dateien angezeigt. Über den Link `[L]` kann die entsprechende Datei gelöscht werden.

## Inhalt der Bildschirmhälften
Über den Bereich "Bildschirmhälften" wird festgelegt, welche Datei auf welcher Bildschirmhälfte des Infomonitors angezeigt wird.

Dazu werden für die linke und rechte Hälfte alle Dateien angezeigt, die einen in der [Konfigurationsdatei](Konfigurationsdatei) freigegebenen Dateityp besitzen. Soll eine Datei auf der jeweiligen Hälfte angezeigt werden, muss nur der Haken vor der Datei aktiviert werden. Nachdem die gewünschten Dateien gewählt wurden, muss noch über den Button "speichern" gespeichert werden. Die Inhalte werden auf dem Infomonitor dann automatisch aktualisiert.