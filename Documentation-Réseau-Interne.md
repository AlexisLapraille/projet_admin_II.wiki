# Organisation des configurations

Les fichiers de configuration du service A se trouvent ici (lien vers le répertoire github correspondant).

Ils ont organisés de la manière suivante :

- Les utilisateurs sont définis dans le fichier xxx.cfg
- Le service principal est configuré dans le fichier yyy.cfg
- ...
- ...

# Maintenance


# Troubleshooting

## Procédures et collecte d'information

En cas de dysfonctionnement :

commande : 
* vérifier la connexion entre deux entités à l'aide de la commande : `ping`
* effectuer des requêtes DNS à l'aide de la commande : `dig`
* vérifier si les ports sont bien ouvert : `nmap`

config : 
* vérifier les config du résolveur : 
- `named-checkconf /etc/bind/named.conf`
* vérifier les config du SOA : 
- `named-checkconf /etc/bind/named.conf`
- `named-checkconf /etc/bind/master/site

log : 
* /var/log/apache
* /var/log/mysql
* /var/log/php
