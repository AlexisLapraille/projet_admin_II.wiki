# Organisation des configurations de démarrage des services

## Resolveur

* `named -c/etc/bind/named.conf -g`

## SOA

* `named -g`

## WEB

* `sudo systemctl start apache2`
* `sudo service apache2 start` (ancienne version)

# Organisation des configurations pour arrêter les services

## Resolveur

* `named -c/etc/bind/named.conf -g`

## SOA

* `named -g`

## WEB

* `sudo systemctl stop httpd`
* `sudo service httpd stop` (ancien version)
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
- `named-checkconf /etc/bind/master/site`

log : 
* /var/log/apache
* /var/log/php
