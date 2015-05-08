    <VirtualHost *:80>
            ServerName <url>
            ServerAlias <url> *.<url> <cloud url> <ip>
            ServerAdmin <email>
            
            Redirect permanent / https://<url>/
    </Virtualhost>

    <VirtualHost *:443>
            # SSL
            SSLEngine on
            SSLProtocol all -SSLv2
            SSLCipherSuite ALL:!ADH:!EXPORT:!SSLv2:RC4+RSA:+HIGH:+MEDIUM               

            SSLCertificateFile /etc/apache2/ssl/<crt>
            SSLCertificateKeyFile /etc/apache2/ssl/<key>
            SSLCertificateChainFile /etc/apache2/ssl/<chain>

            # HSTS
            Header add Strict-Transport-Security "max-age=15768000"

            # Wildcard subdomain redirect
            RewriteEngine On
            RewriteCond %{HTTP_HOST} <url> [OR]
            RewriteCond %{HTTP_HOST} <ip> [OR]
            RewriteCond %{HTTP_HOST} <cloud url>
            RewriteCond %{HTTPS} =on
            RewriteRule (.*) https://<url>/ [R=301,L]

            ServerName <url>
            ServerAlias <url>
            ServerAdmin <email>

            #Alias /favicon.ico /home/<user>/public_html/<url>/AntycWebsite/static/<icon>

            #Alias /media/ /home/<user>/public_html/<url>/AntycWebsite/media/
            Alias /static/ /home/<user>/public_html/<url>/AntycWebsite/static/

            <Directory /home/<user>/public_html/<url>/AntycWebsite/static>
                    Require all granted
            </Directory>
            #<Directory /home/<user>/public_html/<url>/AntycWebsite/media>
                    #Require all granted
            #</Directory>

            WSGIScriptAlias / /home/<user>/public_html/<url>/AntycWebsite/antyc_website/wsgi.py
            WSGIDaemonProcess <url>
            WSGIProcessGroup <url>
            <Directory /home/<user>/public_html/<url>/AntycWebsite/antyc_website>
            <Files wsgi.py>
                    Require all granted
            </Files>
            </Directory>
    </Virtualhost>