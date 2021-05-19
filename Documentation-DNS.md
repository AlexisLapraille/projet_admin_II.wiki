
# Documentation DNS
## Organisation des configurations
- Tout les fichiers de configurations du DNS se situent dans le répertoire **etc**
1. **named.conf** : Ce fichier est le fichier de configuration principal du serveur DNS.
   
```
// This is the primary configuration file for the BIND DNS server named.
#Ce fichier est le fichier de configuration du serveur DNS.

include "/etc/bind/named.conf.options";
#Ce fichier contient l'ensemble des options de configuration du serveur DNS. 

include "/etc/bind/named.conf.local";
#Ce fichier contient la configuration locale du serveur DNS, on y déclare les zones associées au domaine.
```       

2. **named.conf.local** : Ce fichier contient la configuration locale du serveur DNS, on y déclare les zones associées au domaine.
 
```
/ Ajout d'une zone DNS à BIND9 pour le transformer en serveur maitre primaire

zone "m1-4.ephec-ti.be" {
    type master;
    file "/etc/bind/zones/db.m1-4.ephec-ti.be";
};
```       

3. **named.conf.option** : Ce fichier contient l'ensemble des options de configuration du serveur DNS.

```
//Ce fichier contient l'ensemble des options de configuration du serveur DNS. 
options {
	directory "/var/cache/bind";
	
	querylog yes;
	listen-on port 53 { any; };
	listen-on { any; };
	allow-query { any; };

	// If there is a firewall between you and nameservers you want
	// to talk to, you may need to fix the firewall to allow multiple
	// ports to talk.  See http://www.kb.cert.org/vuls/id/800113

	// If your ISP provided one or more IP addresses for stable 
	// nameservers, you probably want to use them as forwarders.  
	// Uncomment the following block, and insert the addresses replacing 
	// the all-0's placeholder.

	//forwarders {
	// 	0.0.0.0;
	//};

	//dnssec-enable yes;
  	//dnssec-validation auto;
  	//dnssec-lookaside auto;

	

	

    recursion no;
    allow-transfer { none; };




	//========================================================================
	// If BIND logs error messages about the root key being expired,
	// you will need to update your keys.  See https://www.isc.org/bind-keys
	//========================================================================
	
    
};
```       

1. le fichier `db.m1-4.ephec-ti.be`

```
$ORIGIN m1-4.ephec-ti.be.     ;designates the start of this zone file in the namespace
$TTL 86400                   ; default time to live

@ IN SOA ns.m1-4.ephec-ti.be. admin.m1-4.ephec-ti.be. (
        2021032801  ; serial number
        21600       ; Refresh
        3600        ; Retry
        1209600     ; Expire
        86400       ; Min TTL
        )

m1-4.ephec-ti.be.   	IN      NS      ns.m1-4.ephec-ti.be.
@       IN      NS      ns.m1-4.ephec-ti.be.
@       IN      MX      10 mail.m1-4.ephec-ti.be.
@       IN      A       135.125.101.243


ns      IN     A        135.125.101.243
www     IN     A        135.125.101.243
b2b     IN     A        135.125.101.243
mail    IN     A        135.125.101.243
voip    IN     A        135.125.101.243


```
## dockerfile 

```
# La version d'ubuntu tirée du site, bionic = 18.04
FROM ubuntu:bionic

# Update de bind au cas ou, eviter des failles sécurité
RUN apt-get update && apt-get upgrade -y

# Installation de bind9 et des outils dns
RUN apt-get install -y bind9
RUN apt-get install -y dnsutils
RUN apt-get install -y bind9utils
RUN apt-get install -y bind9-doc

# Copie de nos fichiers de configuration
COPY named.conf /etc/bind/
COPY named.conf.options /etc/bind/
COPY named.conf.local /etc/bind/
COPY named.conf.log /etc/bind/
COPY db.m1-4.ephec-ti.be /etc/bind/zones/

# Ouverture du port 53 en UDP/TCP
EXPOSE 53/udp
EXPOSE 53/tcp

# Lancement du service dns 
CMD named -g


```

**Arborescence de fichier **

![](https://github.com/AlexisLapraille/projet_admin_II/blob/main/images/bind%20arborescences.PNG)
## configurer bind 

### Par quoi commencé !
suivre le fichier readme de bind 
```
# Commande utilisé

1. Créer un reseau pour docker (si pas deja fait):
`docker network create --driver bridge --subnet 172.168.0.0/24 --gateway 172.168.0.254 dmz`

1. Si vous n'ètes pas sure vous pouvez checker avec: 
`docker inspect network dmz`

1. Commande pour construire l'image du DNS: 
`docker build -t dns .`

1. Tag l'image : 
`docker tag dns loulou42/ns-adminproject`

1. Push l'image sur le hub: 
`docker push loulou42/ns-adminproject`

1. Run l'image:
`docker run --name ns -d --publish 53:53/tcp --publish 53:53/udp --net dmz --ip 172.168.0.1 --network-alias ns loulou42/ns-adminproject`

```

### les commande utile 
```
dig @135.125.101.243 ns.m1-4.ephec-ti.be
dig -t SOA m1-4.ephec-ti.be
dig -t NS m1-4.ephec-ti.be
dig -t MX m1-4.ephec-ti.be

//checker les zones

named-checkzone [zonename] [filename]
named-checkzone ubuntu-fr.lan /etc/bind/db.ubuntu-fr.lan
named-checkzone 1.168.192.in-addr.arpa /etc/bind/db.192

```
> après avoir effectuer toutes les commandes dans l'ordre vous pouvez utilisé les commande suivant 
* vérifier la connexion entre deux entités à l'aide de la commande : `ping [service IP]`
* effectuer des requêtes DNS à l'aide de la commande : `dig`
utilisation : `dig @[135.125.101.243] [nom-de-domaine]`
* vérifier si les ports sont bien ouvert : `nmap`
utilisation : `nmap localhost`
* regarder si les service tourne `sudo service --status-all`


## Commande utiles pour le service DNS
**Ajouter**  
- Ajout d'un serveur : il faut ajouter une ligne dans le fichier de zone et redémarrer          
_commande : "nom serveur" IN "type d'adresse" "ip"_

**Supprimer**
- Suppression d'un serveur : il faut retirer la ligne qui concerne le serveur dans le fichier de zone et redémarrer     
 
**Modifier**
- Modifier un serveur : modifier la ligne qui concerne le serveur dans le fichier de zone et redémarrer      

## Mise à jour
- apt-get update
- apt-get upgrade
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


https://wiki.debian.org/fr/Bind9#Disposition_r.2BAOk-seau
https://wiki.debian.org/fr/Bind9
Alexis Lapraille