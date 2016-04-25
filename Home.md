# Projet réseau

## Général
 - ### Commit
- sudo docker commit B2B simponchau/b2b
- sudo docker push simponchau/b2b

 - ### commandes github
- git init
- git add dossiersAAjouter
- git commit -m "mon message"
- git remote add origin https://github.com/sponchau/repository.git
- git push -u origin master

## Serveur DNS

 - ### Description
Ce dépot contient les configurations DNS pour un serveur DNS dans une image docker.
Ce container docker se trouve sur le vps de Simon.

 - ### Comment le créer?
Pour lancer le dépot, on utilise la commande :
- sudo docker run -itd --name=DNS -p 53:53 -p 53:53/udp ubuntu    (la première fois)
- sudo docker run -itd --name=DNS -p 53:53 -p 53:53/udp simponchau/dns   (pour lancer depuis l'image que l'on a créer)
- sudo docker run -itd --name=DNS2 -p 53:53 -p 53:53/udp -v /home/simon/partage/dns/config:/etc/bind ubuntu (avec volumes partagés)

 - ### Comment le configurer?
Il fonctionne avec bind. Pour l'installer ==> apt-get install bind9
- Le fichier de zone du dns est confguré dans le fichier /etc/bind/db.ephec-ti.
- La zone est déclarée dans le fichier /etc/bind/named.conf.local.

## Serveur WEB

 - ### Description
Ce serveur Web est accessible par tous les utilisateurs d'internet et est addressé à tous les clients.
Ce container docker se trouve sur le vps de Simon.

 - ### Comment le créer?
Pour lancer le serveur web, on utilise cette commande : 
- sudo docker run -itd --name=WEB -p 80:80 ubuntu (la première fois)
- sudo docker run -itd --name=WEB -p 80:80 simponchau/web (pour lancer depuis l'image que l'on a créer)
- sudo docker run -itd --name=WEB -p 80:80 -v /home/simon/partage/web/config:/etc/apache2 -v /home/simon/partage/web/page:/var/www ubuntu (avec volumes partagés)

 - ### Comment le configurer?
Il fonctionne avec apache. Pour l'installer ==> apt-get install apache2
- La page html se trouve dans le fichier /var/www/html
- Les config se trouvent dans /etc/apache2

## Serveur B2B

 - ### Description
Ce serveur Web est accessible par tous les utilisateurs d'internet et est addressé aux autres entreprises.
Ce container docker se trouve sur le vps de Cyril.

 - ### Comment le créer?
Pour lancer le serveur web, on utilise cette commande : 
- sudo docker run -itd --name=B2B -p 80:80 ubuntu (la première fois)
- sudo docker run -itd --name=B2B -p 80:80 simponchau/b2b (pour lancer depuis l'image que l'on a créer)

 - ### Comment le configurer?
Il fonctionne avec apache et php car il communique avec la base de donnée à l'aide de celui-ci. Pour les installer ==> 
- apt-get install php5-common libapache2-mod-php5 php5-cli
- apt-get install apache2

 - ### Configs
- La page html se trouve dans le fichier /var/www/html
- Les config se trouvent dans /etc/apache2

## Serveur intranet

 - ### Description
Ce serveur web est accessible uniquement par les employés.
Ce container docker se trouve sur le vps de Dimitri.

 - ### Comment le créer?
Pour lancer le serveur web, on utilise cette commande : 
- sudo docker run -itd --name=intranet -p 80:80 ubuntu (la première fois)
- sudo docker run -itd --name=WEB -p 80:80 simponchau/intranet (pour lancer depuis l'image que l'on a créer)

 - ### Comment le configurer?
Il fonctionne avec apache. Pour l'installer ==> apt-get install apache2
- La page html se trouve dans le fichier /var/www/html
- Les config se trouvent dans /etc/apache2
- Pour modifier les droits d'accecibilité il faut aller dans /etc/apache2/apache2.conf et dans <Directory /var/www/> mettre les deux lignes suivantes : 

allow from 193.190.65.65

deny from all


