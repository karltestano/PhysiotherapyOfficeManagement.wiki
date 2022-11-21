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

Typischerweise sieht man dann im Apache-Error-Log folgende Meldung
<pre>
PHP Fatal error:  Uncaught ImagickException: attempt to perform an operation not allowed by the security policy 
`PDF' @ error/constitute.c/IsCoderAuthorized/421 in /home_crypt/var/www/Praxis/include/genPDFThumb.php:44
</pre>

In der Programmdatei ist folgendes dokumentiert:
<pre>
* see https://gist.github.com/umidjons/11037635
* to get it working: securtiy reasons in imagmacick
*
* needs apt-get install imagemagick-6-common php-imagick
*
* see https://cromwell-intl.com/open-source/pdf-not-authorized.html
* /etc/ImageMagick-6/policy.xml should contain: 
* &lt;policymap&gt;
  [... lines deleted ...]
  &lt;policy domain="coder" rights="none" pattern="PS" /&gt;
  &lt;policy domain="coder" rights="none" pattern="PS2" /&gt;
  &lt;policy domain="coder" rights="none" pattern="PS3" /&gt;
  &lt;policy domain="coder" rights="none" pattern="EPS" /&gt;
  &lt;!-- policy domain="coder" rights="none" pattern="PDF" / --&gt;
  &lt;policy domain="coder" rights="none" pattern="XPS" /&gt;
  [... lines deleted ...]
&lt;/policymap&gt;
</pre>

Bitte insbesondere die Zeile mit `pattern="PDF"` in /etc/auskommentieren. nach all diesen Änderungen:

`systemctl restart apache2`

nicht vergessen!


