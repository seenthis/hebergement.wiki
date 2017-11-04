Ces scripts sont disponibles dans `root/scripts' :

``` sh
# /root/scripts/view-agent-seenthis.sh
# pour avoir les bots (affiche la liste des user-agent classés par nombre d'ocurences)
grep -v " 503 " /var/www/seenthis.net/log/nginx.access.log | tail -500 | cut -d '"' -f6 | sort | uniq -c | sort -n -r | head
```

``` sh
# /root/scripts/view-ips-seenthis.sh
# pour avoir les IPs (affiche la liste des IPs classés par nombre d'ocurences)
grep -v " 503 " /var/www/seenthis.net/log/nginx.access.log | tail -500 | cut -d '"' -f6 | sort | uniq -c | sort -n -r | head
```

``` sh
# /root/scripts/view-netstat-443.sh
# pour avoir les IP de ceux qui occupent les connexions sans les libérer (affiche la liste des IPs classés par nombre d'ocurences)
grep -v " 503 " /var/www/seenthis.net/log/nginx.access.log | tail -500 | cut -d '"' -f6 | sort | uniq -c | sort -n -r | head
```