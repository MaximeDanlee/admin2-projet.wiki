## Besoins techniques
Le client souhaite 3 sites web différents.
La vente des produits s’effectue uniquement en B2B (revendeurs)
La gestion des contacts clients, des commandes, des stocks et l’organisation de
la production est gérée par un outil ERP Web uniquement accessible sur
le réseau interne.
L’entreprise dispose également d’un portail Web public
présentant ses produits (www.woodytoys.be)


## Solutions Disponibles
La solution pour laquelle nous avons optée sera la solution Nginx. Contrairement à Apache, Nginx est moins gourmand en consommation de mémoire et le fait qu'il travaille en asynchrone permet de traiter plus de requêtes à la seconde.
nginx 
appache

## Solution choisie
La solution pour laquelle nous avons optée sera la solution **Bind**. Nous avons choisi bind puisque nous le connaisons bien et propose une large gamme de fonctionnalités pour le DNS. De plus bind est plus populaire que powerDNS ce qui permet d'avoir plus facilemnt de l'aide en ligne pour d'éventuels problèmes. Enfin, bind est un logiciel mature et stable ce qui rend les bugs du logiciel en question très rares. (source : [bind9 vs powerDNS](https://stackshare.io/stackups/bind9-vs-powerdns))
La solution pour laquelle nous avons optée sera la solution Nginx. Contrairement à Apache, Nginx est moins gourmand en consommation de mémoire et le fait qu'il travaille en asynchrone permet de traiter plus de requêtes à la seconde.


## Étapes de la configuration
* Identifier les différentes machines dont le nom doit être traduit ainsi que rechercher leurs adresses IP,
* Création d'un conteneur docker avec une image de bind qui écoute sur les ports udp et tcp 53,
* Création du fichier de zone pour la zone du NS ainsi que la zone reverse,
* Modification de bind.conf pour répondre que aux requêtes concernés et écouter que les ports udp/tcp 53.
* Sécuriser l'accès au serveur,
* Communication à l'hébergeur de la zone parent le record ressource du serveur NS.