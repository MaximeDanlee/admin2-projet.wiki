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
Explication + schéma de toutes les étapes depuis l'édition d'un fichier de configuration en local jusqu'au déploiement dans un container sur un VPS.

# Etat d'avancement et de fonctionnement du prototype
## Service 1 :
Configuré et testé, documentation encore à faire

## Service 2 :
Configuré, mais bug en cours de résolution : Les utilisateurs internes ne peuvent pas utiliser le service.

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