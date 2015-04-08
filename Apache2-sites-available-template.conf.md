    <VirtualHost *:80>
        ServerName <url>
        ServerAlias <url> <wildcard url> <www.url> <cloud url> <ip>
        ServerAdmin <admin@email>

        #Alias /favicon.ico /home/<user>/public_html/<url>/AntycWebsite/static/PerfectArchLogo.jpg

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
