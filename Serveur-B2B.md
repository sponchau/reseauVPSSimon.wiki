 - ### Description
Ce serveur Web est accessible par tous les utilisateurs d'internet et est addressé aux autres entreprises.
Ce container docker se trouve sur le vps de Cyril.

 - ## Comment le créer?
Pour lancer le serveur web, on utilise cette commande : 
- sudo docker run -itd --name=B2B -p 80:80 ubuntu (la première fois)
- sudo docker run -itd --name=B2B -p 80:80 simponchau/b2b (pour lancer depuis l'image que l'on a créer)

 - ## Comment le configurer?
Il fonctionne avec apache et php car il communique avec la base de donnée à l'aide de celui-ci. Pour les installer ==> 
- apt-get install php5-common libapache2-mod-php5 php5-cli
- apt-get install apache2

 - ## Configs
- La page php se trouve dans le fichier /var/www/html/index.php
- Les config se trouvent dans /etc/apache2