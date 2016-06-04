 - ## Description
Ce serveur web est accessible uniquement par les employés.
Ce container docker se trouve sur le vps de Dimitri.

 - ## Comment le créer?
Pour lancer le serveur web, on utilise cette commande : 
- sudo docker run -itd --name=intranet -p 80:80 ubuntu (la première fois)
- sudo docker run -itd --name=WEB -p 80:80 simponchau/intranet (pour lancer depuis l'image que l'on a créer)

 - ## Comment le configurer?
Il fonctionne avec apache. Pour l'installer ==> apt-get install apache2
- La page html se trouve dans le fichier /var/www/html
- Les config se trouvent dans /etc/apache2
- Pour modifier les droits d'accecibilité il faut aller dans /etc/apache2/apache2.conf et dans <Directory /var/www/> mettre les deux lignes suivantes : 

allow from 193.190.65.65

deny from all

- ## webdav
webdav vas permettre le partage de fichiers. pour le configurer : 

- a2enmod dav
- a2enmod dav_fs
- service apache2 restart
- mkdir /webdav
- chown www-data /webdav
- adduser simon
- apt-get install apache2-utils
- htpasswd -c /etc/apache2/webdav.password simon
- chown root:www-data /etc/apache2/webdav.password
- chmod 640 /etc/apache2/webdav.password

dans apache(/etc/apache2/apache2.conf) ajouter après \<Directory /var/www/\>...\</Directory\>: 

- Alias /webdav /webdav

- \<Location /webdav\>
   -    Options Indexes
   -    DAV On
   -    AuthType Basic
   -    AuthName "webdav"
   -    AuthUserFile /etc/apache2/webdav.password
   -    Require valid-user
- \</Location\><br>

puis redémarrer : service apache2 restart<br>
pour consulter les dossiers sur un navigateur : intranet.wt12.ephec-ti.be/webdav

<h4>Sur le client</h4>
sudo apt-get install cadaver<br>
cd ~ <br>
touch testfile <br>
cadaver http://intranet.wt12.ephec-ti.be/webdav <br>
put testfile <br><br>
pour le modifier : edit testfile<br><br>
pour faire un dossier : mkdir hello






