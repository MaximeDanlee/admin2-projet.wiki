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

### DKIM configuration : 
1. On commence par installer le package opendkim  
``` apt-get install opendkim opendkim-tools spamass-milter ```  
  
2. Éditez le fichier /etc/opendkim.conf à la fin, ajoutez les éléments suivants :
<pre>
AutoRestart             Yes
AutoRestartRate         10/1h
UMask                   002
Syslog                  yes
SyslogSuccess           Yes
LogWhy                  Yes

Canonicalization        relaxed/simple

ExternalIgnoreList      refile:/etc/opendkim/TrustedHosts
InternalHosts           refile:/etc/opendkim/TrustedHosts
KeyTable                refile:/etc/opendkim/KeyTable
SigningTable            refile:/etc/opendkim/SigningTable

Mode                    sv
PidFile                 /var/run/opendkim/opendkim.pid
SignatureAlgorithm      rsa-sha256

UserID                  opendkim:opendkim

Socket                  inet:12301@localhost
</pre>
explication :  
<pre>
AutoRestart: Redémarre le filtre en cas de plantage.
AutoRestartRate: Indique le ratio de redémarrage minimum et maximum. Si le nombre de redémarrage est plus rapide que ce ratio, ce dernier va être arreté.
UMask: indique les permissions et ID utilisateur/groupe.
Syslog, SyslogSuccess, *LogWhy: activé les log syslog
Canonicalization: méthode canonical de signature des messages,
simple : autorise aucune modification
relaxed : autorise des modificiations mineures comme changer les espaces.
relaxed/simple : L'en-tête du mail utilisera la méthode relaxed et le corps du message utilisera la méthode simple.
ExternalIgnoreList: la liste des des hôtes par lequel les mails peuvent passer sans signatures.
InternalHosts: liste des hôtes à ne pas vérifier et signer : signature sans vérification.
KeyTable: Le chemin des tables de clés de signatures.
SigningTable: Liste des tables de signatures pour lequels seront basés les champs from des mails.
Mode: declares operating modes; in this case the milter acts as a signer (s) and a verifier (v)
PidFile: Le fichier PID (process identification number)
SignatureAlgorithm:  indique l'algorithme de signatures à utiliser
UserID: Le UserID du processus opendkim
Socket: Le socket d'écoute de opendkim. Postfix va envoyer les messages à opendkim pour les vérification et signatures à travers ce socket.
</pre>

3. Éditez le fichier /etc/default/opendkim à la fin, ajoutez cette ligne pour indiquer quel port utilisera OpenDKIM à postfix :
<pre>
SOCKET="inet:12301@localhost"
</pre>
  
4. Éditez le fichier /etc/postfix/main.cf et vérifier la configarution:
<pre>
myhostname = l2-2.ephec-ti.be
alias_maps = hash:/etc/aliases
alias_database = hash:/etc/aliases
myorigin = /etc/mailname
mydestination = spf-dkim-sio.ovh, vps402861.ovh.net, localhost.ovh.net, localho$
relayhost =
mynetworks = 127.0.0.0/8 [::ffff:127.0.0.0]/104 [::1]/128
mailbox_command = procmail -a « $EXTENSION »
mailbox_size_limit = 0
recipient_delimiter = +
inet_interfaces = all
socket= inet:12301@localhost
milter_protocol = 2
milter_default_action = accept
smtpd_milters = inet:localhost:12301
non_smtpd_milters = inet:localhost:12301
</pre>

5. Nous allons maintenant créer le dossier « opendkim » qui contiendra les hôtes de confiance « TrustedHosts », « KeyTable », « SigningTable » : 
<pre>
mkdir /etc/opendkim  
mkdir /etc/opendkim/keys
</pre>  
  
6. Éditez le fichier /etc/opendkim/TrustedHosts:
<pre>
127.0.0.1
localhost
192.168.0.1/24

*.l2-2.ephec-ti.be
</pre>

7. Éditez le fichier /etc/opendkim/KeyTable pour indiquer à OpenDKIM quel fichier clef doit être utilisé pour notre domaine:
<pre>
mail._domainkey.domaine.comdomaine.com:mail:/etc/opendkim/keys/domaine.com/mail.private
</pre>

8. Éditez le fichier /etc/opendkim/SigningTable pour assurer la liaison de chaque adresse e-mail vers son domaine correspondant:
<pre>
*@domaine.com mail._domainkey.domaine.com
</pre>

9. Nous allons maintenant générer la paire de clef DKIM grâce aux commandes suivantes :
<pre>
1. cd /etc/opendkim/keys
2. mkdir domaine.com
3. cd domaine.com
3. opendkim-genkey -s mail -d domaine.com
4. chown opendkim:opendkim mail.private
5. cat /etc/opendkim/keys/domaine.com/mail.txt
</pre>
  
10. On va ajouter les clés publics au DNS:  
a. cat /etc/opendkim/keys/domaine.com/mail.txt (La clé publique se trouve dans le paramètre p)
<pre>
mail._domainkey IN      TXT     ( "v=DKIM1; k=rsa; "
          "p=lacleprubliquequiestlongue" )  ; ----- DKIM key mail for malekal.com
</pre>
 
b. déclaration DNS
<pre>
mail._domainkey 10800 IN TXT "v=DKIM1; k=rsa; p=lacleprubliquequiestlongue"
</pre>
11. Une fois les configuration terminé, redémarrer les service Opendkim et Postfix à l’aide des commandes :
<pre>
* /etc/init.d/opendkim restart
* /etc/init.d/postfix restart
</pre>

Vous pouvez retrouver les sources [ici](https://maximepiazzola.wordpress.com/2017/05/15/configurer-un-serveur-mail-avec-spf-et-dkim/) et [ici](https://www.malekal.com/postfix-spf-dkim/)

## Chiffrement des emails
1. éditez /etc/postfix/main.cf
<pre>
# TLS parameters
smtpd_tls_security_level = may
smtpd_tls_auth_only = no
smtpd_tls_key_file = /etc/letsencrypt/live/vps.adminpasbete.fr/privkey.pem
smtpd_tls_cert_file = /etc/letsencrypt/live/vps.adminpasbete.fr/fullchain.pem
smtpd_tls_CAfile = /etc/letsencrypt/live/vps.adminpasbete.fr/cert.pem
smtpd_tls_session_cache_database = btree:${data_directory}/smtpd_scache
smtp_tls_session_cache_database = btree:${data_directory}/smtp_scache
# on active TLS pour les connexions sortantes
# Sur un postfix anterieur a 2.3, c'est smtp_use_tls = yes
smtp_tls_security_level = may
smtp_tls_key_file = /etc/letsencrypt/live/vps.adminpasbete.fr/privkey.pem
smtp_tls_cert_file = /etc/letsencrypt/live/vps.adminpasbete.fr/fullchain.pem
smtp_tls_CAfile = /etc/letsencrypt/live/vps.adminpasbete.fr/cert.pem
smtp_tls_note_starttls_offer = yes
smtp_tls_enforce_peername = no
</pre>

