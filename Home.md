# Home

## Schéma
![Schéma : ](https://github.com/MaximeDanlee/admin2-projet/wiki/images/schema_admin.png)

### Zone DMZ, tl2-2.ephec-ti.be.
La zone DMZ est composée de 5 serveurs différents (ns, mail, www, b2b, voip). Tous ces serveurs sont accessibles depuis internet. La machine 'b2b' sera munie d'une base de données qui sera accessible uniquement par la machine 'b2b'. Le serveur ayany autorité sur cette zone est la machine 'ns'.

### Zone interne, woodytoys.intern.
Cette zone ci est composée de 3 serveurs (www, soa, resolv). La zone est uniquement accessible depuis la zone elle-même ou le réseau local de l'entreprise. La base de données pour la machine 'www' est uniquement accessible par cette même machine. Le serveur ayant autorité sur la zone est le serveur 'soa'. Pas tous les employers de l'entreprise ont accès à cette zone, d'où le firewall.

### Réseau local
C'est sur cette réseau que les employers se trouveront. Le réseau n'est pas directement accessible depuis internet et est protégé par un firewall. Dans cette zone, on retrouve 4 emplacements physiqyes: 
* **La direction** qui inclut la secretaire,
* **Les services commerciaux**,
* **Les comptables**,
* **L'atelier** avec ces ouvriers.