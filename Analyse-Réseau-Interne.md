
# Besoins techniques
* Plan d'adressage IP
* Mise en place d'un serveur SOA interne
* Mise en place d'un serveur résolveur
* Mettre en place un contrôle de trafic web généré par les employés
* Gestion des identités des employés au niveau des services internes

# Solutions Possibles
## SOA et Résolveur
Les logiciels disponibles pour le DNS sont : Bind9, PowerDNS, DnsMasq
* `Bind9`
> Le service DNS (Domain Name System) est un service TCP/IP permettant la correspondance entre un nom de domaine qualifié (FQDN : Fully Qualified Domain Name) et une adresse IP, par exemple www.ubuntu-fr.org = 193.55.221.76. Ainsi, grâce à DNS, il n'est pas nécessaire de se souvenir des adresses IP.
* `PowerDNS`
> PowerDNS est un serveur DNS qui fonctionne sur la plupart des dérivés Unix. PowerDNS propose un grand nombre de backends différents allant des fichiers de zone de style BIND simples aux bases de données relationnelles et aux algorithmes d'équilibrage de charge / de basculement. Un récurseur DNS est également inclus en tant que programme distinct.

> PowerDNS fournit un DNS faisant autorité ('hébergement'), une résolution ('mise en cache') DNS, une préparation à l'intégration d'entreprise, une API pour provisionner les zones et les enregistrements, un débogage DevTools.

> PowerDNS sert les données DNS telles qu'elles sont stockées dans des fichiers texte brut, ou dans des bases de données tierces telles que comme MySQL, PostgreSQL, Microsoft SQL Server, Oracle ou Sybase.

* `DnsMasq`
> DnsMasq est un petit serveur DNS (cache DNS) qui intègre un serveur DHCP. Peu gourmand en ressources et très simple à configurer, il est bien adapté à une installation sur une solution embarquée telle qu’un routeur ou point d’accès wifi.

## Comparatif DNS

|Bind9| PowerDNS | Dnsmasq |
|:-:|:-:|:-:|
| Documentation complète  | Documentation légère | Documentation normale |
| Très utilisé (70%) | Peu utilisé | Moyennement utilisé |
| Toutes les fonctionnalité DNS  | Fonctionne sur l'environnement Unix  | / |
| Serveur autoritaire |  Pas de serveur autoritaire | Pas de serveur autoritaire |
| Résolveur récursif  | Pas de résolveur récursif | Pas de résolveur récursif |
## Web
Les logiciels disponibles pour le web sont : Apache et Nginx

* `Apache`
> Apache est un serveur web open-source et multiplateforme populaire qui est, selon les chiffres, le serveur web le plus populaire qui existe. Comme d’autres serveurs web, Apache gère les aspects en arrière plan de la gestion des fichiers de votre site web pour les visiteurs.
* `Nginx`
> Nginx est un serveur web open-source qui, depuis son succès initial en tant que serveur web, est maintenant aussi utilisé comme reverse proxy, cache HTTP, et load balancer (répartition des charges). Nginx surpasse souvent d’autres serveurs web populaires dans les tests de benchmarks, en particulier dans les situations avec un contenu statique et/ou des requêtes simultanées élevées

## Comparatif Web

|Apache| Nginx |
|:-:|:-:|
| Complexe | Peu Modulable |
| Bonne documentation | Bonne documentation |
| Pas de connexions simultanées | Connexions simultanées |
| Multi-plateforme  | Moins multi-plateforme |
| Traite les contenus dynamiques | Ne traite pas les contenus dynamiques |
| Plus populaire | Moins populaire |
# Solutions choisies + Justification

### SOA et Résolveur
Notre groupe a décidé d'implémenter le logiciel Bind9.
Bind9 peut être utilisé pour exécuter un serveur DNS de mise en cache ou un serveur de noms faisant autorité, et fournit des fonctionnalités telles que l'équilibrage de charge, la notification, la mise à jour dynamique, le DNS fractionné, DNSSEC, IPv6, ...

Il est le serveur DNS le plus utilisé de nos jours et il est totalement open-source. Il est reconnu comme étant un serveur stable et très populaire. De plus, il est l'un des seuls serveurs DNS qui couvre toutes les fonctionnalités DNS de base.

### Web
Notre groupe a décidé d'utiliser Apache car la forte présence de documentation va nous être utile. De plus, les désavantages liés à Apache ne nous limitent pas dans l'avancement de notre projet.
# Etapes de configurations

###### Les [sources](https://github.com/AlexisLapraille/projet_admin_II/wiki/Bibliographie#r%C3%A9seau-interne) pour cette page.