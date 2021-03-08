## Besoins techniques
* VPS
* Logiciel Docker
* Image Docker d'un SOA
* Image Docker d'un résolveur
* Image Docker avec apache pour le web interne

## Solutions Disponibles
La solutions serait de mettre en place un conteneur docker pour le soa et résolveur. Ces conteneurs fonctionnant sur un VPS contiendront les ressources DNS pour les machines internes du réseau (SOA), les ressources DNS des TDLS et du SOA (résolveur), ...



Plusieurs logiciel pour le DNS sont disponibles : Bind, PowerDNS, djbDNS, ...

Plusieurs logiciel pour le web sont disponibles : Apache Nginx, Apache, Lamp, ...


## Solution choisie
La solution pour laquelle nous avons optée sera la solution Bind. Nous avons choisi bind puisque nous le connaisons bien et pour ce que le client demande, il suffit. De plus bind est plus populaire que powerDNS (source : [bind9 vs powerDNS](https://stackshare.io/stackups/bind9-vs-powerdns))



## Étapes de la configuration
* Création d'un conteneur docker avec une image de bind
* Création du fichier de zone pour la zone du NS ainsi que la zone reverse,
* Modification de bind.conf pour répondre que aux requêtes concernés.
* Création d'un autre conteneur docker avec une image de bind
* configurer le résolveur, les forwards dans le fichier named.conf
