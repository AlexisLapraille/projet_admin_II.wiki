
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