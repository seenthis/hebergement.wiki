Fichiers de conf de nginx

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
# Les autres redirections sont gerees par default.conf
server {
   listen 8080;
   server_name seenthis.net;
 
  access_log /var/www/seenthis.net/log/access.log combined buffer=256k flush=60m;
  error_log /var/www/seenthis.net/log/error.log crit;

  root /var/www/seenthis.net/public_html;

  # # prevent access to ./directories and files
  # location ~ (?:^|/)\. {
  #  deny all;
  # }

  location ^~ /.well_known/ {
   allow all;
  }

  location ~^/(tmp|config)/{
   deny all;
  }

  location / {
    index index.php spip.php;

    # Quelques fichiers standards générés par spip et devant être
    # a des URL précises.
    rewrite ^/robots\.txt$    /spip.php?page=robots.txt     last;
    rewrite ^/favicon\.ico$   /spip.php?page=favicon.ico    last;
    rewrite ^/sitemap\.xml$   /spip.php?page=sitemap.xml    last;

    rewrite ^/message/([0-9]+)$     /spip.php?page=message&id_me=$1  last;
    rewrite ^/sites/([0-9]+)$       /spip.php?page=site&id_syndic=$1 last; 

    rewrite ^/people/?$    /spip.php?page=people                     last;
    rewrite ^/tags/?$      /spip.php?page=tags                       last;

    rewrite ^/recherche/?$     /spip.php?page=sphinx                 last;

    rewrite ^/(tags/.*)\$$     /$1?page=mot_fin                      last;
    rewrite ^/(tags/.*)\*$     /$1?page=mot_flou                     last;
    rewrite ^/(tag/.*)$        /spip.php                             last;

    rewrite ^/(api/messages.*)$   /index.php?action=api              last;
    rewrite ^/(api/people.*)$     /index.php?action=api_auteur       last;
    rewrite ^/api/url/(.*)$       /index.php?action=api_url&code=$1  last;
    rewrite ^/li/(.*)$            /index.php?action=seenli&me=$1     last;

    try_files    $uri $uri/ /spip.php?q=$uri&$args;
  }

  include /etc/nginx/conf/staticfiles.conf;
  include /etc/nginx/conf/php5.conf;
  include /etc/nginx/conf/drop.conf;
}
```