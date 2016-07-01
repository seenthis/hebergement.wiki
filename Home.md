Je commence à noter ce qui a été fait sur la machine ici en vrac (on ragera plus tard) :

* le favicon est un symlink à la racine vers l'orginal dans plugins/seenthis_squelettes
* l'écran de sécurité est dans securite/ à la racine et symlinké dans config/ecran_securite
* modification de config/mes_options.php pour laisser passer le robot de uptimerobot `AND !preg_match('/google/i', $_SERVER['HTTP_USER_AGENT'])` => `AND !preg_match('/google|uptimerobot/i', $_SERVER['HTTP_USER_AGENT'])`
