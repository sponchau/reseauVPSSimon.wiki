 - ## Description
Ce dépot contient les configurations DNS pour un serveur DNS dans une image docker.
Ce container docker se trouve sur le vps de Simon.

 - ## Comment le créer?
Pour lancer le dépot, on utilise la commande :
- sudo docker run -itd --name=DNS -p 53:53 -p 53:53/udp ubuntu    (la première fois)
- sudo docker run -itd --name=DNS -p 53:53 -p 53:53/udp simponchau/dns   (pour lancer depuis l'image que l'on a créer)
- sudo docker run -itd --name=DNS2 -p 53:53 -p 53:53/udp -v /home/simon/partage/dns/config:/etc/bind ubuntu (avec volumes partagés)

 - ## Comment le configurer?
Il fonctionne avec bind. Pour l'installer ==> apt-get install bind9
- Le fichier de zone du dns est confguré dans le fichier /etc/bind/db.ephec-ti.
- La zone est déclarée dans le fichier /etc/bind/named.conf.local.
