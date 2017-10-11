## Installation

>
> KIMB-Notes wurde für PHP 7 entwickelt und speichert seine Datein in einer Verzeichnisstruktur mittels
> JSON-Dateien.
>

1. Unter [Releases](https://github.com/kimbtech/KIMB-Notes/releases) kann die aktuellste Version
von KIMB-Notes-Server heruntergeladen werden.  
Wählen Sie einfach die ZIP oder TarGz und entpacken Sie diese auf dem gewünschten Webserver.  
Im Folgen gehen wir davon aus, dass der Ordner mit dem Inhalt des Archivs unter `https://notes.example.com/`
verfügbar ist.
2. Rufen Sie `https://notes.example.com/install/` auf und folgen Sie den Anweisungen.
    1. Ihnen wird vorgeschlagen, das Tool unter `https://notes.example.com/system/`
    verfügbar zu machen. Sie können hier auch `https://notes.example.com/` angeben, dann
    müssen Sie nach der Installation die Dateien aus `/system/` nach `/` verschieben.
    2. Als Verzeichnis für die Bibliotheken können Sie `https://notes.example.com/js-files/`
    nehmen.
3. Jetzt wurde KIMB-Notes konfiguriert und ein erster Administrator wurde erstellt.
4. Zum Abschluss sollten Sie das Verzeichnis `/install/` löschen.  
(Der Installer ist zwar auch so gesperrt, aber er wird nicht weiter benötigt!)
5. Wenn Sie wie in 2.i. vorgeschlagen `https://notes.example.com/` als URL gewählt haben, dann müssen noch alle 
Inhalte des Ordners `/system/` nach `/` verschoben werden, der leere Ordner `/system/` kann gelöscht werden.
6. Wenn Sie das `/js-files/` Verzeichnis nicht nutzen, können Sie auch dieses löschen.
7. Nun können Sie sich unter `https://notes.example.com/` mit den Daten des ersten Administrators einloggen.
8. Die Verzeichnisse `data` und `php` <u>dürfen nicht</u> aus dem Web erreichbar sein, bei Nutzung eines Apache-Servers werden sie automatisch mittels `.htaccess` gesperrt. Bei anderen Servern muss dies manuell geschehen!


>
> Für die **Entwicklung** können Sie einfach dieses Repository clonen und anschließend
> mittles `php -S localhost:8000` einen Server starten.  
> KIMB-Notes finden Sie dann unter http://localhost:8000/system/
>

## User verwalten
Loggen Sie sich als Administrator wie ein ganz normaler User ein.
Neben dem Icon für den Useraccountmanager finden Sie oben rechts jetzt auch ein Icon für den Adminstrationsdialog (die Zange).

In diesem Dialog werden Ihnen alle User des System, mit UserID, Username und dem Adminstatus, angezeigt.
Sie haben die Möglichkeit jeden dieser User zu löschen. Dabei wird nur der Account (Username, Passwort, Authentifikationslinks) gelöscht, die Notizen des Users bleiben weiterhin auf dem Server. *(Sie können dann aber nur noch manuell wiederhergestellt werden.)*

Weiterhin können Sie unter der Tabelle auch neue User hinzufügen. Neben Username und Passwort können Sie noch
bestimmen, ob der neue User auch Adminstratorrechte haben soll. (Es gibt keine verschiedenen Adminstratorlevel und Änderungen der Rechte und des Usernames sind nur manuell möglich.)

>
> **Achtung:** Aktuell ist es noch möglich mehrere User mit dem gleichen Username zu erstellen.
> Dies bringt das System nicht durcheinander, da intern immer die eindeutige UserID genutzt wird.
> Nur kann sich der zweite User nicht einloggen, da immer das Passwort des ersten geprüft wird.
>

## Updates
Es gibt keine automatische Updatefunktion, sofern eine neue Version verfügbar ist und keine
Hinweise zu Update angegeben werden, ist folgende Methode möglich:

1. Erstellen Sie ein vollständiges Backup des Ordners `<webspace>/<notes>/data/`.
2. Löschen Sie alle Ordner und Dateien in `<webspace>/<notes>/`.
3. Entpacken Sie die neue Version nach `<webspace>/<notes>/`.
4. Ersetzen Sie den entpackten Ordner `<webspace>/<notes>/data/` durch ihr Backup.
    - Dateien überscheiben

>
> Bei Updates an der Datenstruktur unter `data` ist KIMB-Notes entweder abwärtskompatibel zur
> alten Datenstruktur oder es wird ein Updateskript mitgeliefert, welches in den Hinweisen zur 
> neuen Version angeben wird.
>

## Manuelle Änderungen an der Datenstruktur
>
> **Achtung:** Machen Sie immer ein Backup der Daten, bevor Sie etwas ändern, sonst kann es zu
> Datenverlust kommen!
>

**Struktur des Verzeichnisses:**
- `data/`
    - `notes/`
        - `note_*.history.json`
        - `note_*.json`
        - `noteslist.json`
        - `sharecodes.json`
        - `shareslist.json`
    - `user/`
        - `user_*.json`
        - `userslist.json`
    - `config.example.json`
    - `config.json`
    - `userlist.json`

*(`*` ist Platzhalt für IDs)*



