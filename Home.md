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
- La page php se trouve dans le fichier /var/www/html/index.php
- Les config se trouvent dans /etc/apache2

## Serveur DB_SERVER

## Description
Cette base de donnée contient les informations nécessaires à la base de donnée et n'est accessible que par celui-ci. Ce container docker se trouve sur le vps de Cyril.

### Comment le créer?
Créer container:
- sudo docker run -itd --name=DB_SERVER ubuntu
- sudo docker start DB_SERVER
- sudo docker attach DB_SERVER

### Comment le configurer?
Installer service:
- apt-get install mysql-server
- (PSSWD = C******1)
- service mysql start

Fichier de conf:
- (How To Enable Remote Access to MySQL Database Server On Kubuntu) 
- modifier /etc/mysql/my.cnf :	 
   1. #skip-external-locking --> mettre en commentaire
   2. bind-address = 172.17.0.4 --> mettre l'IP de la DB (IP du container DB_SERVER) car a la base, mysql ne se connecte qu'en localhost

MySQL:
- mysql -u root -p
- create database team;
- use team;
- GRANT SELECT ON team.* TO root@'172.17.0.2' IDENTIFIED BY 'C******1';
  1. Creer un USER(root),IP(B2B)
- GRANT SELECT,INSERT,DELETE ON team TO root@'172.17.0.2' IDENTIFIED BY 'C******1';
- FLUSH PRIVILEGES;
  1. To tell the server to reload the grant tables
  2. select * from mysql.user where User='root'; (list of privileges)
- create table authors(id int, name varchar(20));
- insert into authors(id, name) values (1, "Dimitri");
- insert into authors(id, name) values (2, "Simon");
- insert into authors(id, name) values (3, "Cyril");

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

## Sereur VOIP

### Description
Ce container se trouve sur le vps de Simon et à  l'adresse ip 172.17.0.4



