    <VirtualHost *:80>
        ServerName <url>
        ServerAlias *.<url> <cloud url> <ip>
        ServerAdmin <email>
        
        Redirect / https://<url>/
    </Virtualhost>

    <VirtualHost *:443>
        # SSL
        <ssl>

        # HSTS
        <hsts>

        # Wildcard subdomain redirect
        RewriteEngine On
        RewriteCond %{HTTP_HOST} *.<url> [OR]
        RewriteCond %{HTTP_HOST} <ip> [OR]
        RewriteCond %{HTTP_HOST} <cloud url>
        RewriteCond %{HTTPS} =on
        RewriteRule (.*) https://<url>/ [R,L]

        # CSP
        <CSP>

        # MIME
        <MIME>

        ServerName <url>
        ServerAlias www.<url>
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
        WSGIDaemonProcess <url> python-path=/home/<user>/public_html/<url>/AntycWebsite:/home/<user>/public_html/<url>/venv_antyc_website/lib/python3.4/site-packages
        WSGIProcessGroup <url>
        <Directory /home/<user>/public_html/<url>/AntycWebsite/antyc_website>
        <Files wsgi.py>
            Require all granted
        </Files>
        </Directory>
    </Virtualhost>