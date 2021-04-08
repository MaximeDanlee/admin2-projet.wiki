## Besoins techniques
* SOA
* résolveur
* un serveur web
* Une base de données

## Solutions Disponibles
La solutions serait de mettre en place un soa, résolveur et un serveur web.

Plusieurs logiciel pour le DNS sont disponibles : Bind, PowerDNS, djbDNS, ...

Plusieurs logiciel pour le web sont disponibles : Apache, Nginx, Lamp, ...


Plusieurs logiciel pour la base de données sont disponibles : mysql, sqlite, ...


## Solution choisie
La solution pour laquelle nous avons opté sera la solution **Bind**. Pour ce que le client demande, il suffit. De plus bind est plus mature que powerDNS donc on peut retrouver plus de documentation sur celui-ci.

<table border="1" >
<thead>
<tr>

<th>#</th>

<th>Route</th>

<th>Méthode</th>

<th>Type</th>

<th>  Route complète </th>

<td>Code retour</th>

<th>Description</th>

</tr>
</thead>
<body>

<tr>
<td>1.</td>
<td>/facture</td>
<td>GET</td>
<td>JSON</td>
<td>http://localhost:5000/api/factures</td>
<td>200 OK</td>
<td>Obtenez toutes les données des factures enregistré</td>
</tr>

<tr>
<td>2.</td>
<td>/facture/{id}</td>
<td>GET</td>
<td>JSON</td>
<td>http://localhost:5000/api/facture/{id}</td>
<td>200 OK</td>
<td>Obtenez  les données d'une facture enregistrée via son ID</td>
</tr>

<tr>
<td>3.</td>
<td>/facture/ajout</td>
<td>POST</td>
<td>JSON</td>
<td>http://localhost:5000/api/facture/ajout</td>
<td>201 CREATED</td>
<td>Ajoutez une facture dans la base de données</td>
</tr>

<tr>
<td>4.</td>
<td>/facture/modifier/{id}</td>
<td>PUT</td>
<td>JSON</td>
<td>http://localhost:5000/api/Facture/modifier/{id}</td>
<td>200 OK</td>
<td>Modifier (mettre à jour) une facture via son ID</td>
</tr>

<tr>
<td>5.</td>
<td>/facture/supprimer/{id}</td>
<td>DELETE</td>
<td>JSON</td>
<td>http://localhost:5000/api/facture/supprimer/{id}</td>
<td>200 OK</td>
<td>Supprimer une facture via son ID</td>
</tr>

</body>
</table>


(source : [bind9 vs powerDNS](https://stackshare.io/stackups/bind9-vs-powerdns))

La solution pour laquelle nous avons opté pour le serveur web sera la solution **Nginx**. Contrairement à Apache, Nginx est moins gourmand en consommation de mémoire et le fait qu'il travaille en asynchrone permet de traiter plus de requêtes à la seconde.  
(source : [https://drupal.stackexchange.com/questions/71610/nginx-vs-apache-are-there-any-actual-usage-comparisons-and-statistcs-out-there](https://drupal.stackexchange.com/questions/71610/nginx-vs-apache-are-there-any-actual-usage-comparisons-and-statistcs-out-there))


La solution pour laquelle nous avons opté pour la base de données sera la solution **mysql**. Contrairement à Sqlite, Mysql est plus populaire et plus simple à utiliser, de plus Mysql permet de mettre en place un niveau de sécurité du mot de passe root. Sqlite n'a pas de gestion d'utilisateurs, sachant que dans ce projet nous utilisons plusieurs sites web pour une seule base de données, la gestion des utilisateurs peut être un atout. 

(source : [https://www.digitalocean.com/community/tutorials/sqlite-vs-mysql-vs-postgresql-a-comparison-of-relational-database-management-systems](https://www.digitalocean.com/community/tutorials/sqlite-vs-mysql-vs-postgresql-a-comparison-of-relational-database-management-systems))

## Étapes de la configuration
BIND :

* Installation de Bind (pour le SOA)
* Création du fichier de zone pour la zone du NS ainsi que la zone reverse
* Création du fichier de named.conf.local pour ajouter le chemin du fichier de zone
* Modification de named.conf.option pour répondre que aux requêtes concernées.
* 
* installation d'un autre serveur Bind (pour le résolveur)
* configurer le résolveur, les forwards dans le fichier named.conf


Nginx :
* Installation d'un serveur Nginx
* Installation de php 
* Installation de mysql
* Création d'un fichier erp dans le répertoire html du serveur Nginx
* Modification du fichier nginx.conf pour rajouter un site.

Mysql : 
* Installation de mysql
* Mise en place d'un mot de passe 
* Création de la base de données
* Création des tables et des utilisateurs
* Modification du fichier "/etc/mysql/mysql.conf.d/mysqld.cnf" pour permettre la connexion a distance sur le serveur Mysql.


