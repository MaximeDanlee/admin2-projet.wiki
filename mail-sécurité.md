# Sécurité du service mail
## Risques de sécurité
### L'email spoofing :  
Il s’agit d’une technique d’usurpation d’identité qui consiste à envoyer des messages en se faisant passer pour quelqu’un d’autre. L’objectif des fraudeurs est de tromper le destinataire de l’e-mail en lui faisant croire que l’expéditeur est quelqu’un de confiance.  
  
### Le spam :  
il s'agit de la réception d'email pas voulu, ces mails sont souvent envoyés en grand nombre à des fins publicitaires.

### Interception d'email :  
Certaines personnes peuvent intercepter les emails et lire leurs contenus sans notre autorisation.


## Contre-mesures possibles
### L'email spoofing :  
1. Création d’un enregistrement **SPF** (Sender Policy Framework) .
  
2. Utilisation de la technique **DKIM** (Domain Keys Identified Mail).
  
3. L’enregistrement **DMARC** (Domain-based Message Authentication, Reporting and Conformance).  
  
4. **Reverse DNS**.  

### Le Spam :  
1. **Proxy SMTP**  
  
2. **Reverse DNS**
  
3. Création d’un enregistrement **SPF**
  
4. Utilisation de la technique **DKIM**  
  
5. L’enregistrement **DMARC**

### Interception d'email : 
1. **S/MIME**
  
2. **PGP**

## Explication des contre-mesures
* **SPF** « Sender Policy Framework » : est un mécanisme permettant d’éviter l’usurpation d’identité de l’expéditeur en associant le domaine et l'adresse IP source. (une sorte de white list)  
  
* **DKIM** (Domain Keys Identified Mail) : est une clé de sécurisation qui permettra de lier une signature électronique aux e-mails envoyés ce qui garantit l’authentification du domaine et l'intégrité du message.  
  
* **DMARC** (Domain-based Message Authentication, Reporting and Conformance) : permet de déterminer vous-même les actions à entreprendre avec les e-mails qui ne passent pas les contrôles DKIM et SPF. Trois résultats possibles pour un email : Approve, Quarantine ou Rejet.  
  
* **Reverse DNS** : permet de vérifier si d'adresse IP vient bien du domaine de l'expéditeur.  
  
* **Le S/MIME** (Secure/Multipurpose Internet Mail Extensions) : permet de chiffrer les e-mails. Cette technologie utilise la cryptographie asymétrique pour protéger vos e-mails des accès indésirables. Ce protocole vous permet de signer numériquement vos e-mails et d’attester ainsi que vous êtes l'expéditeur légitime du message  
  
* **PGP** (Pretty Good Privacy) est un système de chiffrement utilisé pour crypter des données et des fichiers sensibles. On l’utilise également pour envoyer des emails chiffrés.

* **Proxy SMTP** permet de filtrer les mails contre le spam et les virus. Configurer les mécanismes ad-hoc pour ne pas être considéré comme émetteur de spam.

## Configuration des contre-mesures
### SPF configuration :  
Record SPF dans le dns  : 
```@           IN          TXT           "v=spf1 ip4:135.125.101.226 ~all" ```