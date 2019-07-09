Fichiers de conf de nginx

`/etc/nginx/conf.d/default.conf`
```
# Tout ce qui n'est pas dans les autre conf est redirige
server {
   listen 80;
   server_name _;
   return 301 https://seenthis.net$request_uri;
}

# catch-all https (ex. https://static1.seenthis.net)
server {
   listen 8080;
   server_name _;
   return       301 http://seenthis.net$request_uri;
}
```

`/etc/nginx/conf.d/seen.li.conf`
```
server {
    listen 80;
    server_name seen.li;
    return 301 https://seen.li$request_uri;
}

server {
#   listen 80;
    listen 8080;
    server_name seen.li;

    location / {
        rewrite ^/(.+)$   https://seenthis.net/index.php?action=seenli&me=$1  permanent;
        rewrite ^ https://seenthis.net/ permanent;
   }
}
```

`/etc/nginx/conf.d/seenthis.net.conf`
```
# Inutile d'ecouter sur le port 80
# Les redirections vers seenthis sont gerees par default.conf
server {
   listen 8080;
   server_name seenthis.net;

  access_log /var/www/seenthis.net/log/access.log combined buffer=256k flush=60m;
  error_log /var/www/seenthis.net/log/error.log crit;

  root /var/www/seenthis.net/public_html;

  location ~ ^/(tmp|config)/{
    deny all;
  }

  location ~ ^/robots\.txt$ {
    access_log off;
    try_files    $uri /spip.php?page=robots.txt;
  }

  location ~ ^/sitemap\.xml$ {
    access_log off;
    try_files    $uri /spip.php?page=sitemap.xml;
  }

  location ~ ^/favicon\.ico$ {
    access_log off;
    try_files    $uri /spip.php?page=favicon.ico;
  }

  location ~ ^/recherche/?$ {
    rewrite ^/recherche/?$     /spip.php?page=sphinx                 last;
  }

  location ~ ^/li/ {
    rewrite ^/li/(.*)$            /index.php?action=seenli&me=$1     last;
  }

  location ~ ^/api/ {
    rewrite ^/(api/messages.*)$   /index.php?action=api              last;
    rewrite ^/(api/people.*)$     /index.php?action=api_auteur       last;
    rewrite ^/api/url/(.*)$       /index.php?action=api_url&code=$1  last;
  }

  location / {
    index index.php spip.php;
    try_files    $uri $uri/ /spip.php?q=$uri&$args;
  }

  include /etc/nginx/conf/staticfiles.conf;
  include /etc/nginx/conf/php5.conf;
  include /etc/nginx/conf/drop.conf;
}

```