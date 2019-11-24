# Create shortcut to interesting places

```
mkdir ~/webserver
cd ~/webserver
ln -s /var/www/html/
ln -s /var/log/nginx/ log-nginx
ln -s /etc/nginx/sites-available/default nginx-sites.conf
ln -s /etc/nginx/nginx.conf nginx.conf
ln -s /etc/php/7.3/cli/php.ini
```

# Restart apache2 / nginx

use one of the two (port conflict)
```
/etc/init.d/nginx restart
/etc/init.d/apache2 restart
```