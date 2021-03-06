## Besoins techniques
* VPS
* Logiciel Docker
* Image Docker d'un logiciel DNS
* Image Docker d'un SOA
* Image Docker d'un logiciel résolveur

## Solutions Disponibles
La solutions serait de mettre en place un conteneur docker pour le dns, soa et résolveur. Ces conteneurs fonctionnant sur un VPS contiendront les ressources DNS pour les machines internes du réseau (SOA), les ressources DNS des



Plusieurs logiciel pour le DNS sont disponibles : Bind, PowerDNS, djbDNS, ...



## Solution choisie
La solution pour laquelle nous avons optée sera la solution Bind. Nous avons choisi bind puisque nous le connaisons bien et pour ce que le client demande, il suffit.

## Étapes de la configuration
* Création d'un contenaire docker avec une image de bind qui écoute sur les ports udp et tcp 53,
* Création du fichier de zone pour la zone du NS ainsi que la zone reverse,
* Modification de bind.conf pour répondre que aux requêtes concernés et écouter que les ports udp/tcp 53.
