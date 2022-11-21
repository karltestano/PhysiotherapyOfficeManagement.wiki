Leider habe ich nicht die Zeit, für alle GNU/Linx-Distributionen Anleitungen zu schreiben, aber für Systeme, die auf Debian aufsetzen, sollte dies funktionieren.

# Voraussetzungen

Lauffähiges installiertes K/Ubuntu 22.04 (oder Debian 11) mit beliebigem Desktopsystem. Der Desktop ist sowieso nur erforderlich,
wenn am Server gleichzeitig ein Nutzerarbeitsplatz ist. **Hinweis**: Bei Debian 11 wird im Moment (2022-11) noch php7.4 installiert.

## Schritt 1 Maria DB
Um bei der Datenbankinstallation schnell vorzugehen, wird zunächst `mariadb-server` installiert:

`# apt install mariadb-server`

Nach erfolgreicher Installation bitte das root-Passwort setzen:

`# mysql -u root`

<pre>
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MariaDB connection id is 147
Server version: 10.6.7-MariaDB-2ubuntu1.1 Ubuntu 22.04
Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.
Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.
MariaDB [(none)]>
</pre>
Passwort mit folgenden Befehlen setzen:
<pre>
MariaDB [(none)]>use mysql;
MariaDB [(none)]>alter user ‘root@localhost’ identified by ‘new specific password’;
</pre>
Bitte "new specific password" durch Ihr Lieblingspasswort ersetzen. Bei älteren DB-Versionen muss eventuell mit "update" gearbeitet werden.
## Schritt 2 PHPMyAdmin
Durch

`# apt install phpmyadmin`

werden alle notwendigen Pakete (einschl. Apache2) installiert und konfiguriert. Bei der Frage des Install-Porgrammes nach Konfiguration des Passwortes bitte "Nein" antworten.

Nun hat man einen lauffähigen LAMP-Server :-)





