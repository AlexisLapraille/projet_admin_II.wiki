# Analyse
## Besoins techniques
* Plan d'adressage IP
* Mise en place d'un serveur SOA interne
* Mise en place d'un serveur résolveur
* Mettre en place un contrôle de trafic web généré par les employés
* Gestion des identités des employés au niveau des services internes
## Solutions Possibles
* Mise en place de BIND9
> Le service DNS (Domain Name System) est un service TCP/IP permettant la correspondance entre un nom de domaine qualifié (FQDN : Fully Qualified Domain Name) et une adresse IP, par exemple www.ubuntu-fr.org = 193.55.221.76. Ainsi, grâce à DNS, il n'est pas nécessaire de se souvenir des adresses IP. Un serveur qui héberge le service DNS est appelé "serveur de noms". Ubuntu est livré par défaut avec BIND (Berkley Internet Naming Daemon), le serveur DNS le plus utilisé sur Internet.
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