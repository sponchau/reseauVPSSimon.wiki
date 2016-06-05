 - ## Description
Ce dépot contient les configurations mail pour un serveur mail dans une image docker.
Ce container docker se trouve sur le vps de Cyril.<br>
l'adresse générique est contact@wt12.ephec-ti.be et ses mail sont redirigés vers kevin@wt12.ephec-ti.be.

 - ## Comment le créer?
Pour lancer le dépot, on utilise la commande :
- sudo docker run -itd --name=mail -h wt12.ephec-ti.be -p 25:25 -p 587:587 -p 465:465 -p 110:110 -p 995:995 -p 143:143 -p 993:993 -v /partage/mail/postix:/etc/postfix -v /partage/mail/dovecot:/etc/dovecot ubuntu  (la première fois)
- sudo docker run -itd --name=mail5 -h wt12.ephec-ti.be -p 25:25 -p 587:587 -p 465:465 -p 110:110 -p 995:995 -p 143:143 -p 993:993 simponchau/mail3

 - ## Comment le configurer?
Il fonctionne avec Postfix et dovecot. Pour l'installer ==> apt-get install postfix,  apt-get install dovecot-imapd, apt-get install dovecot-pop3d
Pour créer un nouvel utilisateur, il faut ajouter un utilisateur au système.

- ### Postfix
- Pour la configuration de postfix : myhostname = mail.wt12.ephec-ti.be et myorigine = wt12.ephec-ti.be
- Dans /etc/postfix/main.cf ajouter =>

home_mailbox = Maildir/

 virtual_maps = hash:/etc/postfix/virtual	#sert pour la redirection


- Dans /etc/postfix/master.cf décommenter =>

submission inet n       -       -       -       -       smtpd

smtps     inet  n       -       -       -       -       smtpd

- pour la redirection ajouter un fichier virtual dans /etc/postfix et mettre dedans : contact@wt12.ephec-ti.be kevin@wt12.ephec-ti.be

- ### Dovecot

- ajouter dans /etc/dovecot/dovecot.conf =>

protocols = imap pop3

mail_location = maildir:~/Maildir


## Envoi mail
telnet 51.255.34.191 25 <br>

HELO wt12.ephec-ti.be <br>
MAIL FROM:kevin@wt12.ephec-ti.be<br>
RCPT TO:tonAdresseMail<br>

DATA<br>
Reply-to: kevin@wt12.ephec-ti.be<br>
Subject: test de message<br>
blabla<br>
.<br>
QUIT<br>