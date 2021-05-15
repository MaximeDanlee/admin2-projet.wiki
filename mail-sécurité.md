# Sécurité du service mail
## Risques de sécurité
L'email spoofing :  
Il s’agit d’une technique d’usurpation d’identité qui consiste à envoyer des messages en se faisant passer pour quelqu’un d’autre. L’objectif des fraudeurs est de tromper le destinataire de l’e-mail en lui faisant croire que l’expéditeur est quelqu’un de confiance.  
  
Le spam :  




## Contre-mesures possibles
L'email spoofing :  
1. Création d’un enregistrement **SPF** « Sender Policy Framework » qui est un système de validation des e-mails conçu spécifiquement à cette fin. SPF est un mécanisme permettant d’éviter l’usurpation d’identité de l’expéditeur en associant le domaine et l'adresse IP source. (une sorte de white list)  
  
2. Utilisation de la technique **DKIM** (Domain Keys Identified Mail) qui est une clé de sécurisation qui permettra de lier une signature électronique aux e-mails envoyés ce qui garantit l’authentification du domaine et l'intégrité du message.  
  
3. L’enregistrement **DMARC** (Domain-based Message Authentication, Reporting and Conformance) permet de déterminer vous-même les actions à entreprendre avec les e-mails qui ne passent pas les contrôles DKIM et SPF. Trois résultats possibles pour un email : Approve, Quarantine ou Rejet.  
  
4. **Reverse DNS** : permet de vérifier si d'adresse IP vient bien du domaine de l'expéditeur.  
  

## Configuration des contre-mesures
