## Traduction CDC

L'entreprise fournit à chaque employés une adresse mail générique(contact@woodytoys.be) redirigé chez le secretaria,(b2b@woodytoys.be) redirigé sur les commerciaux, ce mail permettra aux clients de les utiliser
à domicile ainsi qu'à l'étranger.

La configuration sera faite sur un container 'mailserver', qui contiendra un service postfix voir d'autres service utile.

## Besoins techniques

* POP et IMAP
* Serveur SMTP
* Configurer le SOA externe pour les mails
* donner les emails aux employés

## Solution disponible : 

Postfix:
est facile à administrer, sécurisé et tente d être rapide. L'extérieure a une certaine ressemblance à du Sendmail, mais l'intérieure est complètement diffèrent.

Sendmail : 
Sendmail est un serveur de messagerie électronique dont le code source est ouvert.


OpenSMTPD : 
est une implémentation GRATUITE du protocole SMTP côté serveur, avec quelques extensions standard supplémentaires. Il permet aux machines ordinaires d'échanger des e-mails avec d'autres systèmes utilisant le protocole SMTP.

Qmail : 
serveur de messagerie électronique pour linux et autre dérivés d'Unix, il permet de mettre en place un service SMTP  permettant l 'envoie de mails.

## Comparatif : 
Le serveur de messagerie classique sur les serveurs est le Sendmail, masis SendMAIL a fait ses preuves, l'inconvénient est son mode de configuration. Toutes les fonctions de messagerie sont réalisées par un seul programme.

| Mail | Postfix| Sendmail | Exim |
|:-:|:-:|:-:| :-: |
| prise en charge du OS | multiplateforme | multiplateforme | unix |
| avantages | Orientation sécurité, Excellente documentation, Vitesse de mise en file d'attente élevée, Facile à configurer | Portabilité, Flexibilité, Configurabilité | Compatibilité Sendmail, Énorme communauté de soutien, Évolutivité |
| inconvénients | difficile à personaliser| difficile a personaliser, faible mecanisme de sécurité | complexité,vitesse de fonctionnement de la file d'attente lente |
| conclusion | Postfix fournit des tonnes de paramètres et d'options et présente une architecture orientée sécurité. Bien que de nombreux milters (filtres de courrier) puissent être utilisés avec Postfix prêts à l'emploi, vous devrez apprendre à modifier la logique en les utilisant | Sendmail n'est pas mort mais il est sur le point de mourrir, sa part de marché est passé de 80% à 4% de tous les serveurs de messagerie publics en ligne sur internet | Exim est comme un framework avec son propre langage d'application pour effectuer des configurations complexes. Il dispose d'une logique avancée de traitement du courrier en plusieurs étapes qui convient aux cas complexes |


## Solution choisit :

Postfix car il y a beaucoup de documentation ce qui rend  la configuration plus claire et facile se qui permet d'avoir une meilleure sécurité(serveur messagerie orienté sécurité).

Nous utiliserons aussi le service dovecot qui est un serveur IMAP et POP open-source pour les systèmes d'exploitation de type UNIX, c'est un serveur de messagerie léger rapide et facile à configurer

source(http://www.postfix.org/)




## Etapes de configuration : 
* installer Postfix
* installer dovecot (serveur permettant d'implémenter les protocoles POP et IMAP)
* création des mails pour les employés
* configuration du serveur pour rendre les emails dispo



