Dazu aktuelles File in den Bereich ` /var/www ` entpacken.

## Schritt 1 Apache2 konfigurieren
Konfiguration für /etc/apache2/sites-avialable/px-admin-host-4443.conf

<pre>
&lt;VirtualHost _default_:443&gt;
                # Available loglevels: trace8, ..., trace1, debug, info, notice, warn,
                # error, crit, alert, emerg.
                # It is also possible to configure the loglevel for particular
                # modules, e.g.
                LogLevel info ssl:warn
                #LogLevel info ssl:trace8

                ErrorLog ${APACHE_LOG_DIR}/ssl-error.log
                CustomLog ${APACHE_LOG_DIR}/ssl-access.log combined

                # For most configuration files from conf-available/, which are
                # enabled or disabled at a global level, it is possible to
                # include a line for only one particular virtual host. For example the
                # following line enables the CGI configuration for this host only
                # after it has been globally disabled with "a2disconf".
                #Include conf-available/serve-cgi-bin.conf

                #   SSL Engine Switch:
                #   Enable/Disable SSL for this virtual host.
                SSLEngine on

#
#   Added 2015-20-26
#   More Cyphers
#
        SSLProtocol all -SSLv3 -TLSv1 -TLSv1.1 +TLSv1.2
        SSLHonorCipherOrder on
        SSLCipherSuite ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384
#

   SSLCertificateFile /etc/apache2/ssl/apache.pem
    SSLCertificateKeyFile /etc/apache2/ssl/apachekey.pem
    SSLCACertificateFile /etc/apache2/ssl/cacert.pem
    SSLCARevocationFile /etc/apache2/ssl/crl.pem

    # 2019-06-15 untli 2019-06-16 RTFM !!!
    # This option must (!!) be placed here and not in the Directory-context, otherwise server will slow down
    #
    SSLVerifyClient      require

                ServerAdmin webmaster@localhost

                DocumentRoot /var/www

# Header always set Strict-Transport-Security "max-age=0; includeSubDomains"

Alias /Praxis /var/www/Praxis

&lt;Directory /var/www/Praxis&gt;
        Options +FollowSymLinks +MultiViews +Indexes
        DirectoryIndex index.php
        AllowOverride None
        Order allow,deny
        allow from all
        # Uncomment this directive is you want to see apache2's
        # default start page (in /apache2-default) when you go to /
        #RedirectMatch ^/$ /apache2-default/
&lt;/Directory&gt;

Alias /phpmyadmin /usr/share/phpmyadmin

&lt;Directory /usr/share/phpmyadmin&gt;
        Options Indexes FollowSymLinks
        DirectoryIndex index.php

        # Authorize for setup
        &lt;Files setup.php&gt;
            # For Apache 1.3 and 2.0
            &lt;IfModule mod_auth.c&gt;
                AuthType Basic
                AuthName "phpMyAdmin Setup"
                AuthUserFile /etc/phpmyadmin/htpasswd.setup
            &lt;/IfModule&gt;
            # For Apache 2.2
            &lt;IfModule mod_authn_file.c&gt;
                AuthType Basic
                AuthName "phpMyAdmin Setup"
                AuthUserFile /etc/phpmyadmin/htpasswd.setup
            &lt;/IfModule&gt;
            Require valid-user
        &lt;/Files&gt;
        &lt;IfModule mod_php4.c&gt;
                AddType application/x-httpd-php .php

                php_flag magic_quotes_gpc Off
                php_flag track_vars On
                php_flag register_globals Off
                php_value include_path .
        &lt;/IfModule&gt;
        &lt;IfModule mod_php5.c&gt;
                AddType application/x-httpd-php .php

                php_flag magic_quotes_gpc Off
                php_flag track_vars On
                php_flag register_globals Off
                php_value include_path .
        &lt;/IfModule&gt;
        SSLRequireSSL
        SSLVerifyClient      require
        SSLVerifyDepth       2
        SSLOptions          +StrictRequire
        SSLRequire           %{SSL_CLIENT_S_DN_O} eq "Biokinematik Praxis Huetterott" \
                and %{SSL_CLIENT_I_DN_O} eq "Biokinematik Praxis Huetterott" \
                and %{SSL_CLIENT_S_DN_OU} eq "Biokinematik" \
                and %{SSL_CLIENT_I_DN_OU} eq "Biokinematik"

        Options -Indexes +FollowSymLinks +MultiViews
        AllowOverride None
        Order allow,deny
        allow from all
        # Uncomment this directive is you want to see apache2's
        # default start page (in /apache2-default) when you go to /
        #RedirectMatch ^/$ /apache2-default/
&lt;/Directory&gt;

&lt;FilesMatch "\.(cgi|shtml|phtml|php)$"&gt;
                                SSLOptions +StdEnvVars
&lt;/FilesMatch&gt;

&lt;Directory /usr/lib/cgi-bin&gt;
                                SSLOptions +StdEnvVars
&lt;/Directory&gt;

                #   SSL Protocol Adjustments:
                #   The safe and default but still SSL/TLS standard compliant shutdown
                #   approach is that mod_ssl sends the close notify alert but doesn't wait for
                #   the close notify alert from client. When you need a different shutdown
                #   approach you can use one of the following variables:
                #   o ssl-unclean-shutdown:
                #        This forces an unclean shutdown when the connection is closed, i.e. no
                #        SSL close notify alert is send or allowed to received.  This violates
                #        the SSL/TLS standard but is needed for some brain-dead browsers. Use
                #        this when you receive I/O errors because of the standard approach where
                #        mod_ssl sends the close notify alert.
                #   o ssl-accurate-shutdown:
                #        This forces an accurate shutdown when the connection is closed, i.e. a
                #        SSL close notify alert is send and mod_ssl waits for the close notify
                #        alert of the client. This is 100% SSL/TLS standard compliant, but in
                #        practice often causes hanging connections with brain-dead browsers. Use
                #        this only for browsers where you know that their SSL implementation
                #        works correctly.
                #   Notice: Most problems of broken clients are also related to the HTTP
                #   keep-alive facility, so you usually additionally want to disable
                #   keep-alive for those clients, too. Use variable "nokeepalive" for this.
                #   Similarly, one has to force some clients to use HTTP/1.0 to workaround
                #   their broken HTTP/1.1 implementation. Use variables "downgrade-1.0" and
                #   "force-response-1.0" for this.
                # BrowserMatch "MSIE [2-6]" \
                #               nokeepalive ssl-unclean-shutdown \
                #               downgrade-1.0 force-response-1.0

&lt;/VirtualHost&gt;
# vim: syntax=apache ts=4 sw=4 sts=4 sr noet
</pre>

Für diese Konfiguration wird ein vorhandenes Zertifikat zur Verschlüsselung benötigt. Sie können auch eines von Let's Encrypt nutzen. Damit wird dann die Strecke Server - Client verschlüsselt. Gemäß DS GVO ist dies zwingend erforderlich.

## Schritt 2 Datenbank Grundinstallation
PX-Admin benutzt die ADO-DB Schnittstelle. Bedenken Sie, dass PX-Admin seit 2008 existiert. Heute würden die mysqli-php Pakete vollkommen ausreichen. Damit PX-Admin läuft, muss `libphp-adodb` installiert sein:

`# apt install libphp-adodb`

Initiale Datenbank installieren:

`$ mysql -u root -p < px-admin-init-db.sql`

Zugang: 
Benutzername: px_admin
Passwort:     px_admin

Danach sollte ein Browser (Mozilla Firefox oder Chromium) mit

`http://myhostname/Praxis`

die Anmeldemaske zeigen.



