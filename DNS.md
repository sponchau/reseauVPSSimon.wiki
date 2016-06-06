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

 - ## fichier zone

$TTL 86400;<br>
$ORIGIN wt12.ephec-ti.be.<br>
@       IN      SOA     ns.wt12.ephec-ti.be. HE201236.students.ephec.be. (<br>
        2007060100; serial<br>
        3600; refresh<br>
        600;retry<br>
        86400; expire<br>
        3600); minimum TTL<br>
<br>

@       IN      NS      ns.wt12.ephec-ti.be.<br>
@       IN      MX      10      mail.wt12.ephec-ti.be.<br>
<br>
@      IN      SRV     voip.wt12.ephec-ti.be<br>
_sip._tcp.wt12.ephec-ti.be.    SRV     10      10      5060     voip.wt12.ephec-ti.be.<br>
_sip._udp.wt12.ephec-ti.be.    SRV     10      10      5060     voip.wt12.ephec-ti.be.<br>
voip   IN      A       51.255.40.223<br>
<br>
ns              A       51.255.40.223<br>
b2b             A       51.255.34.191<br>
intranet        A       51.255.34.128<br>
mail    IN      A       51.255.34.191<br>
www             CNAME   ns<br>
