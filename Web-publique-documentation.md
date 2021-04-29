## Organisation
Les fichiers sont organisés de la façon suivante : 

<pre>
/
|
--etc
    |
    --nginx
         |
         | --html
         |    |--B2B
         |          | --index.php
         |          | --process.php
         |    |--wwww
         |          | --index.html
         | 
         | --nginx.conf

</pre>

nginx.conf:  
Ce fichier permet de mettre en place les différents sites web, indiquer sur quel port écoute le serveur, la location des pages index, les logs du serveur,  
le nom du serveur, les différentes routes, les clés ssl, ...  
  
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
nom du servur (ex: www, b2b, ...)      IN      A		135.125.101.226
</pre> 


##  Mettre à jour:
* apt-get update;   
* apt-get upgrade;  
* service nginx restart;  
* service php7.4-fpm restart;

##  Trouver erreur serveur Nginx:
Logs :  
/var/log/nginx/error.log  
/etc/nginx/main_error.log  
  
logs serveurs :  
/etc/nginx/b2b_error.log  
/etc/nginx/www_error.log  