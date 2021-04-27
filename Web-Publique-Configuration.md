# Configuration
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

### Différent site web :
* b2b.l2-2.ephec-ti.be
* www.l2-2.ephec-ti.be

### État d'avancement :
- [x] configuration des serveurs web 
- [x] configuration du service php
- [x] Création de la page php (b2b)
- [x] Création de la page html (www)
- [x] Mise en place du serveur MySql
- [x] Création de la base de données ainsi que les utilisateurs
- [x] Https => voir sécurité

### Liens fichiers de configuration :   
[Nginx.conf](https://github.com/MaximeDanlee/admin2-projet/blob/main/web%20publique/nginx.conf) => configuration principale des serveurs web  
[Dockerfile](https://github.com/MaximeDanlee/admin2-projet/blob/main/web%20publique/Dockerfile) => mise en place du serveur nginx  
[b2b index.php/process.php](https://github.com/MaximeDanlee/admin2-projet/tree/main/web%20publique/B2B) => Page php formulaire  
[www index.html](https://github.com/MaximeDanlee/admin2-projet/blob/main/web%20publique/www/index.html) => page statique  
[docker-compose](https://github.com/MaximeDanlee/admin2-projet/blob/main/web%20publique/docker-compose.yml) => docker-compose des services  



