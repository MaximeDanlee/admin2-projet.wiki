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

# Ajout d'un nouvelle utilisateur Mysql :
- CREATE USER 'example_user'@'adresse_ip_user' IDENTIFIED WITH mysql_native_password BY 'password';
- GRANT ALL ON example_database.* TO 'example_user'@'adresse_ip_user';

# Ajout d'un nouvelle page Web : 
- Copier/coller dans le répertoire du site "/etc/nginx/html/nom_du_site/"


# Troubleshooting
