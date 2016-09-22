### 1. Create conf file in sites-available for new virtual host
    cd /etc/apache2/sites-available
    sudo gedit <virtual host name>
        e.g. sudo gedit testhost.conf

    Add below lines
```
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
```
### 2. Add an entry in the hosts file for testhost host (/etc/hosts)
    sudo nano /etc/hosts
    Then open nano window and include below code
    eg. 127.0.0.1    localhost
        127.0.0.1    testhost

### 3. Enable the newly configured virtual host testhost with following command
    sudo a2ensite testhost.conf

### 4. Restart apache service
    sudo /etc/init.d/apache2 restart
    OR
    sudo service apache2 restart

### 5. You may need to add .htaccess file in the root directory to identify main file
```
    Options +FollowSymLinks -MultiViews
    # Turn mod_rewrite on
    RewriteEngine On
    RewriteBase /

    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteRule ^(.*)$ index.php?$1 [L,QSA]
```

### 6. If you get error- Internal Server Error
>     The server encountered an internal error or misconfiguration and was unable to complete your request.
>     Please contact the server administrator, [no address given] and inform them of the time the error occurred,      and anything you might have done that may have caused the error.
>     More information about this error may be available in the server error log.
>     Apache/2.2.20 (Ubuntu) Server at tupac Port 80 and /var/log/apache2/error.log shows error
>     “.htaccess: Invalid command 'RewriteEngine', perhaps misspelled or defined by a module not included in the     server configuration”

>     Did you ensure the RewriteEngine is on?
>     You'll want to verify that the mod is enabled - just look for rewrite.load symlink in /etc/apache2/mods-   enabled. If not, run sudo a2enmod rewrite to enable it. Restart apache using sudo service apache2 restart and    provided your .htaccess syntax is correct this will work.
>     Otherwise you will need to paste more information about your .htaccess file.

    sudo a2enmod rewrite
    sudo service apache2 restart
