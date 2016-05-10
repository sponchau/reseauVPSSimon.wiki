## Description
Ce container contient l'infrastructure VOIP et utilise Asterisk
Ce container se trouve sur le vps de Simon et à  l'adresse ip 172.17.0.4

## Comment le créer?

## Comment le configurer?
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

## Configuration des boîtes vocales:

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
