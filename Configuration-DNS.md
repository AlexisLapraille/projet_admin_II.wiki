
# Etat de fonctionnement

Toutes les fonctionnalités ont été configurées (cfr [Elements de configurations](https://github.com/AlexisLapraille/projet_admin_II/wiki/Analyse-DNS#el%C3%A9ments-de-configuration)).

### Voici les fonctionnalités qui fonctionnent :

#### 1. Installer Bind9

Installation se fait à l'aide de la commande "apt-get" et de l'écriture des fichiers de configuration de base.
- `named.conf.log` : Fichier contenant les paramètres des logs. Tous les fichiers se trouvent dans le "/etc/bind/"
- `named.conf` : C'est le fichier principal contenant tous les fichiers de configuration secondaire.
- `db.m1-4.ephec-ti.be` : Ficher contenant les RR de la zone `m1-4.ephec-ti.be`.
- `named.conf.default-zones` : Fichier contenant la configuration des zones par défaut.
- `named.conf.options` : Fichier contenant les options de Bind.
- `named.conf.local` : Fichier contenant l'enregistrement de la zone `m1-4.ephec-ti.be`.

#### 2. Implémenter Bind9
- Implémenter Bind9 avec les différents fichiers de configuration et de zone
 
# Fichiers de configuration
### Organisation des fichiers
Pour ce service les fichiers de configurations se trouvent dans le SOA INTERNE et le RESOLVER.
- Le fichier named.conf.options contient la configuration du SOA INTERNE.
- Le fichier named.conf qui contient la configuration du RESOLVER.

#### Fichiers de zones
Le fichier de zone se trouve dans le répertoire "/etc/bind/zones/" pour rassembler tous les fichiers de zones dans un seul et même répertoire.
Ce fichier permettra au serveur DNS de traduire un nom d'hôte qui se trouve dans sa zone en adresse IP.
