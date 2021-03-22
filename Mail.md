## Besoins techniques

L'entreprise fournit à chaque employés une adresse mail générique(contact@woodytoys.be) redirigé chez le secretaria,(b2b@woodytoys.be) redirigé sur les commerciaux, ce mail permettra aux clients de les utiliser
à domicile ainsi qu'à l'étrange.

La configuration sera faite sur un container 'mailserver', qui contiendra un service postfix voir d'autres service utile.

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
| avantages | - Orientation sécurité
- Excellente documentation
- Vitesse de mise en file d'attente élevée 
- Compatibilité Sendmail
- Développement actif
- Facile à configurer | - Portabilité
- Flexibilité
- Configurabilité | - Compatibilité Sendmail
- Énorme communauté de soutien
- Évolutivité |
Agent de transfert de courrier	Postfix	Envoyer un mail	Exim

## Solution choisit :
Postfix car container très complet , facile à utiliser et simple à maitenir.
source(http://www.postfix.org/)

## Installation : 

## configuration : 





