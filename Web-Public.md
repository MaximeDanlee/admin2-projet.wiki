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
Installez le EPEL repository:<br></br>
$ sudo yum install epel-release

Update du repository:<br></br>
$ sudo yum update

Installez NGINX Open Source:<br></br>
$ sudo yum install nginx

Vérification de l'installation:<br></br>
$ sudo nginx -v
<br></br>
source : (https://docs.nginx.com/nginx/admin-guide/installing-nginx/installing-nginx-open-source/)

## Étapes de la configuration
* Mettre à jour les informations: <br></br>
  $ sudo apt-get mise à jour


* Configuration pour l'hebergement de www.woodytoys.be


* Configuration pour l'hebergement de B2B


* Configuration pour l'hebergement ERP (local woodytoys)