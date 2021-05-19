# Analyse de la sécurité

## les différentes attaques possible 
### Les attaques DNS:

* Les attaques DNS (DDOS vise le système du DNS):
> Une attaque DDoS réussie contre un serveur DNS peut provoquer une panne, ce qui rend les utilisateurs incapables de naviguer sur le Web
* Les attaques DNS Cache Poisoning and Spoofing : L’empoisonnement DNS survient lorsque l’un de ces caches est compromis.<br></br>

 
Spoofing : L'objectif de cette attaque est de rediriger, à leur insu, des Internautes vers des sites pirates. Pour la mener à bien, le pirate utilise des faiblesses du protocole DNS (Domain Name System) et/ou de son implémentation au travers des serveurs de nom de domaine

Poisoning : L'objectif est de corrompre le cache DNS avec de fausses informations pour, à nouveau rediriger l'utilisateur sur, par exemple, des sites frauduleux.

Par exemple, un utilisateur tape « gmail.com » dans un navigateur Web avec pour objectif d’aller consulter sa boîte email. Le DNS ayant été empoisonné, ce n’est pas la page gmail.com qui s’affiche mais une page frauduleuse choisie par l’attaquant, dans le but par exemple de récupérer les accès aux boîtes emails
- En exploitant le système de mise en cache DNS.<br></br>

### Les attaques Web:
* Les attaques par amplifications DNS (DDOS mais ne touche pas le système du DNS):
> Le but est de surcharger la cible et de ralentir ou de l’écraser. Les attaques par amplification ajoutent plus de puissance. Plutôt que d’envoyer le trafic directement d’un botnet à une victime, le botnet envoie des demandes à d’autres systèmes. Ces systèmes répondent en envoyant des volumes de trafic encore plus importants à la victime.
* INJECTION SQL
> Les défauts d’injection résultent d’une défaillance classique du filtrage des entrées non fiables. Cela peut arriver lorsque vous transmettez des données non filtrées au serveur SQL (injection SQL), au navigateur (XSS) – nous en reparlerons   au serveur LDAP (injection LDAP) ou ailleurs. Le problème ici est que l’attaquant peut injecter des commandes à ces entités, ce qui entraîne une perte de données et le piratage des navigateurs des clients.


* AUTHENTIFICATION BRISÉE
> Les fonctions d’application liées à l’ authentification et à la gestion de session ne sont souvent pas implémentées correctement, ce qui permet aux attaquants de compromettre les mots de passe, les clés ou les jetons de session, ou d’exploiter d’autres vulnérabilités d’implémentation pour prendre pour acquis l’identité d’autres utilisateurs.
* EXPOSITION DE DONNÉES SENSIBLES
> Cette vulnérabilité permet à un attaquant d’accéder à des données sensibles telles que des cartes de crédit, des identifiants fiscaux, des identifiants d’authentification, etc. pour commettre une fraude sur une carte de crédit, un vol d’identité ou tout autre crime. La perte de telles données peut avoir un impact important sur l’entreprise et nuire à sa réputation. Les données sensibles méritent une protection supplémentaire, telles que le cryptage à l’arrêt ou en transit, ainsi que des précautions spéciales en cas d’échange avec le navigateur.


* Mauvaises configurations de sécurité
> Le contrôle d’accès applique une stratégie empêchant les utilisateurs d’agir en dehors des autorisations prévues. Les défaillances conduisent généralement à la divulgation non autorisée d’informations, à la modification ou à la destruction de toutes les données, ou à l’exécution d’une fonction commerciale en dehors des limites de l’utilisateur.
# Sécurisation du service

## comment contrer les attaques sur le DNS
1. l'utilisation de de pare-feu vont être implémenté pour contrer les attaques de DDOS* l'utilisation de de pare-feu vont être implémenté pour contrer les attaques de DDOS (réalisé)
1. Mettre à jour les serveurs DNS (réalisé)
1. Configurer le serveur DNS pour qu'il ne résolve directement que les noms des machines du domaine sur lequel il a autorité (réalisé)
1. Limiter le cache (réalisé)
1. Vérifier que le cache ne garde pas les enregistrements additionnels.
1. l'utilisation du protocole DNSSEC
1. restreindre l'accès au serveur DNS (réalisé)

## comment contrer les attaques sur le web

1. Mettre en place un échange crypté entre client et web service (HTTPS).
1. Désactiver le support HTTP TRACE (HTPP requests/responses) sur les serveurs web et supprimer la prise en charge de HTTP TRACE sur les serveurs web.
1. Mécanisme de contrôle d'accès fiable. (réalisé)
1. Mettre les informations dans un flux de données empêchant les pirates de contourner la sécurité. (réalisé)
source : https://blog.nameshield.com/fr/2017/09/06/3-attaques-dns-plus-communes-combattre/
source : https://avengering.com/examiner-les-10-principaux-risques-de-securite-lies-a-owasp/
