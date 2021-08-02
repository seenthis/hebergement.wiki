Comme ça arrive "souvent", voici la procédure pour régler le problème :

```shell
service mysql stop
cd /var/lib/mysql/stdev
myisamchk spip_syndic
```

Si ça râle, on fini par lancer un `myisamchk -r -f -o spip_syndic` qui prend son temps mais fait bien le job, puis relancer mysql bien sûr `service mysql start`.

À noter qu'on pourrait accélérer le process en ajustant certaines valeur cf https://mariadb.com/kb/en/memory-and-disk-use-with-myisamchk/

> For example, if you have more than 512MB available to allocate to the process, the following settings could be used:

```
myisamchk 
  --myisam_sort_buffer_size=256M
  --key_buffer_size=512M
  --read_buffer_size=64M
  --write_buffer_size=64M
```

Ce qui donne la commande suivante `myisamchk -r -f -o --myisam_sort_buffer_size=512M --key_buffer_size=1024M --read_buffer_size=128M --write_buffer_size=128M spip_syndic`.