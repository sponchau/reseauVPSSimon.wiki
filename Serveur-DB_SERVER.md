# Description
Cette base de donnée contient les informations nécessaires à la base de donnée et n'est accessible que par celui-ci. Ce container docker se trouve sur le vps de Cyril.

## Comment le créer?
Créer container:
- sudo docker run -itd --name=DB_SERVER ubuntu
- sudo docker start DB_SERVER
- sudo docker attach DB_SERVER

## Comment le configurer?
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