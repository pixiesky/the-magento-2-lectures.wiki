EP 3 - Installing PHP, Nginx, Mysql and Composer
---
[Click here to watch](https://youtu.be/F6v6b7cwYY0)

__Install php__

 `sudo apt-get install -y php7.0 php7.0 php7.0-common php7.0-gd php7.0-mysql php7.0-mcrypt php7.0-curl php7.0-intl php7.0-xsl php7.0-mbstring php7.0-zip php7.0-bcmath php7.0-iconv php-fpm`

__Test PHP__

`php -v`

__Install Nginx__

`sudo apt-get install nginx`
_Make sure Apache isn't running with `sudo service apache2 stop`_

__Test Nginx__

`curl -I 127.0.0.1`

__Install MySQL__

`sudo apt-get install mysql-server`
`sudo mysql_secure_installation`

__Answer the questions the script will ask you__

```
VALID PASSWORD? (n)

Change the password (up to you)

Remove anon users? (y)

Disallow remote login (y)

Remove test database (y)

Reload privilege tables (y)
```

__Test MySql__

`mysql -p -u root -e"SHOW DATABASES"`

_You should see something like_
```
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| sys                |
+--------------------+
```

(Yay!)

__Remove the default web server pages__

_(Check there is nothing in there you want first `ls /var/www/html`)_
`sudo rm -rf /var/www/html/*`


__Create a PHP info page__

`sudo nano /var/www/html/index.php`

(`[ctrl x]` and `y` to save in nano.)

_Or use your favorite text editor! Just remember you need root privileges to make the file._

__Add this code to the file__
```php
<?php
    phpinfo();
?>
```

_Make an index.html file as well_

__Try http://localhost/index.php__ 
_(File just downloads)_

update the nginx default config file
`sudo nano /etc/nginx/sites-enabled/default`
_Or your favourite text editor_

Modify the following parts to this ..
```
	# .. stuff .. #
        
        # Add index.php to the list if you are using PHP
        index index.php index.html index.htm index.nginx-debian.html;

	# .. more suff.. #

        # pass the PHP scripts to FastCGI server listening on 127.0.0.1:9000
        #
        location ~ \.php$ {
                include snippets/fastcgi-php.conf;
        #
        #       # With php7.0-cgi alone:
        #       fastcgi_pass 127.0.0.1:9000;
        #       # With php7.0-fpm:
                fastcgi_pass unix:/run/php/php7.0-fpm.sock;
        }

	# .. stuff at the end.. #
```

_Save the file like I didn't in the video_

__Test it__
`sudo nginx -t`

__If okay restart nginx__
`sudo service nginx restart`

__Visit http://localhost and observe php.ini location__

`sudo nano /etc/php/7.0/fpm/php.ini`

```
max_execution_time = 60
```

_If you're using something like WAMP, MAMP etc then you will have access to your php.ini via the menu._

`sudo service php7.0-fpm restart`

__MySql setup__
`sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf`

```
query_cache_type = 1
query_cache_size = 32M
query_cache_limit=2M
```

`exit`

__Some final changes to Nginx and PHP-FPM__

`sudo nano /etc/nginx/nginx.conf `

```
events {
        worker_connections 768;
        multi_accept on;
        use epoll;
}

```

_Change user to you at the top of the same file (I forget this in the video)_

__Change PHP-FPM user__

`sudo nano /etc/php/7.0/fpm/pool.d/www.conf`

```
user = YOUR_USER_NAME 
group = YOUR_USER_NAME

	...

listen.owner = YOUR_USER_NAME 
listen.group = YOUR_USER_NAME
```

`sudo service nginx restart`
`sudo service php7.0-fpm restart`

__Get composer installed globally__

_Go to a directory you don't care about_

`wget https://getcomposer.org/composer.phar`
`sudo chmod +x composer.phar`
`sudo mv composer.phar /usr/bin/composer`

Try
`composer`

_Tada!_

__NOTE: At this point Magento 2 won't work, we need to create our own Nginx configuration for that. Subscribe for Episode 4 to see how this is done.__