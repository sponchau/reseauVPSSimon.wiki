# Projet réseau

## Général
 - ### Commit
- sudo docker commit B2B simponchau/b2b
- sudo docker push simponchau/b2b
- pour se connecter : sudo docker login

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
Ce container contient l'infrastructure VOIP et utilise Asterisk
Ce container se trouve sur le vps de Simon et à  l'adresse ip 172.17.0.4

### Comment le créer?

### Comment le configurer?
Tout d'abord, avoir une distribution à jour : 
- sudo apt-get update
- sudo apt-get upgrade 

Nous procédons ensuite à l'installation des dépendances : 
- sudo apt-get install build-essential libxml2-dev libncurses5-dev linux-headers-`uname -r` libsqlite3-dev libssl-dev

On télécharge la dernière version d’Asterisk et on l’installe : 
- mkdir /usr/src/asterisk
- cd /usr/src/asterisk
- wget http://downloads.asterisk.org/pub/telephony/asterisk/asterisk-11-current.tar.gz
- tar -xvzf asterisk-11-current.tar.gz
- cd asterisk-11.22.0                        
- ./configure
- make menuselect

Dans le menu qui s'affiche, allez dans
- Core Sound Package et cochez CORE-SOUNDS-FR-ULAW
- Music On Hold File Packages, décochez MOH-OPSOUND-WAV et cochez MOH-OPSOUND-ULAW
- Extras Sound Packages et cochez EXTRA-SOUNDS-FR-ULAW

Terminer l’installation : 
- make
- make install
- make samples
- make config

Lancez Asterisk:
- /etc/init.d/asterisk start

Lancez la console Asterisk:
- asterisk -rvvvv

Configurer la langue du son dans /etc/asterisk/sip.conf:
- language=fr ; Default language setting for all users/peers

 Configurer les utilisateurs dans /etc/asterisk/users.conf:
- [general]
- hasvoicemail = yes
- hassip = yes
- hasiax = yes
- callwaiting = yes
- threewaycalling = yes
- callwaitingcallerid = yes
- transfer = yes
- canpark = yes
- cancallforward = yes
- callreturn = yes
- callgroup = 1
- pickupgroup = 1
- nat = yes

Créer les utilisateurs:
- [6001]			; Numéro SIP
- type=friend			; Type d'objet SIP (friend = utilisateur)
- host=dynamic			; Vous pouvez vous connecter a ce compte SIP a partir de n’importe quelle adresse IP
- dtmfmode=rfc2833		; Mode du DTMF
- disallow=all			; Désactiver tous les codecs
- allow=ulaw			; Activer les codecs µlaw
- fullname = Simon Ponchau	; Nom complet de l'utilisateur (ce qui s'affichera sur le téléphone)
- username = simon		; Nom d'utilisateur
- secret=secret			; Mot de passe
- context = work		; Contexte (exploité par le fichier extensions.conf)

- [6002]			; Numéro SIP
- type=friend			; Type d'objet SIP (friend = utilisateur)
- host=dynamic			; Vous pouvez vous connecter a ce compte SIP a partir de n’importe quelle adresse IP
- dtmfmode=rfc2833		; Mode du DTMF
- disallow=all			; Désactiver tous les codecs
- allow=ulaw			; Activer les codecs µlaw
- fullname = Dimitri Verdonck	; Nom complet de l'utilisateur (ce qui s'affichera sur le téléphone)
- username = dim		; Nom d'utilisateur
- secret=secret			; Mot de passe
- context = work		; Contexte (exploité par le fichier extensions.conf)

### Configuration des boîtes vocales:

Ajouter les lignes ci dessous dans voicemail.conf
- ;serveremail=maison-voicemail@test.com (mettre en commentaire)
- [work]
- 6001 => ,Simon Ponchau ; Pas de password (sinon, ajouter psswd devant ",") 
- 6002 => ,Verdonck Dimitri ; Pas de password (sinon, ajouter psswd devant ",")
Modifier extensions.conf
- [work]
- exten => _6XXX,1,Dial(SIP/${EXTEN},20)
- exten => _6XXX,2,VoiceMail(${EXTEN}@work) Cette ligne permet donc de de basculer sur la boîte vocale de l’utilisateur appellé s’il n’y a pas de réponse au bout de 20 secondes.

- ;Numéro de la boite vocale
- exten => 600,1,VoiceMailMain(${CALLERID(num)}@work) Cette ligne sert a mettre en place un numéro pour que nos utilisateurs puissent consulter leurs boîtes vocales.

## Serveur Mail

 - ### Description
Ce dépot contient les configurations mail pour un serveur mail dans une image docker.
Ce container docker se trouve sur le vps de Cyril.

 - ### Comment le créer?
Pour lancer le dépot, on utilise la commande :
- sudo docker run -itd --name=mail -h wt12.ephec-ti.be -p 25:25 -p 587:587 -p 465:465 -p 110:110 -p 995:995 -p 143:143 -p 993:993 -v /partage/mail/postix:/etc/postfix -v /partage/mail/dovecot:/etc/dovecot ubuntu  (la première fois)
- sudo docker run -itd --name=mail5 -h wt12.ephec-ti.be -p 25:25 -p 587:587 -p 465:465 -p 110:110 -p 995:995 -p 143:143 -p 993:993 simponchau/mail3

 - ### Comment le configurer?
Il fonctionne avec Postfix et dovecot. Pour l'installer ==> apt-get install postfix,  apt-get install dovecot-imapd, apt-get install dovecot-pop3d
Pour créer un nouvel utilisateur, il faut ajouter un utilisateur au système.

- #### Postfix
- Pour la configuration de postfix : myhostname = mail.wt12.ephec-ti.be et myorigine = wt12.ephec-ti.be
- Dans /etc/postfix/main.cf ajouter =>

home_mailbox = Maildir/

 virtual_maps = hash:/etc/postfix/virtual	#sert pour la redirection


- Dans /etc/postfix/master.cf décommenter =>

submission inet n       -       -       -       -       smtpd

smtps     inet  n       -       -       -       -       smtpd

- pour la redirection ajouter un fichier virtual dans /etc/postfix et mettre dedans : contact@wt12.ephec-ti.be kevin@wt12.ephec-ti.be

- #### Dovecot

- ajouter dans /etc/dovecot/dovecot.conf =>

protocols = imap pop3

mail_location = maildir:~/Maildir
