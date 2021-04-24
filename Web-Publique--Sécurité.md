# Sécurité
## Potentiels vulnérabilités
* Écoute des informations échangés entre le client et le serveur,
* Injection d'SQL à l'aide de formulaires sur le site,
* Accès au fichiers du site/base de données par des personnes non-authorisés,
* Attaques DDoS.

## Solutions trouvées
### HTTPS
Pour sécuriser la communication entre le serveur et le client, l'utilisation d'HTTPS est indispensable. Pour ça, il faut que le port écooute uniquement sur le port 443 et non plus sur le port 80. Ensuite, à l'aide d'un certificat SSL offert par OVH (https://www.ovh.com/world/ssl-gateway/) on peut activer le chiffrement SSL. Dans la configuration de NginX on s'assure qu'on utilise bien le port 443 et on spécifie ou trouver les fichier pour la certification et le chiffrement SSL. Enfin, on spécifie quels version de SSL/TLS utiliser.
<br><br>
**Configuration**
<br><br>
<pre>
</pre>

### Utilisateur spécifique pour le serveur web
Pour augmenter la sécurité au niveau de la abse de données, le serveur web disposera uniquement des droits dont il a besoin. Ces droits seront limités à uniquement la ou les bases de données dont il a besoin ainsi que les action qu'il a besoin de faire.

### Utilisation de paramètres pour l'accès à la base de données
Dans le but d'éviter des attaques d'injection SQL les accès à la bases de données depuis le back-end se feront à l'aide de paramètres. Ceci est fait grâce à la fonction <pre>bind_params()</pre> présente dans le langage PHP. Cette fonction permet d'ajouter des paramètres à des scripts SQL. De cette façon, l'information du client n'aura aucun effet sur la procédure SQL et l'injection de SQL devient très difficile.<br>**Source**: https://geekflare.com/sql-injection-prevention-php/<br><br>
**Configuration**
<br><br>
<pre>

</pre>

### Sécuriser les dossiers avec les configurations/site web
Pour protéger les configurations du serveur web et les fichiers du site web (front-end et back-end) les dossiers dans lesquelles se trouvent ces fichiers seront accessibles uniquement aux utilisateurs concernés. Parmis ces utilisateurs se trouvent les administrateurs de l'installation inforamtique et le management de WoodyToys.

### Interdire l'accès au site pour des non-humains
Pour bloquer les attaques de déni de service distribué, l'accès au site par des entités non humaines sera interdit. Ceci sera fait grâce au fichier de configuration de bind. Ce dernier reverra le code "403 - Forbidden" au client qui (non-humain) qui essaye d'accéder au site.
<pre>
if ($http_user_agent ~* LWP::Simple|BBBike|wget) {
     return 403;
}
</pre>

# Sources
* https://www.linuxtechi.com/harden-secure-nginx-web-server-linux/
* https://www.howtoforge.com/tips-and-tricks-to-secure-your-nginx-web-server/#prevent-information-disclosure
* https://certbot.eff.org/lets-encrypt/debianbuster-nginx
<br><br>
## Sources Importantes pour le HTTPS
* https://pentacent.medium.com/nginx-and-lets-encrypt-with-docker-in-less-than-5-minutes-b4b8a60d3a71
* https://www.cloudbooklet.com/how-to-install-nginx-and-lets-encrypt-with-docker-ubuntu-20-04/
<br>
Utiliser la combination des sources pour générer le certificat ssl et activer HTTPS sur nginX.
