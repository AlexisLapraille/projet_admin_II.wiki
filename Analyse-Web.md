# Analyse
## Besoins techniques
- Site présentant les produits de l'entreprise : www.woodytoys.be 
- Site de vente réservé uniquement de vendeur à vendeur : b2b.woodytoys.be 
- Un outil ERP Web uniquement accessible sur le réseau interne pour la gestion des clients, commandes, stocks et l'organisation de la production

_NB : "Le code source de ces trois sites est préexistant, il s’agit d’un site statique en HTML/CSS pour le site vitrine, et de sites dynamiques en PHP/MySQL pour l’ERP et le site de vente en ligne."_

Donc un logiciel permettant : 
- de gérer plusieurs sites webs      
- d'interagir des APIs       
- d'interagir avec une base de données    


## Solutions possibles

- Apache : Apache est un logiciel de serveur web gratuit et open-source qui alimente environ 46% des sites web à travers le monde. Le nom officiel est Serveur Apache HTTP et il est maintenu et développé par Apache Software Foundation. Il permet aux propriétaires de sites web de servir du contenu sur le web. C’est l’un des serveurs web les plus anciens et les plus fiables avec une première version sortie il y a plus de 20 ans, en 1995.    
- Ngnix :  C'est un serveur web open-source qui, depuis son succès initial en tant que serveur web, est maintenant aussi utilisé comme reverse proxy, cache HTTP, et load balancer. Ses racines sont dans l’optimisation des performances à l’échelle, NGINX surpasse souvent d’autres serveurs web populaires dans les tests de benchmarks, en particulier dans les situations avec un contenu statique et/ou des requêtes simultanées élevées

## Comparatif   
Apache vs Nginx

Apache permet de configurer facilement son serveur web à l'aide du fichier ".htaccess". Il existe de nombreuse manière de configurer, de modifier et de travailler avec ce fichier car il offre une grande flexibilité pour configurer la façon dont apache traite les requête entrantes (redirection, modification URL, limites de mémoire, protection de répertoires…). Cependant Nginx ne prend pas en charge ce genre de fichier. Il est aussi important de noter qu'un des avantages principaux d'Apache est qu'il est possible de configurer un fichier ".htaccess" pour chaque niveau ou répertoire de l'arborescence. Apache permet aussi de faire du multisite et de mutualisé les ressources de serveurs sur lequel Apache tourne. Attention toute fois, cette flexibilité a un coût, chaque fichier de configuration impact la performance du serveur. Apache peut aussi traiter des pages statiques comme dynamiques et d'interagir avec du PHP en interne si besoin.

| \             | Apache                                                               | Nginx                                                             |
|---------------|----------------------------------------------------------------------|-------------------------------------------------------------------|
| Configuration | Très facile                                                          | Facile en surface mais complexe si l'on veut intégrer des modules |
| Support       | Windows et Linux complet                                             | Linux complet / Peu compatible avec Windows                       |
| Popularité    | Très populaire / installé par défaut sur certaine distribution Linux | Populaire / grande croissance                                     |
| Documentation | Complète                                                             | Complète                                                          |
| Perfs         | Performant mais dépendant du nombre de .htaccess                     | Léger et performant                                               |
## Solution choisie

Au vue du comparatif ci-dessus on peut observer que les deux solutions sont viables malgré leurs différences. Le groupe a cependant décidé d'utiliser
Apache comme serveur web. Ce qui a le plus peser dans la balance sont la facilité de configuration au prix de la performance à grande échelle, la facilité d'accès a la documentation grâce a sa grande popularité et sa stabilité/fiabilité.

## Configuration/Implémentation

* Installation d'Apache un des vps du groupe
* Installation de PHP sur le même vps
* Installer (ou connecter) le vps à la base de données du projet
* Lier le domaine des sites au vps
* Sécuriser l'accès au domaine b2b

--------------------------------------------------------------------------------------


## Sources           
http://guillaume-cortes.fr/serveur-nginx-debian-9/        
https://web.developpez.com/tutoriels/creer-serveur-web-nginx-php-mariadb/          
http://www.ocean.fsu.edu/
https://www.hostinger.fr/tutoriels/quest-ce-quapache-serveur-web-apache/
https://www.zdnet.fr/guide-achat/quels-sont-les-serveurs-web-open-source-39840852.htm         
https://kinsta.com/fr/blog/nginx-vs-apache/
https://kinsta.com/fr/base-de-connaissances/qu-est-ce-que-nginx/
https://www.tophebergeur.com/blog/comparatif-apache-vs-nginx/#:~:text=La%20principale%20diff%C3%A9rence%20entre%20Apache,requ%C3%AAtes%20pour%20un%20seul%20thread.
https://guillaume-cortes.fr/serveur-web-apache-debian-9/


