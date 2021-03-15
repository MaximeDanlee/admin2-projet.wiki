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
         |          | --index.html
         |    |--wwww
         |          | --index.html
         | -- conf.d
              | --default.conf
</pre>

## Ajout, modification et suppression
Dans le cas où il faut ajouter un site internet il faut : 
Rajouter dans le Dockerfile 
* la création du dossier qui contiendra les fichiers html, css, ... (RUN mkdir etc/nginx/html/nom du fichier)
* copier les fichiers html dans le dossier (COPY ./nom du fichier/index.html /etc/nginx/html/nom du fichier/index.html)
* rajouter une route dans le fichier etc/nginx/conf.d/default.conf

<pre>
------------------------------------------
location /nom du dossier/ {
       root   /etc/nginx/html/nom du dossier;
       index  index.html index.htm;
   }
------------------------------------------
</pre>

##  Trouver erreur serveur Nginx:
sudo cat /var/log/nginx/error.log