- ## Description
Ce serveur Web est accessible par tous les utilisateurs d'internet et est addressé à tous les clients.
Ce container docker se trouve sur le vps de Simon.

- ## Comment le créer?
Pour lancer le serveur web, on utilise cette commande : 
- sudo docker run -itd --name=WEB -p 80:80 ubuntu (la première fois)
- sudo docker run -itd --name=WEB -p 80:80 simponchau/web (pour lancer depuis l'image que l'on a créer)
- sudo docker run -itd --name=WEB -p 80:80 -v /home/simon/partage/web/config:/etc/apache2 -v /home/simon/partage/web/page:/var/www ubuntu (avec volumes partagés)

- ## Comment le configurer?
Il fonctionne avec apache. Pour l'installer ==> apt-get install apache2
- La page html se trouve dans le fichier /var/www/html
- Les config se trouvent dans /etc/apache2
Installer php
- sudo apt-get install libapache2-mod-php5 php5

