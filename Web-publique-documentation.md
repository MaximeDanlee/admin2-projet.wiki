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

## Ajout, modification et suppression
Dans le cas où il faut ajouter un site internet il faut : 
Rajouter dans le Dockerfile 
* la création du dossier qui contiendra les fichiers html, css, ... (RUN mkdir etc/nginx/html/nom du fichier)
* copier les fichiers html dans le dossier (COPY ./nom du fichier/index.html /etc/nginx/html/nom du fichier/index.html)
* rajouter un serveur dans le fichier etc/nginx/nginx.conf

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

##  Mettre à jour:
sudo apt-get update;   
sudo apt-get upgrade;  
service nginx restart;  
service php7.4-fpm restart;

##  Trouver erreur serveur Nginx:
Logs :  
/var/log/nginx/error.log  
etc/nginx/main_error.log  
  
logs serveurs :  
/etc/nginx/b2b_error.log  
/etc/nginx/www_error.log  