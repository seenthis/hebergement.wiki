Comme ça arrive "souvent", voici la procédure pour régler le problème :

```shell
service mysql stop
cd /var/lib/mysql/stdev
myisamchk spip_syndic
```

Si ça râle, on fini par lancer un `myisamchk -r -f -o spip_syndic` qui prend son temps mais fait bien le job, puis relancer mysql bien sûr `service mysql start`.