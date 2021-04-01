# Analyse
## Besoins techniques
* Plan d'adressage IP
* Mise en place d'un serveur SOA interne
* Mise en place d'un serveur résolveur
* Mettre en place un contrôle de trafic web généré par les employés
* Gestion des identités des employés au niveau des services internes
## Solutions Possibles
* Bind9
> 
* PowerDNS
> PowerDNS est un serveur DNS qui fonctionne sur la plupart des dérivés Unix. PowerDNS propose un grand nombre de backends différents allant des fichiers de zone de style BIND simples aux bases de données relationnelles et aux algorithmes d'équilibrage de charge / de basculement. Un récurseur DNS est également inclus en tant que programme distinct.

> PowerDNS fournit un DNS faisant autorité ('hébergement'), une résolution ('mise en cache') DNS, une préparation à l'intégration d'entreprise, une API pour provisionner les zones et les enregistrements, un débogage DevTools.

> PowerDNS sert les données DNS telles qu'elles sont stockées dans des fichiers texte brut, ou dans des bases de données tierces telles que comme MySQL, PostgreSQL, Microsoft SQL Server, Oracle ou Sybase.

* Dnsmasq
> 
### Comparatif
|Bind9| PowerDNS | Dnsmasq |
|:-:|:-:|:-:|
| documentation complète  | documentation légère | documentation normale |
| très utilisé (70%) | peu utilisé | moyennement utilisé |
| toutes les fonctionnalité DNS  | fonctionne sur l'environnement Unix  |  |
| serveur autoritaire |  pas de serveur autoritaire | pas de serveur autoritaire |
| Résolveur récursif  | pas de résolveur récursif | pas de résolveur récursif |
## Solutions choisies + Justification

## Etapes de configurations