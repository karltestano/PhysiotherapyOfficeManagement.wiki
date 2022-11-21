## 1. Patientenakte
PX-Admin verfügt über Funktionen, die die Dokumentation zum Patienten unterstützen. Dies gilt für den Bereich von Papierdokumenten, wie Arztberichte, Rechnungen, Mahnungen usw, die zu einem Patienten gespeichert werden sollen. Damit die Patientenunterlagen gespeichert werden können, werden sie gescannt, auch dabei unterstützt das Programm.

Die Konfiguration erfolgt in der zentralen Konfig-Datei include/config.php. 
<pre>
# Beispiel in config.php
define('SECHOMEDIR', "/home/www-data");
</pre>
Die Daten liegen im Verzeichnis SECHOMDIR. Dies kann so gewählt werden, das es z.B. auf einer verschlüsselten Festplatte liegt.