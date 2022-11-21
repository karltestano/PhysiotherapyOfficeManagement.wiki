# Abhängigkeiten
Natürlich lässt sich so ein System nur erstellen, weil viele andere Entwickler schon Module und Bausteine kreiert haben, die ich benutzen konnte:
- Grundsystem (LAMP)
  - GNU/Linux (Debian, Ubuntu, Kubuntu ...) 
  - Apache2
  - PHP
  - MariaDB
  - Datenbank Interface
    - ADOdb/ADOdb Library for PHP


# Verwendete Programme und Module
- PHP Erweiterungen/Module
  - libphp-adodb [X]
  - PHPMailer (libphp-phpmailer) [X]
  - jbs-newmedia/debuglib
  - umidjons/pdf-thumbnail-php.md (https://gist.github.com/umidjons/11037635 als Vorlage für genPDFThumb.php) [X]
  - Darkflib/php-qrcode
  - mikehaertl/phpwkhtmltopdf
  - Auth.php Julio César Carrascal Urquijo (keine Quellcode mehr im Internet)
  - php-imagick ( + imagemagick-6-common) [X]

- Javascript Erweiterungen/Module
  - mozilla/pdf.js
  - jquery/jquery
  - dropzone/dropzone
  - jquery Tiny MCE Plugin (/tinymce/tinymce)
  - Simple Calendar Widget by Anthony Garrett (Code no more available)
  - Jquery Tools (http://jquerytools.org/)

- CSS/HTML/Javascript Frameworks
  - twbs/bootstrap

- Chip Card Erweiterungen/Module
  - aqbanking/libchipcard  [X]
  - aqbanking/libchipcard-tools [X]
  - aqbanking/gwenhywfar [X]
  - LudovicRousseau/PCSC, PCSD-Tools [X]

- Chip-Card-Leser (meine persönliche Wahl, läuft auch mit Systemen andere Hersteller)
  - Reinert SCT Cyberjack (Treiber im Betriebssystem-Repositiory) [X]

- ZBar/ZBar (Diese Lösung würde ich bevorzugen, aber leider habe ich kein Programm zbarimg gefunden, 
  dass den PDF417-Code lesen kann. In den Originalquellen steht, PDF417 sei nicht aktiviert, da der 
  Code nicht vollständig sein, wie schade.)
  
- statt dessen: Apps benutzen, um PDF417 zu scannen und zum LAMP-Server zu Übertragen (nur Beispiele genannt)
  - scanning: https://play.google.com/store/apps/details?id=com.camvision.qrcode.barcode.reader
  - samba-client: https://play.google.com/store/apps/details?id=com.cxinventor.file.explorer

Hinweis:  [X] = noch extra installieren, alle anderen immer auf Aktualität prüfen.

# Skalierung
Da das LAMP-Prinzip zugrunde liegt, skaliert das System genau so, wie jeder LAMP-Server. Es kann lokal oder auf einem 
V-Server oder Root-Server jedes beliebigen Providers verwendet werden. Es ist mandantenfähig. Alle Ausgabe werden 
ausschließlich über Browser erzeugt.
# Import / Export
Über .csv oder .sql Dateien können Daten importiert werden, Export mit mysqldump.

