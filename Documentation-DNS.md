
# Documentation DNS
## Organisation des configurations
- Tout les fichiers de configurations du DNS se situent dans le répertoire **etc**
1. **named.conf** : Ce fichier est le fichier de configuration principal du serveur DNS.

_exemple d'un fichier named.conf_      
```
// Gérer les acls
acl internals { 127.0.0.0/8; 192.168.0.0/24; };

// Charger les options
include "/etc/bind/named.conf.options";

// Déclaration de la clef TSIG utilisée pour la mise à jour dynamique
include "/etc/bind/ns-example-com_rndc-key";

// Configurer le canal de communication pour administrer BIND9 avec rndc
// Par défaut, la clef est située dans le fichier rndc.key et utilisée par
// rndc et bind9 sur localhost
controls {
        inet 127.0.0.1 port 953 allow { 127.0.0.1; };
};

// prime the server with knowledge of the root servers
zone "." {
        type hint;
        file "/etc/bind/db.root";
};


include "/etc/bind/named.conf.default-zones";
include "/etc/bind/named.conf.local";
```       

2. **named.conf.local** : Ce fichier contient la configuration locale du serveur DNS, on y déclare les zones associées au domaine.

_exemple_   
```
// Gérer les fichiers de logs
include "/etc/bind/named.conf.log";

// Gestion du domaine example.com
// ------------------------------
//  - Le serveur est défini comme maître sur ce domaine
//  - Il n'y a aucun forwarder pour ce domaine car nous avons la main mise dessus.
//    Pour tous les autres domaines, nous utiliserons le forwarder mentionné dans *named.conf.options*
//  - Les entrees sur le domaine peuvent être ajoutées dynamiquement avec le clef ns-example-com_rndc-key
zone "example.com" {
        type master;
        file "/var/cache/bind/db.example.com";
        forwarders {};
        allow-update { key ns-example-com_rndc-key; };
};
zone "0.168.192.in-addr.arpa" {
        type master;
        file "/var/cache/bind/db.example.com.inv";
        forwarders {};
        allow-update { key ns-example-com_rndc-key; };
};

// Consider adding the 1918 zones here, if they are not used in your
// organization
include "/etc/bind/zones.rfc1918";
```       

3. **named.conf.option** : Ce fichier contient l'ensemble des options de configuration du serveur DNS.


_exemple_  
```
options {
        directory "/var/cache/bind";

        // Port d'échange entre les serveurs DNS
        query-source address * port *;

        // Transmettre les requêtes à 192.168.1.1 si ce serveur ne sait pas résoudre ces adresses.
        // On pourrait aussi bien renseigner les serveurs DNS du FAI plutôt que de renseigner
        // l'adresse IP du routeur (xxxbox)
        forward only;
        forwarders { 192.168.1.1; };

        auth-nxdomain no;    # conform to RFC1035

        // À partir de 9.9.5 ARM, désactiver le scan des interfaces pour éviter l'arrêt inopiné de l'écoute
        interface-interval 0;
        // Ecouter sur les interfaces locales uniquement (IPV4)
        listen-on-v6 { none; };
        listen-on { 127.0.0.1; 192.168.0.1; };

        // Ne pas transférer les informations de zones aux DNS secondaires
        allow-transfer { none; };

        // Accepter les requêtes pour le réseau interne uniquement
        allow-query { internals; };

        // Autoriser les requêtes récursives pour les hôtes locaux
        allow-recursion { internals; };

        // Ne pas rendre publique la version de BIND
        version none;
};
```       

4. **named.conf.default_zones**


_exemple_      
```       
// be authoritative for the localhost forward and reverse zones, and for
// broadcast zones as per RFC 1912
zone "localhost" {
        type master;
        file "/etc/bind/db.local";
};
zone "127.in-addr.arpa" {
        type master;
        file "/etc/bind/db.127";
};
zone "0.in-addr.arpa" {
        type master;
        file "/etc/bind/db.0";
};
zone "255.in-addr.arpa" {
        type master;
        file "/etc/bind/db.255";
};  
```


**Arborescence**

![](https://github.com/AlexisLapraille/projet_admin_II/blob/main/images/organisationBind.PNG)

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
## Troubleshooting
- Chemin des logs : "/var/log"
- Voir tout les logs : ls
- Afiicher un log : cat "xxx.log"
## Erreur fréquentes
- (type d'erreur) -> (solution/comment les corriger)

https://wiki.debian.org/fr/Bind9#Disposition_r.2BAOk-seau
https://wiki.debian.org/fr/Bind9
Alexis Lapraille