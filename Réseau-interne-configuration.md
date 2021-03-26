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
         --zones
               |
               -- woodytoys.be            // dns : RR
               -- 0.168.192.in-addr.arpa  // reverse

</pre>

# Workflow de développement
1. Développement en local
2. Push sur le github
3. Mise en place sur le vps (À voir quand on aura accès au vps)

# Etat d'avancement et de fonctionnement du prototype
## résolveur :
- [x] named.conf.local : fichier de forward vers le soa.
- [ ]  named.conf.options : fichier pour autoriser certain réseau.
- [x] named.conf.default_zones : fichier de forward vers la racine "."

fichier option pour autoriser que certaine personne créé.


## SOA :
fichier de forward avec les zones par défault (racine) et le soa créé.
fichier option pour autoriser que certaine personne créé.

## Service 3 :
En cours de configuration

Etc.

# Organisation du travail
Description du mode de fonctionnement

## Bilan 1 au XX/XX
Qu'est ce qui fonctionne dans notre méthode de travail? Qu'est ce qui ne fonctionne pas? Que modifie-t'on pour la suite

## Bilan 2 au XX/XX
Qu'est ce qui fonctionne? Qu'est ce qui ne fonctionne pas? Les mesures prises la dernière fois sont-elles efficaces? Que modifie-t'on pour la suite

Etc.