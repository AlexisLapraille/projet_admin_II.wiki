# Analyse
## Besoins techniques
- Site présentant les produits de l'entreprise : www.woodytoys.be 
- Site de vente réservé uniquement de vendeur à vendeur : b2b.woodytoys.be 
- Un outil ERP Web uniquement accessible sur le réseau interne pour la gestion des clients, commandes, stocks et l'organisation de la production

_NB : "Le code source de ces trois sites est préexistant, il s’agit d’un site statique en HTML/CSS pour le site vitrine, et de sites dynamiques en PHP/MySQL pour l’ERP et le site de vente en ligne."_


## Solutions possibles et comparatifs
- Apache, Nginx, Tomcat, NodeJs, Lighttpd. Il existe plein d'offres différentes pour ce qui est des serveurs Web. Je vais surtout me concentrer sur deux d'entre eux.

![](https://github.com/AlexisLapraille/projet_admin_II/blob/main/images/comparatifApNg.PNG)

src        
https://www.zdnet.fr/guide-achat/quels-sont-les-serveurs-web-open-source-39840852.htm         
https://kinsta.com/fr/blog/nginx-vs-apache/

## Solution choisie

Au vue du comparatif ci-dessus le groupe a décidé d'utiliser le serveur web Apache. Faisant partie d'une suite de logiciel appelée LAMP (Linux Apache MySql Php) il nous parait encore plus adéquat. L'avantage de la documentation poussée et de sa popularité joue un rôle primordial dans notre choix de laisser tomber Nginx.

## Configuration/Implémentation

**Apache** 
- Serveur Debian
1. Mise à jour : apt-get update et apt-get upgrade
1. Installer Apache : apt-get install apache2
1. Redémarrer le service : /etc/init.d/apache2 restart

Arborescence :              
![](https://github.com/AlexisLapraille/projet_admin_II/blob/main/images/arborescence_apache2.PNG)

**apache2.conf** est le fichier de configuration principal. Il rassemble les éléments en incluant tous les fichiers de configuration restants lors du démarrage du serveur Web.      

**ports.conf** est toujours inclus à partir du fichier de configuration principal. Il est utilisé pour déterminer les ports d'écoute pour les connexions entrantes, et ce fichier peut être personnalisé à tout moment.

--------------------------------------------------------------------------------------


**sources**           
http://guillaume-cortes.fr/serveur-nginx-debian-9/        
https://web.developpez.com/tutoriels/creer-serveur-web-nginx-php-mariadb/          
http://www.ocean.fsu.edu/
https://wiki.debian.org/fr/Bind9






