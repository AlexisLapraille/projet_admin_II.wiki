# Analyse
## Besoins techniques
* Plan d'adressage IP
* Mise en place d'un serveur SOA interne
* Mise en place d'un serveur résolveur
* Mettre en place un contrôle de trafic web généré par les employés
* Gestion des identités des employés au niveau des services internes

## Solutions Possibles
### DNS
Les logiciels disponibles pour le DNS sont : Bind9, PowerDNS, DnsMasq
* Bind9
> 
* PowerDNS
> PowerDNS est un serveur DNS qui fonctionne sur la plupart des dérivés Unix. PowerDNS propose un grand nombre de backends différents allant des fichiers de zone de style BIND simples aux bases de données relationnelles et aux algorithmes d'équilibrage de charge / de basculement. Un récurseur DNS est également inclus en tant que programme distinct.

> PowerDNS fournit un DNS faisant autorité ('hébergement'), une résolution ('mise en cache') DNS, une préparation à l'intégration d'entreprise, une API pour provisionner les zones et les enregistrements, un débogage DevTools.

> PowerDNS sert les données DNS telles qu'elles sont stockées dans des fichiers texte brut, ou dans des bases de données tierces telles que comme MySQL, PostgreSQL, Microsoft SQL Server, Oracle ou Sybase.

* DnsMasq
> DnsMasq est un petit serveur DNS (cache DNS) qui intègre un serveur DHCP. Peu gourmand en ressources et très simple à configurer, il est bien adapté à une installation sur une solution embarquée telle qu’un routeur ou point d’accès wifi.

### Web
Les logiciels disponibles pour le web sont : Apache et Nginx

* Bind9
> 
* PowerDNS
> PowerDNS est un serveur DNS qui fonctionne sur la plupart des dérivés Unix. PowerDNS propose un grand nombre de backends différents allant des fichiers de zone de style BIND simples aux bases de données relationnelles et aux algorithmes d'équilibrage de charge / de basculement. Un récurseur DNS est également inclus en tant que programme distinct.

> PowerDNS fournit un DNS faisant autorité ('hébergement'), une résolution ('mise en cache') DNS, une préparation à l'intégration d'entreprise, une API pour provisionner les zones et les enregistrements, un débogage DevTools.

> PowerDNS sert les données DNS telles qu'elles sont stockées dans des fichiers texte brut, ou dans des bases de données tierces telles que comme MySQL, PostgreSQL, Microsoft SQL Server, Oracle ou Sybase.

* DnsMasq
> DnsMasq est un petit serveur DNS (cache DNS) qui intègre un serveur DHCP. Peu gourmand en ressources et très simple à configurer, il est bien adapté à une installation sur une solution embarquée telle qu’un routeur ou point d’accès wifi.

### Comparatif

|Bind9| PowerDNS | Dnsmasq |
|:-:|:-:|:-:|
| Documentation complète  | Documentation légère | Documentation normale |
| Très utilisé (70%) | Peu utilisé | Moyennement utilisé |
| Toutes les fonctionnalité DNS  | Fonctionne sur l'environnement Unix  |  |
| Serveur autoritaire |  Pas de serveur autoritaire | Pas de serveur autoritaire |
| Résolveur récursif  | Pas de résolveur récursif | Pas de résolveur récursif |
## Solutions choisies + Justification

Notre groupe a décidé d'implémenter le logiciel Bind9.
Bind9 peut être utilisé pour exécuter un serveur DNS de mise en cache ou un serveur de noms faisant autorité, et fournit des fonctionnalités telles que l'équilibrage de charge, la notification, la mise à jour dynamique, le DNS fractionné, DNSSEC, IPv6, ...

Il est le serveur DNS le plus utilisé de nos jours et il est totalement open-source. Il est reconnu comme étant un serveur stable et très populaire. De plus, il est l'un des seuls serveurs DNS qui couvre toutes les fonctionnalités DNS de base.

## Etapes de configurations