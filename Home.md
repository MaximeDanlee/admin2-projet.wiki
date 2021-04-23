# Home

## Schéma
![Schéma : ](https://github.com/MaximeDanlee/admin2-projet/wiki/images/schema_admin.png)

### Zone DMZ, tl2-2.ephec-ti.be.
La zone DMZ est installé dans un réseau différent du reste, un réseau qui est accessible directement depuis internet. Ceci a été décidé dans le but de protéger les réseaux internes de toute communication venant de l'extérieur. De cette facon, toutes les services dont la société Woodytys a besoin d'être disponible depuis internet seront placés dans ce réseau. On retrouvera donc les services suivants dans la zone DMZ : DNS, web, Mail et voip.

### Zone interne, woodytoys.intern.
Cette zone ci est composée de 3 serveurs (www, soa, resolv). La zone est uniquement accessible depuis la zone elle-même ou le réseau local de l'entreprise. La base de données pour la machine 'www' est uniquement accessible par cette même machine. Le serveur ayant autorité sur la zone est le serveur 'soa'. Pas tous les employers de l'entreprise ont accès à cette zone, d'où le firewall.

### Réseau local
C'est sur cette réseau que les employers se trouveront. Le réseau n'est pas directement accessible depuis internet et est protégé par un firewall. Dans cette zone, on retrouve 4 emplacements physiqyes: 
* **La direction** qui inclut la secretaire,
* **Les services commerciaux**,
* **Les comptables**,
* **L'atelier** avec les ouvriers.