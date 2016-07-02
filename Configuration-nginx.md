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