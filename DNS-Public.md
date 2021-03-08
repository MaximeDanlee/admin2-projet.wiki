## Besoins techniques
* VPS
* Logiciel Docker
* Image Docker d'un logiciel DNS

## Solutions Disponibles
La solutions serait de mettre en place un conteneur docker pouvant répondre à des requêtes spécifiques à sa zone. Ce conteneur fonctionnant sur un VPS contiendra les ressources DNS pour les serveurs web, mail et VoIP de la société WoodyToys. Plusieurs logiciel pour le DNS sont disponibles : Bind, PowerDNS, djbDNS, ...

## Solution choisie
La solution pour laquelle nous avons optée sera la solution **Bind**. Nous avons choisi bind puisque nous le connaisons bien et pour ce que le client demande, il suffit. De plus bind est plus populaire que powerDNS (source : [bind9 vs powerDNS](https://stackshare.io/stackups/bind9-vs-powerdns))


## Étapes de la configuration
* Création d'un conteneur docker avec une image de bind qui écoute sur les ports udp et tcp 53,
* Création du fichier de zone pour la zone du NS ainsi que la zone reverse,
* Modification de bind.conf pour répondre que aux requêtes concernés et écouter que les ports udp/tcp 53.
