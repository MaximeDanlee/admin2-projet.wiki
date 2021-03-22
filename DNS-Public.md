## Besoins techniques
Le client demande à ce que ses clients et ses partenaires puissent accéder aux différents sites web mises en ligne par la société. Le client demande aussi que les employés puissent accéder à leur adresse de courrier électronique peu importe où ces employés se trouvent. Pour répondre aux besoins du client, il faut mettre en place un serveur NS qui fera office de serveur ayant autorité sur la zone tl2-2.ephec-ti.be. . Ce serveur devra être accessible depuis internet.

Pour ce faire, il faut :
* Un serveur disposant d'une connection à internet,
* Un logiciel DNS

## Solutions Disponibles
La solution serait de mettre en place un logiciel pouvant répondre à des requêtes DNS sur sa zone, le logiciel devra être installé sur un serveur ayant accès à internet. Ce logiciel, tournant sur le serveur web de la société, contiendra les ressources DNS pour les serveurs web, mail et VoIP de la société WoodyToys. Plusieurs logiciel pour le DNS sont disponibles : Bind, PowerDNS, djbDNS, ...

## Solution choisie
La solution pour laquelle nous avons optée sera la solution **Bind**. Nous avons choisi bind puisque nous le connaissons bien et propose une large gamme de fonctionnalités pour le DNS. De plus bind est plus populaire que powerDNS ce qui permet d'avoir plus facilement de l'aide en ligne pour d'éventuels problèmes. Enfin, bind est un logiciel mature et stable ce qui rend les bugs du logiciel en question très rares. (source : [bind9 vs powerDNS](https://stackshare.io/stackups/bind9-vs-powerdns))

## Étapes de la configuration
* Identifier les différentes machines dont le nom doit être traduit ainsi que rechercher leurs adresses IP,
* Création d'un conteneur docker avec une image de bind qui écoute sur les ports udp et tcp 53,
* Création du fichier de zone pour la zone du NS,
* Communiquer la configuration pour la déléguation à l'administrateur de la zone parente,
* Modification de bind.conf pour répondre que aux requêtes concernés et écouter que les ports udp/tcp 53.
* Sécuriser l'accès au serveur,
* Communication à l'hébergeur de la zone parent le record ressource du serveur NS.