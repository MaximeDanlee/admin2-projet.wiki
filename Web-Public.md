### Traduction du CDC en besoins techniques.
Le client "WoodyToys" souhaite avoir un site web vitrine avec l'adresse "www.woodytoys.be",un second site connecté a une base de donnée pour ces revendeur, ce site sera accessible par "b2b.woodytoys.be"


## Besoins techniques
Le client demande un site web public pour les clients potentiels, un second site web pour ces revendeurs et un réseau interne pour ces employées permettant de gérer l'outil ERP depuis l'entreprise.

* configuration du site b2b.l2-2.ephec-ti.be
* configuration du site www.l2-2.ephec-ti.be
* configuration d'un service php pour les pages web
* création de la bdd
* configuration de la bdd 

Le réseau interne sera hébergé sur nginx et pour la base de données MYSQL.

Pour la configuration des serveurs web nous auront un serveur Nginx, nous avons 2 répertoires contenant chacun les pages web des sites.
Dans les fichiers config, nous configurerons la localisation des pages web.

## Identification et comparaison des solutions disponibles
* Appache : Le logiciel libre Apache HTTP Server est un serveur HTTP créé et maintenu au sein de la fondation Apache, Appache est conçu pour prendre en charge plusieurs modules lui donnant des fonctionnalités en plus: interprétation de langage , serveur proxy, configuration de serveur.
 
* Ngnix : NGINX Open Source ou NGINX est un logiciel libre de serveur Web ainsi qu'un proxy inverse.

## Comparatif 
La plus grande différence entre Apache et nginx repose sur le design architectural. Ils se discernent par leurs moyen de traiter les connexions, des données sur le trafic et de répondre aux différentes conditions des serveurs. Appache propose une a approche basée sur les processus tandis que nginx opte plus sur une approche basée sur les évènements. 
Contrairement à Apache, Nginx est moins gourmand en consommation de mémoire et le fait qu'il travaille en asynchrone permet de traiter plus de requêtes à la seconde, même si Nginx n’a pas de système de configuration comme Apache donc, bien qu’il soit beaucoup plus efficace et rapide, ce dernier est moins modulable.


| Apache | NGINX |
|:-:|:-:|
| support Unix Linux et Windows  | support tous les systèmes UNIX et Windows partiellement |
| Très populaire, beaucoup de documentation | moins populaire, beaucoup de documentation | 
| flexibilité de configuration, prend en charge la personnalisation du serveur Web via des modules | facile à configurer mais pas assez flexible pour prendre en charge les modules dynamiques et le chargement| 
| grande sécurité | une meilleure sécurité avec la base de code plus petite |


## Solution choisie
La solution pour laquelle nous avons optée sera la solution Nginx.
Nginx est réputé pour ses performances et sa faible consommation mémoire. Cela vient de son architecture : au lieu de dédier un processus ou un thread pour traiter chaque requête, il utilise un modèle événementiel. Cela lui permet notamment de tenir un grand nombre de connexions simultanées sans voir sa consommation mémoire s'envoler, des sites populaire comme github, wordpress l'ont choisi pour cette raison.
Il est aussi l'un des serveurs web les plus populaire, qui permet de gérer un site web sécurisé sans trop de problèmes.


source : (https://kinsta.com/fr/blog/nginx-vs-apache/) <br></br> (https://drupal.stackexchange.com/questions/71610/nginx-vs-apache-are-there-any-actual-usage-comparisons-and-statistcs-out-there) <br></br> 
(https://drupal.stackexchange.com/questions/71610/nginx-vs-apache-are-there-any-actual-usage-comparisons-and-statistcs-out-there)(https://serverguy.com/comparison/apache-vs-nginx/)




## Installation
Installez l'image:<br></br>
$ docker pull nginx

Créer notre image docker avec ubuntu et nginx d'installer grace au Dockerfile<br></br>
$ docker build -t webserver .


Démarrer l'image docker web<br></br>
$ docker run -it --rm -d -p 8080:80 --name web webserver

Redémarrer le service nginx<br></br>
$ docker exec -it web service nginx restart

source : (https://docs.nginx.com/nginx/admin-guide/installing-nginx/installing-nginx-open-source/) 
         (https://www.docker.com/blog/how-to-use-the-official-nginx-docker-image/)

## Étapes de la configuration


**Étape de configuration :**
* installer ubuntu et nginx 
* créer un fichier pour chaque site dans /etc/nginx/html
* copier les fichiers html / css / ... dans le fichier du site
* copier le fichier nginx.conf dans le fichier /etc/nginx/nginx.conf
* création de la base de données
* Mise en place du service php

* installer et configurer le serveur MySQL
   * mettre/changer mot de passe
   * enlever l'accès anonyme
   * enlever l'accès root depuis d'autre utilisateur


  


