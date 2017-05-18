**Compiler sphinx:**

`cd ~/sphinx/`

`git clone https://github.com/sphinxsearch/sphinx/ sphinx-src && cd sphinx-src`

`apt-get install libmysqld-dev libstemmer-dev build-essential`

`./configure --with-libstemmer --with-mysql --with-static-mysql --with-mysql-libs=/usr/lib/x86_64-linux-gnu/`

`make && make install`

Puis copie depuis l'ancien hébergement : 
* du script /etc/init.d/sphinx 
* et du répertoire /var/local/sphinx/ et de son contenu

Quelques lignes de finitions indispensables : 

`adduser --system --no-create-home --shell /usr/sbin/nologin --group --disabled-login sphinx`

`chown sphinx.sphinx /var/local/sphinx -R`

`update-rc.d sphinx defaults`

`update-rc.d sphinx enable`

Démarrer sphinx :

`/etc/init.d/sphinx start`

**Tester :**

`echo "select uri from seenthis where match('sphinx');" | mysql -h127.0.0.1 -P9306`

Remarque BigGrizzly : si l'index est vide, ça ne ramène rien.

**Réindexer sphinx :**

(sphinx patché ou supérieur à 2015 cf. http://sphinxsearch.com/bugs/view.php?id=2375)

`php ./plugins/seenthis_sphinx/cli_indexer.php tout`

Remarque BigGrizzly : Il y a des avertissements, mais à priori, ça ne dérange pas l'indexation.