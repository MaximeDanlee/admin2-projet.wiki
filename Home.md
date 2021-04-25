# Home

## Schéma
![Schéma : ](https://github.com/MaximeDanlee/admin2-projet/wiki/images/schema_admin.png)

### Zone DMZ, tl2-2.ephec-ti.be.
La zone DMZ est installé dans un réseau différent du reste, un réseau qui est accessible directement depuis internet. Ceci a été décidé dans le but de protéger les réseaux internes de toute communication venant de l'extérieur. De cette facon, toutes les services dont la société Woodytys a besoin d'être disponible depuis internet seront placés dans ce réseau. On retrouvera donc les services suivants dans la zone DMZ : DNS, web, Mail et voip.

### Zone interne, woodytoys.intern.
La zone woodytoys.intern repésente un réseau séparé du reste du réseau interne. Tous les serveurs se trouvant dans ce réseau sont disponibles depuis la zone DMZ et le réseau des utilisateurs mais pas depuis internet. De cette façon, la zone DMZ et les administrateurs réseau (se trouvant dans le réseau d'utilisateurs) peuvent faire des requêtes sur la base de données se trouvant dans ce réseau.  
Du fait que le réseau est séparé, la gestion des accès est plus simple à gérer. En effet, la direction de Woodytoys a demandé à ce que pas tout le monde ait tous les droits d'accès aux serveurs dans le réseau.

### Réseau d'utilisateurs
C'est sur cette réseau que les employers se trouveront. Le Réseau est protégé par un firewall et n'est pas accessible directement depuis internet. Dans cette zone, on retrouve 4 emplacements physiqyes tous représentés par un réseau: 
* **La direction** qui inclut la secretaire,
* **Les services commerciaux**,
* **Les comptables**,
* **L'atelier** avec les ouvriers.  

Ce réseau a été découpé pour permettre une meilleure gestion d'accès au différents départements, demandé par la direction de Woodytoys. Par exemple, grâce au découpage de réseaux on peut bloquer l'accès au réseau de la direction pour l'atelier. 

## Prototype
![Schéma : ](https://github.com/MaximeDanlee/admin2-projet/wiki/images/schema_prototype.png)