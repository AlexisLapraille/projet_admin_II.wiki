# Organisation des configurations de démarrage des services et creation

### Par quoi commencé !

1. SOA
> après avoir effectuer toutes les commandes dans l'ordre vous pouvez utilisé les commande suivant 
* vérifier la connexion entre deux entités à l'aide de la commande : `ping [service IP]`
* effectuer des requêtes DNS à l'aide de la commande : `dig`
utilisation : `dig @[135.125.101.243] [nom-de-domaine]`
* vérifier si les ports sont bien ouvert : `nmap`
utilisation : `nmap localhost`
* regarder si les service tourne `sudo service --status-all`

2. RESOLVER
* vérifier la connexion entre deux entités à l'aide de la commande : `ping [service IP]`
* effectuer des requêtes DNS à l'aide de la commande : `dig`
utilisation : `dig @[135.125.101.243] [nom-de-domaine]`
* vérifier si les ports sont bien ouvert : `nmap`
utilisation : `nmap localhost`
* regarder si les service tourne `sudo service --status-all`
3. ERP
* vérifier la connexion entre deux entités à l'aide de la commande : `ping [service IP]`
* effectuer des requêtes DNS à l'aide de la commande : `dig`
utilisation : `dig @[135.125.101.243] [nom-de-domaine]`
* vérifier si les ports sont bien ouvert : `nmap`
utilisation : `nmap localhost`
* regarder si les service tourne `sudo service --status-all`
* l'utilisation du curl `curl -I http://www.m1-4.ephec-ti.be./`
4. USER

## Resolveur
### Commande utilisé

1. Créer un reseau pour docker (si pas deja fait):
`docker network create --driver bridge --subnet 172.16.2.0/24 --gateway 172.16.2.254 reseau-intern`

1. Si vous n'ètes pas sure vous pouvez checker avec: 
`docker inspect network reseau-interne`

1. Commande pour construire l'image: 
`docker build -t resolver .`

1. Tag l'image : 
`docker tag resolver loulou42/resolver-adminproject`

1. Push l'image sur le hub: 
`docker push loulou42/resolver-adminproject`

1. Run l'image:
`docker run -it --rm -d --network reseau-intern --ip 172.16.2.2 --name resolv loulou42/resolver-adminproject`

## SOA

### Commande utilisé

1. Créer un reseau pour docker (si pas deja fait):
`docker network create --driver bridge --subnet 172.16.2.0/24 --gateway 172.16.2.254 reseau-intern`

1. Si vous n'ètes pas sure vous pouvez checker avec: 
`docker inspect network reseau-interne`

1. Commande pour construire l'image: 
`docker build -t soa .`

1. Tag l'image : 
`docker tag soa loulou42/soa-adminproject`

1. Push l'image sur le hub: 
`docker push loulou42/soa-adminproject`

1. Run l'image:
`docker run --name soa -d --net reseau-intern --ip 172.16.2.1 --network-alias soa loulou42/soa-adminproject`

## WEB
### Commande utilisé

1. Créer un reseau pour docker (si pas deja fait):
`docker network create --driver bridge --subnet 172.16.2.0/24 --gateway 172.16.2.254 reseau-intern`

1. Si vous n'ètes pas sure vous pouvez checker avec: 
`docker inspect network reseau-interne`

1. Commande pour construire l'image: 
`docker build -t web-intern .`

1. Tag l'image : 
`docker tag web-intern loulou42/web-intern-adminproject`

1. Push l'image sur le hub: 
`docker push loulou42/web-intern-adminproject`

1. Run l'image:
`docker run -it --rm -d --network reseau-intern --ip 172.16.2.3 --name web-intern loulou42/web-intern-adminproject`

## USER
### Commande utilisé


1. Créer un reseau pour docker (si pas deja fait):
`docker network create --driver bridge --subnet 172.16.2.0/24 --gateway 172.16.2.254 reseau-intern`

1. Si vous n'ètes pas sure vous pouvez checker avec: 
`docker inspect network reseau-interne`

1. Commande pour construire l'image: 
`docker build -t user .`

1. Tag l'image : 
`docker tag web-intern loulou42/user-adminproject`

1. Push l'image sur le hub: 
`docker push loulou42/user-adminproject`

1. Run l'image:
`docker run -it --rm -d --network reseau-intern --ip 172.16.128.5 --dns 172.16.128.2 --name user loulou42/user-adminproject`

## Debuging
### Toutes les commande de base
* Pour voir tous les container : `docker ps -a` ou `docker container ls`
* Pour kill une image  : `docker image rm [image ID] --force`
* Pour kil un container : `docker container stop [container NAME]` ou `docker rm [container ID]`
* Pour voir tous les réseau : `docker network ls`
* Pour voir un certain réseau : `docker inspect network [nom network]`

# Organisation des configurations pour arrêter les services

## Resolveur

* `ps -a `
* `kill id`
* `systemctl stop named `
* `docker image rm [image ID] --force`
* 

## SOA

* `ps -a `
* `kill id`
* `systemctl stop named `


## WEB

* `sudo systemctl stop httpd`
* `sudo service httpd stop` (ancien version)

# Maintenance
## mise a jour du resolver ou du soa

1. arrêter d'abord le service  : `systemctl stop named`
1. checker si le service est donne : `ps -a` et `nmap localhost` (pouvoir si le port est up ou pas)
1. update le service : `apt update`
1. update : `apt-get install --only-upgrade bind9`
1. restart le service :   `systemctl start named`
## mise a jour du web interne 


# Troubleshooting

## Procédures et collecte d'information

En cas de dysfonctionnement :

commande : 
* vérifier la connexion entre deux entités à l'aide de la commande : `ping [service IP]`
* effectuer des requêtes DNS à l'aide de la commande : `dig`
utilisation : `dig @[135.125.101.243] [nom-de-domaine]`
* vérifier si les ports sont bien ouvert : `nmap`
utilisation : `nmap localhost`
* regarder si les ervice tourne `sudo service --status-all`
* utilisation cette commande pour le web `curl`
config : 
* vérifier les config du résolveur : 
- `named-checkconf /etc/bind/named.conf`
* vérifier les config du SOA : 
- `named-checkconf /etc/bind/named.conf`
- `named-checkconf /etc/bind/master/site`

log : 
* /var/log/apache
* /var/log/php

## Erreur fréquente

* un port est deja utilisé par un container
* une erreur ou oublie dans la ligne de commande du run (pour démarrer le service)
* l'utilisation du port 53
* autoriser des query depuis un groupe d'utilisateur 
