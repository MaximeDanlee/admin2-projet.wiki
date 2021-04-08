# Test des services commandes :
### Résolveur:
- named-checkconf /etc/bind/named.conf
### SOA:
- named-checkconf /etc/bind/named.conf
- named-checkzone woodytoys.intern /etc/bind/master/woodytoys.intern
### Web:
- nginx -t
- php-fpm7.4 -t 

# Démarrage des services , commandes : 
### Résolveur:
- named -c /etc/bind/named.conf -g 
### SOA:
- named -g
### Web:
- service nginx start
- service php7.4-fpm start
### Mysql : 
- service mysql start

 


Maintenance

Procédure pour mettre à jour le(s) logiciel(s) serveur
<Liste des commandes avec explication de chaque étape>

Procédure en cas d'ajout d'un nouvel utilisateur
<Liste des commandes avec explication de chaque étape>

Procédure en cas de départ d'un employé
<Liste des commandes avec explication de chaque étape>

Procédure en cas d'ajout d'une nouvelle page web
<Liste des commandes avec explication de chaque étape>

Troubleshooting
Procédures et collecte d'information
En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug :

Logs : Fichiers /X/Y/logs.log
Procédure de test 1 : Taper la commande "...." pour tester la joignabilité du service. Si résultat XXX : Le problème vient de <...>, sinon, le problème ailleurs.
Procédure de test 2 : Taper la commande "...." pour tester si le service répond XX à une requête YY. Si résultat XXX : Le problème vient de <...>, sinon, le problème ailleurs.
Erreurs fréquentes
Oubli de la configuration des ports UDP => le service n'est pas joignable
Permissions incorrectes sur le fichier XXX => La page demandée ne s'affiche pas
...