# Conventions et bonnes pratiques pour le repository
## Résolveur
<pre>
/
|
--etc
    |
    --bind
         |
         --named.conf                     // include tout les named.conf
         --named.conf.default_zones       // zone par défault comme la zone racine "."
         --named.conf.local               // ajouter "forward" pour nouvelle zone (ici SOA)
         --named.conf.options             // autoriser les clients

</pre>

## SOA 

<pre>
/
|
--etc
    |
    --bind
         |
         --named.conf                     // include tout les named.conf
         --named.conf.local               // ajouter nouvelle zone
         --named.conf.options             // autoriser les clients
         --master
               |
               -- woodytoys.be            // dns : RR
               -- 0.168.192.in-addr.arpa  // reverse

</pre>

## Web interne

<pre>
/
|
--etc
    |
    --nginx
         |
         | --html
         |    |--erp
         |          | --index.html
         |    
         | -- conf.d
              | --default.conf

</pre>

# Workflow de développement
1. Développement en local
2. Push sur le github
3. Mise en place sur le vps (À voir quand on aura accès au vps)

# Etat d'avancement et de fonctionnement du prototype
## résolveur :
les fichiers de configuration du résolveur ont été créer mais des adresses ip temporaire ont été mise.

- [x] named.conf.local : fichier de forward vers le soa.
- [ ] named.conf.options : fichier pour autoriser certain réseau.
- [x] named.conf.default_zones : fichier de forward vers la racine "."

état : Modifier les fichiers du résolveur pour n'accepter que certaine adresse ip.

## SOA :
les fichiers de configuration du résolveur ont été créer mais des adresses ip temporaire ont été mise.

- [x] named.conf.local : fichier indiquant le fichier de zone.
- [ ] named.conf.options : fichier pour autoriser certain réseau.
- [x] woodytoys.be : dns, RR de la zone
- [x] 0.168.192.in-addr.arpa : reverse 

état : Modifier les fichiers du résolveur pour n'accepter que certaine adresse ip.

## Web interne :
Le fichier des roots (default.conf) a été créé.

- [x] default.conf
- [x] erp/index.php
- [ ] base de données

état : La base de données n'a pas encore été mise en place.