# Besoins techniques
* Le client a besoin d'être assurer que ces employés possèdent un accès au service interne et externe (du réseau d'entreprise) depuis leur poste de travail. 

* Le client a besoin que le contrôle du Traffic web soit possible grâce a un service de gestion d'identité pour l'utilisation des services internes.

* Le client a besoin d'un SOA externe.

# Identification et comparaison des solutions possibles

## Descriptif des solutions possibles
* Mise en place de BIND9
> Le service DNS (Domain Name System) est un service TCP/IP permettant la correspondance entre un nom de domaine qualifié (FQDN : Fully Qualified Domain Name) et une adresse IP, par exemple www.ubuntu-fr.org = 193.55.221.76. Ainsi, grâce à DNS, il n'est pas nécessaire de se souvenir des adresses IP. Un serveur qui héberge le service DNS est appelé "serveur de noms". Ubuntu est livré par défaut avec BIND (Berkley Internet Naming Daemon), le serveur DNS le plus utilisé sur Internet.

source : https://doc.ubuntu-fr.org/bind9#:~:text=Le%20service%20DNS%20(Domain%20Name,se%20souvenir%20des%20adresses%20IP.


* Mise en place d'un Dnsmasq
> Dnsmasq est un serveur léger conçu pour fournir les services DNS, DHCP, Bootstrap Protocol et TFTP pour un petit réseau, voire pour un poste de travail. Il permet d'offrir un service de nommage des machines du réseau interne non intégrées au service de nommage global (i.e. le service DNS d'Internet). Le service de nommage est associé au service d'adressage de telle manière que les machines dont le bail DHCP est fourni par Dnsmasq peuvent avoir automatiquement un nom DNS sur le réseau interne. Le logiciel offre un service DHCP statique ou dynamique.

source : https://fr.wikipedia.org/wiki/Dnsmasq#:~:text=Dnsmasq%20est%20un%20serveur%20l%C3%A9ger,service%20DNS%20d'Internet).
* Mise ne place d'un powerDNS
>PowerDNS est un serveur libre de nom de domaine sous licence GNU GPL. Il permet de gérer des noms de domaines dans une base de données PostgreSQL ou MySQL

source : https://fr.wikipedia.org/wiki/PowerDNS
## Comparatif (non finalisé)

|Bind9| PowerDNS | Dnsmasq |
|:-:|:-:|:-:|
| Documentation complète  | Documentation légère (mais communauté active) | Documentation normale |
| Très utilisé (70%) | Moyennement utilisé | Moyennement utilisé |
| Toutes les fonctionnalité DNS  | Fonctionne sur l'environnement Unix  | / |
| Serveur autoritaire |  Serveur autoritaire | Pas de serveur autoritaire |
| Résolveur récursif  | Résolveur récursif | Pas de résolveur récursif |
## Choix, descriptif précis et justification de la solution
Notre groupe a décidé d'implémenter le logiciel BIND9. <br></br>
BIND9 (Berkeley Internet Name Daemon) est le serveur le plus couramment utilisé et est totalement open source. Possédant une grande stabilité, une gestion des adresses IPv6. Une large communauté et d'une documentation complète et efficace. De plus, il existe un grand nombre de recueille de vulnérabilité actuelle de bind9 et par conséquent, une possibilité d'adaptation par rapport à ces vulnérabilités.



## Eléments de configuration
1. Création d'un conteneur Docker
1. Configuration de BIND9
1. Création et configuration des fichier interne
1. Création de zone pour le domaine
3. configuration resource record

