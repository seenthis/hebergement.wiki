## Bouts de recette pour l'installation de mai 2017 sur Debian Jessie

Outils utiles : 
`apt-get install vim ntp bind9 fail2ban rsync`

Base : 
`apt-get install nginx mariadb-server mariadb-client memcached`

PHP : 
`apt-get install imagemagick php5-fpm php5-cli php5-curl php5-gd php5-imagick php5-json php5-mcrypt php5-memcache php5-mysql php5-readline php5-sqlite php5-xcache`

Utilisateur système "seenthis" : 
`adduser --system --no-create-home --shell /usr/sbin/nologin --group --disabled-login seenthis`

Répertoires pour l'instance de production : 
`     mkdir /var/www/seenthis.net`
`     mkdir /var/www/seenthis.net/conf`
`     mkdir /var/www/seenthis.net/conf/logrotate`
`     mkdir /var/www/seenthis.net/conf/mysql`
`     mkdir /var/www/seenthis.net/conf/nginx`
`     mkdir /var/www/seenthis.net/conf/php`
`     mkdir /var/www/seenthis.net/conf/spip`
`     mkdir /var/www/seenthis.net/log`
`     mkdir /var/www/seenthis.net/public_html`

Pool PHP-FPM pour SeenThis : 

`echo "`

`[seenthis]`

`prefix = /var/www/seenthis.net`

`user = seenthis`

`group = seenthis`

`listen = /var/run/php5-fpm.seenthis.sock`

`listen.owner = www-data`

`listen.group = www-data`

`listen.allowed_clients = 127.0.0.1`

`pm = dynamic`

`pm.max_children = 30`

`pm.start_servers = 5`

`pm.min_spare_servers = 5`

`pm.max_spare_servers = 10`

`pm.max_requests = 500`

`access.log = log/php-fpm.access.log`

`slowlog = log/php-fpm.slow.log`

`request_slowlog_timeout = 1m`

`chdir = /`

`php_admin_value[error_log] = log/php-fpm.error.log`

`php_admin_flag[log_errors] = on`

`" > /var/www/seenthis.net/conf/php/seenthis.conf`

`ln -s /var/www/seenthis.net/conf/php/seenthis.conf /etc/php5/fpm/pool.d/seenthis.conf`

