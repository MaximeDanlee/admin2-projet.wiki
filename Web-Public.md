## Besoins techniques
Le client souhaite 3 sites web différents.
* La vente des produits s’effectue uniquement en B2B (revendeurs)
* La gestion des contacts clients, des commandes, des stocks et l’organisation de la production est gérée par un outil ERP Web uniquement accessible sur
  le réseau interne.
* L’entreprise dispose également d’un portail Web public
présentant ses produits (www.woodytoys.be)


## Solutions Disponibles
* Appache : Le logiciel libre Apache HTTP Server est un serveur HTTP créé et maintenu au sein de la fondation Apache.
* Ngnix : NGINX Open Source ou NGINX est un logiciel libre de serveur Web ainsi qu'un proxy inverse.

## Solution choisie
La solution pour laquelle nous avons optée sera la solution Nginx. Contrairement à Apache, Nginx est moins gourmand en consommation de mémoire et le fait qu'il travaille en asynchrone permet de traiter plus de requêtes à la seconde, même si Nginx n’a pas de système de configuration comme Apache donc, bien qu’il soit beaucoup plus efficace et rapide, il n’est pas largement utilisé chez les hébergeurs de détail.

source : (https://kinsta.com/fr/blog/nginx-vs-apache/) <br></br> (https://drupal.stackexchange.com/questions/71610/nginx-vs-apache-are-there-any-actual-usage-comparisons-and-statistcs-out-there](https://drupal.stackexchange.com/questions/71610/nginx-vs-apache-are-there-any-actual-usage-comparisons-and-statistcs-out-there))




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



* Créer fichier Dockerfile <br></br>
`FROM ubuntu:latest  
 RUN apt update && apt upgrade -y && apt install -y nginx  


 RUN mkdir /etc/nginx/html  
 RUN mkdir /etc/nginx/html/B2B  

 COPY ./B2B/index.html /etc/nginx/html/B2B/index.html  
 COPY ./default.conf /etc/nginx/conf.d/default.conf  

`
  

* Entrer dans le contenair:<br></br>
  docker ps (pour avoir l ID)<br></br>
  docker exec -it (ID) bash
* création des repertoirs pour les sites:<br></br>
* configuration du fichier conf pour les sites
* Configuration pour l'hebergement de www.woodytoys.be
* Configuration pour l'hebergement de B2B
* Configuration pour l'hebergement ERP (local woodytoys)
