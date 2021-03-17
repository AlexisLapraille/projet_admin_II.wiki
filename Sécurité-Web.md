# Analyse de la sécurité
## Risques et Vulnérabilités 
- `Attaques DOS`, Denial Of Service Attack : Il y a plusieurs sortes d'attaques DOS comme la **surcharge de la structure des documents** en créant une arborescence infinie ou en créant des valeurs incorrectes, la **surcharge de la taille du document** ce qui va provoquer une consommation de mémoire trop importante, et la **replay attack** qui est basée sur un envoi de requêtes à répétition dans de petites intervalles de temps ce qui peut mener à une surcharge du service

- `SQL Injections` : C'est un type de stratégie que les pirates peuvent utiliser pour s'approprier les codes du site web d'une victime. Le but étant d'injecter le codes SQL de la victime dans son propre flux de données, ils modifient donc les demandes SQL. Ils ne peuvent pas avoir l'accès direct à la base de données mais ils peuvent faire des requêtes sur le serveur web et serveur va donc faire des requêtes à la base de données. C'est grâce çà cela qu'ils peuvent donner de mauvaises informations au serveur web et au serveur SQL, pour enfin obtenir des informations depuis la base de données.

- `Scripts XSS (Cross-Site Scripting)` : C'est une attaque par injection de code du coté utilisateur. Le but de l'attaquant est d'exécuter des scripts malveillants dans le navigateur web en dissimulant du code malveillant dans l'application web ou dans une page web. L'attaque se produit lorsqu'une personne consulte la page ou l'application web qui exécute le code malveillant.

- `Contrôle d'accès cassé` : Le contrôle d'accès sert à gérer l'accès à certains contenus en fonction de l'utilité. Le problème est qu'il faut mettre en place un mécanisme de contrôle d'accès fiable car cela pourrait entrainer des failles de sécurité que les pirates informatiques peuvent exploiter, jusqu'à prendre en charge l'administration du site web.

- `Vol des sessions` : Le danger principal repose sur le fait que l'échange entre le client et le fournisseur ne soit pas crypté. Le risques est donc que la personne qui "écoute" peut facilement intercepter les informations et se faire passer pour le client.


## Contre-mesures possibles
1. Mettre les informations dans un flux de données empêchant les pirates de contourner la sécurité.
2. Désactiver le support HTTP TRACE (HTPP requests/responses) sur les serveurs web et supprimer la prise en charge de HTTP TRACE sur les serveurs web.
3. Mécanisme de contrôle d'accès fiable.
4. Mettre en place un échange crypté entre client et web service.


## Contre-mesures mise en place et justifications    
1. Mettre en œuvre les différentes contre-mesures possibles


## Configuration des contre-mesures mises en places
à venir


# Sécurisation du service
## Protection des fichiers des sites web
à venir


## Accessibilité base de données
à venir


## Permission d'accès du serveur web à la base de données
à venir


## Sécurisation des formulaires du site
à venir


### Sources : 
- https://geekflare.com/fr/web-backend-security-risk/
- https://www.bart-konieczny.com/fr/blog/securite-des-applications-web/securie-des-web-services-les-attaques#:~:text=Le%20premier%20danger%20commun%20entre,lieu%20d'un%20integer).&text=L'un%20des%20moyens%20de,leur%20soumission%20dans%20l'application.
- https://www.titanhq.fr/blog/owasp-risques-critiques-securite-applications/