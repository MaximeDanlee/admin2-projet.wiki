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
La solution pour laquelle nous avons optée sera la solution Nginx. Contrairement à Apache, Nginx est moins gourmand en consommation de mémoire et le fait qu'il travaille en asynchrone permet de traiter plus de requêtes à la seconde.
nginx 
appache


## installation
* mettre à jour
  apt update -y && apt upgrade -y 
* installation des requis
  apt update && apt upgrade -y && DEBIAN_FRONTEND=noninteractive apt install -y apache2 php php-mysql nano

## Étapes de la configuration
