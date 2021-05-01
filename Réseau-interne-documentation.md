# Documentation

## Résolveur
<pre>
/
|
--etc
    |
    --bind
         |
         --named.conf                     // include tout les named.conf
         --named.conf.default_zones       // zone par défault comme la zone racine "."
         --named.conf.local               // ajouter "forward" pour nouvelle zone (ici SOA)
         --named.conf.options             // autoriser les clients

</pre>


## SOA 

<pre>
/
|
--etc
    |
    --bind
         |
         --named.conf                     // include tout les named.conf
         --named.conf.local               // ajouter nouvelle zone
         --named.conf.options             // autoriser les clients
         --master
               |
               -- woodytoys.be            // dns : RR
               -- 0.168.192.in-addr.arpa  // reverse

</pre>

## Web interne

<pre>
/
|
--etc
    |
    --nginx
         |
         | --html
         |    |--erp
         |          | --index.php
         |    
         nginx.conf //
           

</pre>

nginx.conf:
Ce fichier permet de mettre en place les différents sites web, indiquer sur quel port écoute le serveur, la location des pages index, les logs du serveur, le nom du serveur, les différentes routes, les clés ssl, ...

index.php/html:
Ces fichiers sont les pages principales du serveur, la page qui sera lancée en premier.

## Ajout, modification et suppression
Dans le cas où il faut ajouter un site internet il faut : 
* Créer le dossier qui contiendra les fichiers html, css, ... (mkdir etc/nginx/html/nom du fichier)
* Placer les fichiers html dans le dossier (/etc/nginx/html/nom du fichier/index.html)
* rajouter un serveur dans le fichier etc/nginx/nginx.conf
* rajouter un RR dans le serveur dns

<pre>
------------------------------------------
server {
   server_name "nom du site web";
   location /nom du dossier/ {
       root   /etc/nginx/html/nom du dossier;
       index  index.html index.htm index.php;
   }
}
------------------------------------------
</pre>

<pre>
nom du serveur (ex: www, b2b, ...)      IN      A	135.125.101.226
</pre> 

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

