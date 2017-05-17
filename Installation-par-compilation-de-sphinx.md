Compiler sphinx:

`cd ~/sphinx/`

`git clone https://github.com/sphinxsearch/sphinx/ sphinx-src && cd sphinx-src`

`apt-get install libstemmer-dev build-essential`

`./configure --with-libstemmer`

`make && make install`

Puis copie de /etc/init.d/sphinx et /var/local/sphinx/

Démarrer sphinx - à corriger pour systemctl :

`/etc/init.d/sphinx start`

Tester : 

`echo "select uri from seenthis where match('sphinx');" | mysql -h127.0.0.1 -P9306`

Réindexer sphinx
(sphinx patché ou supérieur à 2015 cf. http://sphinxsearch.com/bugs/view.php?id=2375)

`php ./plugins/seenthis_sphinx/cli_indexer.php tout`
