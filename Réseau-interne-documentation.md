# Documentation



## Test des services commandes :
### Résolveur:
- named-checkconf /etc/bind/named.conf
  Permet de vérifier le fichier named.conf  
### SOA:
- named-checkconf /etc/bind/named.conf
  Permet de vérifier le fichier named.conf  
- named-checkzone woodytoys.intern /etc/bind/master/woodytoys.intern  
  Permet de vérifier le fichier de zone  
### Web:
- nginx -t
  permet de vérifier l'état du service nginx  
- php-fpm7.4 -t 
  permet de vérifier l'état du service nginx  
  
## Démarrage des services , commandes : 
### Résolveur:
- named -c /etc/bind/named.conf -g 
### SOA:
- named -g
### Web:
- service nginx start
- service php7.4-fpm start
### Mysql : 
- service mysql start

## Ajout d'un nouvelle utilisateur Mysql :
- CREATE USER 'example_user'@'adresse_ip_user' IDENTIFIED WITH mysql_native_password BY 'password';
- GRANT ALL ON example_database.* TO 'example_user'@'adresse_ip_user';

## Ajout d'une nouvelle page Web : 
- Copier/coller dans le répertoire du site "/etc/nginx/html/nom_du_site/"

## Troubleshooting
1. D'abord vérifier si l'on peut ping chaque serveur avec la commande **ping**.
2. Tester la commande "dig www.woodytoys.intern" avec l'host
3. Si cela ne fonctionne pas test la commande dig @172.16.128.2 www.woodytoys.intern"  
3.1 Si cela fonctionne le problème vient du résolveur, il faut donc vérifier les forwards du résolveur avec la commande:  
  "named-checkconf /etc/bind/named.conf"   
3.2 Si cela fonctionne pas le problème vient du SOA, il faut donc vérifier le named.conf et le fichier de zone avec les commandes:   
  "named-checkconf /etc/bind/named.conf"   
  "named-checkzone woodytoys.intern /etc/bind/master/woodytoys.intern"

4. Lancer un navigateur et taper www.woodytoys.intern/
5. Vérifier d'abord que tous les services sont lancés (voir commandes démarrage de service)
5.1 Ensuite vérifier les logs
Logs :
- /var/log/nginx 
- /var/log/php
- /var/log/mysql  
Pour le serveur Mysql :  
Vérifier que vous autorisez les connexions à distance dans le fichier ("/etc/mysql/mysql.conf.d/mysqld.cnf", bind adress : 0.0.0.0)  
Pour le serveur nginx:   
Vérifier le fichier "/etc/nginx/nginx.conf"  

