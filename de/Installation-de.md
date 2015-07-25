**Hinweis:** Die Installation von Xtreme One direkt aus WordPress heraus (Themes->Theme installieren) funktioniert nicht. In folgenden 5 Schritten können Sie Ihr eigenes Xtreme One installieren und einrichten:

### 1\. Download

Das letzte [[Release|https://github.com/xtreme-themes/xtreme-one/releases]] herunterladen.

### 2\. Upload auf FTP

Entpacken Sie anschließend lokal die Datei und laden Sie den kompletten Ordner _xtreme-one_ sowie den Ordner _xtreme-blank_ mit einem FTP-Programm auf Ihren Webserver in das Verzeichnis `/wp-content/themes/`. Haben Sie zusätzlich ein Childtheme erworben, verfahren Sie damit ebenso. Die korrekten Pfade sind wie folgt: `/wp-content/themes/xtreme-one/ /wp-content/themes/xtreme-blank/ /wp-content/themes/xtreme-child-theme/` **Hinweis:** Bitte überprüfen Sie, ob der Ordner `/wp-content/themes/xtreme-one/output/` Schreibrechte besitzt. Dieser wird benötigt um später ihr Theme zu generieren.

### 3\. Theme aktivieren

Anschließend navigieren Sie in Ihrem WordPress Backend zu **Design -> Themes** und aktivieren Ihr **Xtreme One Childtheme** bzw. das mitgelieferte **Xtreme Blank Childtheme**. Nach der Aktivierung steht Ihnen unter Design der Menüpunkt Xtreme One zur Verfügung.

### 4\. Theme generieren

Nachdem Sie Ihren Lizenzschlüssel eingetragen haben, können Sie Ihre ersten Einstellungen vornehmen. Nachdem Sie alle Einstellungen vorgenommen haben, drücken Sie auf **Theme generieren**. Eine Übersicht über alle Einstellmöglichkeiten von Xtreme One finden Sie in unserer Dokumentation unter [[Xtreme One Backend|Xtreme-One–Backend-de]]. **Hinweis:** Bei dem Xtreme Blank Childtheme handelt es sich um ein "leeres" Childtheme. Es beinhaltet nur die minimal erforderlichen Dateien für ein WordPress-Childtheme und eignet sich als guter Einstieg in die Xtreme One-Entwicklung.