Die Konfiguration erfolgt an zwei Stellen:

1. zentrale Konfigurationsdatei `LINKROOT/include/config.php`
2. Liste der Konfigurationsparameter in der Datenbank

In config.php werden vor allem grundsätzlich Einstellungen vorgenommen, die im wesentlichen nicht mehr geändert werden müssen. 
<pre>
&lt;?php
/*
    configuration.php: Confiugration
    Copyright (C) 2008 Egon Troles

    The Version of the program to display in the auth-box and credits
    Note: - the version of the database and the config datas is hold 
            in the database itself.

*/
if (is_file("ChangeLog.html"))
{
  $file_stat=stat("ChangeLog.html");
}
else
{
  if (is_file("../ChangeLog.html")) {
    $file_stat=stat("../ChangeLog.html");
  }
}
if ($file_stat === FALSE)
{
  $file_stat=stat(__FILE__);
}
$px_version="0.99.157 PHP 8.1 :: " . strftime  ( "%Y-%m-%d %H:%M"  , $file_stat['mtime']  );
define('PX_Version', $px_version);

/*
 * Sometimes the php variable DOCUMENT_ROOT doesn't point to the correct directory
 * (Mostly when private home directories are used)
 * In this case, uncomment the following line and set SCRIPTROOT to the root directory
 * of PXadmindata
 *
 * in newer versions use: $_SERVER['DOCUMENT_ROOT']
 */
//define('SCRIPTROOT', "/the/path/to/the/scriptroot/");

/*
 * Defines how to access PXadmin via the Browser.
 * LINKROOT is the directory relativ to your home directory of your homepage
 */
define('LINKROOT', "/Praxis");

/*
 *      Where to find terms and roles
 */
define('ROLES', LINKROOT . "/Richtlinien");

/*
 * actual Hmk
 */
define('AKT_HMK', "_hmk-2021.jpg");

defined("DIRECTORY_SEPARATOR") ? DIRECTORY_SEPARATOR : ((defined("PHP_OS") && !strcmp(substr(PHP_OS,0,3),"WIN")) ? "\\" : "/");

/*
* Defines the Heilmittelkatlog Base-Link
*/
define('HMK', "https://heilmittelkatalog.de/files/luxe/hmkonline/physio/");

/*
* Defines Thevea Prescrption Check
*/
define('THEVEA', "https://mein.thevea.de/auth/login");

/*
* Defines the Krankenkasseninfo Base-Link
*/
define('KKI', "http://www.krankenkasseninfo.de/krankenkassen/fusionen/");

/*
* Defines the ICDSCOUT Base-Link
*/
define('ICD', "http://icdscout.de");

/*
* Defines the Medcode Base-Link
* behind "search=" follows the search strings connected by "+"
* %E2%9c%93 = Check-Symbol
*/
define('MCD_search', "https://medcode.ch/de/de/icds/ICD10-GM-2017?utf8=%E2%9C%93&button=&detailed=0&detailed=1&search=");

define('MCD_code', "https://medcode.ch/de/de/icds/ICD10-2016");

/*
 * The DOcument for "Lanfrist-Verordnung und Besonderer Verordnungsbedarf
 * see https://www.kbv.de/media/sp/Heilmittel_Diagnoseliste_Webversion.pdf,  2021-07-01
*/
define('HREF_VEREINB', LINKROOT . '/Richtlinien/03b_kbv-Lanfristig+zusätzlich-mit-2-ICD10-Heilmittel_Diagnoseliste_Webversion.pdf');
define('HRSG_VEREINB','Diagnoseliste der KBV');

/* Where to store uploaded pictures
 * This directory is relative to LINKROOT and must exist and must be writeable by the webserver
 */
$DEST_HTTP_DIR="uploads/";

/* Secure directory, which is far away from the web-server access
 * to store certificates and keys (temp) and MLA data
 * Must be writeble for the web server process
*/
define('SECHOMEDIR', "/home/www-data");

/*
 * Directory for Patientenkarteikarte (scanned file)
 */
define('PATKAKA','PatKaKa');

define('MAXTHUMBNAILHEIGHT', "150");
define('MAXTHUMBNAILWIDTH', "150");


define('DB_TYPE', "mysqli");
define('DB_HOST', "localhost");
define('DB_NAME', "px");
define('DB_USER', "pxadmin");
define('DB_PASSWD', "YourSecretPassword");

/*
* We need this database version
*/
$version = "V1.20";

$language = "DE"; // Predefine $language. Will be overwritten by userdata a few lines later

// Define system type: UNIX or WINDOWS
define('SERVER_SYSTEM_TYPE', "UNIX");

// Define Standard Session Timeout
$timeout = 45 *60 ; // 45 Minutes
ini_set('session.gc_maxlifetime', $timeout);
?&gt;
</pre>

Dies ist eine Beispiel-Konfiguration.

Die Liste der Konfigurationsparameter in der Datenbank ist selbsterklärend. Diese Liste kann mit dem Programm angepasst werden. Hier stehen dann z.B. Praxis-Namen, Pfad zur Logo-Datei, Credentials für den verwendeten Mail-Service, Kontonummern/IBAN usw.
