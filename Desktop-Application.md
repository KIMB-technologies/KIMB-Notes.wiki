**Die Desktop Application ist ab dem 09.11.2021 deprecated und wird nicht mit Updates versorgt!**

>
> **Informationen zur [KIMB-Notes-Desktop-Application](https://github.com/KIMB-technologies/KIMB-Notes-Desktop/)**
>

Die Desktop-Applikation kann unter [Releases](https://github.com/kimb-technologies/KIMB-Notes-Desktop/releases) für Windows, macOS und Linux heruntergeladen werden (nur 64-bit).

Nach dem Entpacken des Downloads wird die Desktop-Application durch Ausführen der `KIMB-Notes-Desktop[.exe/.app]`
gestartet. Eine Installation im Betriebssystem ist unter Windows und Linux nicht vorgesehen. Man kann aber eine Verknüpfung erstellen.

Beim ersten Start wird die Application nach der Adresse des KIMB-Notes-Servers sowie nach dazu passendem
Username und Passwort fragen. Mit diesen Daten wird die Application anschließend einen neuen Authentifikationslink
für den User erstellen. Jeglicher Zugriff auf den Server erfolgt ab jetzt über diesen Link.

Im Menü hat man jederzeit die Möglichkeit sich auszuloggen, dadurch wird der Authentifikationslink gelöscht und die Application wird wieder nach Logindaten fragen.

Außerdem ist im Menü der Freigabebetrachter verfügbar, mit dem Freigaben aufgerufen werden können.

>
> Die Version der Desktop-Application muss nicht mit der des Servers übereinstimmen.
> Die Version `1.0.0` von KIMB-Notes-Dektop benötigt mindestens KIMB-Notes-Server `v.1.0.0A`, da
> ausschließlich die REST API genutzt wird.
>

>
> Die Version 1.2.0 der Desktop-App benötigt eine Server-Version von V1.0.3 Final oder neuer.
>

### Andere Betriebssysteme
Da die Application auf dem Electron-Framework aufbaut, ist sie auch auf anderen Betriebssystemen lauffähig.
1. Laden Sie die passende Version von Electron [hier](https://github.com/electron/electron/releases) herunter.
2. Entpacken Sie die Datei und gehen Sie in den `resources`-Ordner.
3. Laden Sie die `app.asar` [hier](https://github.com/kimb-technologies/KIMB-Notes-Desktop/releases) herunter und entpacken Sie auch diese.
4. Kopieren Sie nun die `app.asar` in den `resources`-Ordner.
5. Verlassen Sie den `resources`-Ordner wieder und starten Sie `electron[.exe\.app]`, nun sollte KIMB-Notes-Desktop starten.

>
> Es kann sein, dass auf diesem Weg das Icon oder der Programmname nicht korrekt erkannt werden. 
>