# Configuration Apache
## httpd-vhosts.conf

Taper la commande suivante :

`sudo vi /etc/apache2/extra/httpd-vhosts.conf`

Ajouter les lignes suivantes à votre _httpd-vhosts.conf en modifiant bien le chemin :

    <VirtualHost *:80>
     DocumentRoot "/Users/iem/Desktop/Pokecards/Pokecards_WebService/web"
     ServerName pokecards.local
     ServerAlias pokecrads.local
     DirectoryIndex index.php
     ErrorLog "/Users/iem/Desktop/Pokecards/Pokecards_WebService/var/logs/error.log"
     CustomLog "/Users/iem/Desktop/Pokecards/Pokecards_WebService/var/logs/acces.log" common
     <Directory "/Users/iem/Desktop/Pokecards/Pokecards_WebService/web">
         Allow from all
         AllowOverride None
         Require all granted
     </Directory>
    </VirtualHost>

## /etc/hosts

Taper la commande suivante :

`sudo vi /etc/hosts`

Ajouter les lignes suivantes :

`127.0.0.1    pokecards.local`

### Vérification du fichier

    $ > sudo apachectl configtest
    Syntax OK
    $ > sudo apachectl (re)start