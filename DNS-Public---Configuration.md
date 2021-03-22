# Configuration
## Todo 
### Différents serveurs de la zone
* www.woodytoys.be.
* b2b.woodytoys.be.
* mail.woodytoys.be.
* ns.woodytoys.be.
* voip.woodytoys.be.  

### Installation de Bind
Installation du logiciel Bind à l’aide de la command « apt-get » et écriture des différents fichiers de configuration de base tels que : 
* **named.conf** : Fichier de configuration principal, c’est ici que tous les fichiers de configuration secondaires seront inclus.
* **named.conf.default-zones** : Fichier contenant la configuration des zones par défaut (localhost, ...).
* **named.conf.options** : Fichier qui contient les options du logiciel Bind.
* **named.conf.local** : Fichier qui contient les informations primaires sur les zones sur lesquelles le serveur DNS fait authorité.
* **named.conf.log** : Fichier qui contient les paramètrage des logs.
Tous ces fichiers se trouvent dans le répertoire « /etc/bind/ » de cette façon si il y a un problème dans la configuration principale il ne faut pas rechercher les différents fichiers.
<br><br>
**État** : Terminé

### Fichier de zone
Le fichier de zone se trouve dans le répertoire « /etc/bind/zones/ » pour centraliser tous les fichiers de zone dans un seul répertoire (dans ce cas il n’y a qu’une seule zone, mais dans le cas où le client souhaite ajouter une ou plusieurs zones cette organisation rend l’arborescence plus propre et simple). <br>
Dans les fichiers de zone, les différents serveurs (indiquèrent plus haut) sont traduits. Ce fichier permettra au serveur DNS de traduire un nom d’hôte qui se trouve dans sa zone, en adresse IP.
<br><br>
**État** : Terminé

### Délégation
Communication à l’administrateur de la zone parente des lignes de configuration suivantes : 
<pre>
tl2-2.ephec-ti.be.        IN    NS    ns.tl2-2.ephec-ti.be.
ns.tl2-2.ephec-ti.be.     IN    A     135.125.101.226
</pre>
Ces lignes sont à mettre dans le fichier de zone de la zone parente et indiquent le serveur DNS de la zone « .be. » qu’il y a un SOA pour la zone « woodytoys.be. ». C’est grâce à ces lignes de configuration que quelqu’un pourra accéder aux serveurs de la zone « woodytoys.be. ».
<br><br>
**État** : Terminé