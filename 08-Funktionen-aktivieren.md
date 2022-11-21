## 1. Patientenakte
PX-Admin verfügt über Funktionen, die die Dokumentation zum Patienten unterstützen. Dies gilt für den Bereich von Papierdokumenten, wie Arztberichte, Rechnungen, Mahnungen usw, die zu einem Patienten gespeichert werden sollen. Damit die Patientenunterlagen gespeichert werden können, werden sie gescannt, auch dabei unterstützt das Programm.

Die Konfiguration erfolgt in der zentralen Konfig-Datei include/config.php. 
<pre>
# Beispiel in config.php
define('SECHOMEDIR', "/home/www-data");
</pre>
Die Daten liegen im Verzeichnis SECHOMDIR. Dies kann so gewählt werden, das es z.B. auf einer verschlüsselten Festplatte liegt. Beim Aufruf der Anzeige im Programm werden Daten aus diesem Verzeichnis in das Verzeichnis LINKROOT/Sessionstore kopiert und von dort angezeigt. Nach der Anzeige mit dem Abmelden wird der Sessionstore komplett gelöscht.

Das Programm `genPdfThumbnail` erzeugt für die PDF-Dateien eine Thumbnail-Vorschau. Dazu wird `php-imagick` benötigt:

`# apt install php-imagick`

