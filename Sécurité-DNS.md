# Analyse de la sécurité
## Risques et Vulnérabilités

- DoS, "deny of services" : on surcharge le serveur cible de requêtes pour le faire tomber et empêcher son utilisation. Les utilisateurs n'auraient donc plus accès au serveur.      

- L'usurpation DNS (spoofing) : L'objectif de cette attaque est de rediriger, à leur insu, des Internautes vers des sites pirates. Pour la mener à bien, le pirate utilise des faiblesses du protocole DNS (Domain Name System) et/ou de son implémentation au travers des serveurs de nom de domaine
 
- Cache poisonning : L'objectif est de corrompre le cache DNS avec de fausses informations pour, à nouveau rediriger l'utilisateur sur, par exemple, des sites frauduleux.

https://www.securiteinfo.com/attaques/hacking/dnsspoofing.shtml#:~:text=Il%20existe%20deux%20principales%20attaques,valide%20d'une%20machine%20publique.

## Contre-mesures possibles

1. Mettre à jour les serveurs DNS
1. Configurer le serveur DNS pour qu'il ne résolve directement que les noms des machines du domaine sur lequel il a autorité
1. Limiter le cache
1. Vérifier que le cache ne garde pas les enregistrements additionnels.


## Contre-mesures mise en place et justifications    

- Mises à jour régulières, au cas où des failles sont découvertes sur des versions précédentes
- Modifier l'allow-query du fichier named.conf.options pour limiter les requêtes autorisées

(rien de plus pour l'instant (vps down))

## Configuration des contre-mesures mises en places

- Modifier directiement le fichier de zone dans un éditeur de texte :     
"allow-query { .... }"



# Sécurisation du service
## Implémentation de DNSSec
à venir
## Pas de transfert de zone autorisé
à venir
## Passe le test d'un outils de vérification
(https://mxtoolbox.com/SuperTool.aspx)

à venir


Alexis Lapraille