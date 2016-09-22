1. Create conf file in sites-available for new virtual host
    cd /etc/apache2/sites-available
    sudo gedit <virtual host name>
        e.g. sudo gedit testhost.conf

    Add below lines

``
    <VirtualHost *:80>
        ServerAdmin webmaster@localhost
        ServerName testhost
        DocumentRoot /var/www/testhost

        <Directory /var/www/testhost>
            Options Indexes FollowSymLinks MultiViews
            DirectoryIndex index.php
            AllowOverride All
            Order allow,deny
            Allow from all
        </Directory>

        ErrorLog ${APACHE_LOG_DIR}/error.log

        # Possible values include: debug, info, notice, warn, error, crit,
        # alert, emerg.
        LogLevel warn

        CustomLog ${APACHE_LOG_DIR}/access.log combined
    </VirtualHost>
``
2. 