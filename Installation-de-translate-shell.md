(pour le bouton "traduire avec google")

charger trans depuis le site https://www.soimort.org/translate-shell/ (et pas en debian !) et l'installer en exécutable dans /usr/local/bin/

````
wget git.io/trans
mv trans /usr/local/bin/trans
chmod +x /usr/local/bin/trans
```

pour tester : `# trans -b :fr 'Saluton, Mondo'`

j'ai dû aussi installer une dépendance `apt-get install libfribidi-bin`

enfin indiquer `define('_TRANSLATESHELL_CMD', '/usr/local/bin/trans');` dans config/mes_options