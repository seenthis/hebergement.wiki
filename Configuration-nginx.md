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

  # prevent access to ./directories and files
  location ~ (?:^|/)\. {
    deny all;
  }

  location ^~ /.well_known/ {
   allow all;
  }

  location ~ ^/(tmp|config)/{
   deny all;
  }

  location ~ ^/robots\.txt$ {
    rewrite ^/robots\.txt$    /spip.php?page=robots.txt     last;
  }

  location ~ ^/sitemap\.xml$ {
    rewrite ^/sitemap\.xml$    /spip.php?page=sitemap.xml     last;
  }

  location ~ ^/favicon\.ico$ {
    rewrite ^/favicon\.ico$    /spip.php?page=favicon.ico     last;
  }

  location ~ ^/message/([0-9]+)$ {
    rewrite ^/message/([0-9]+)$     /spip.php?page=message&id_me=$1  last;
  }

  location ~ ^/sites/([0-9]+)$ {
    rewrite ^/sites/([0-9]+)$       /spip.php?page=site&id_syndic=$1 last;
  }

  location ~ ^/people/([0-9]+)$ {
    rewrite ^/people/?$    /spip.php?page=people                     last;
  }

  location ~ ^/recherche/?$ {
    rewrite ^/recherche/?$     /spip.php?page=sphinx                 last;
  }

  location ~ ^/li/ {
    rewrite ^/li/(.*)$            /index.php?action=seenli&me=$1     last;
  }

  location ~ ^/tag/ {
    rewrite ^/(tag/.*)$        /spip.php                             last;
  }

  location ~ ^/tags/ {
    rewrite ^/tags/?$      /spip.php?page=tags                       last;
    rewrite ^/(tags/.*)\$$     /$1?page=mot_fin                      last;
    rewrite ^/(tags/.*)\*$     /$1?page=mot_flou                     last;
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