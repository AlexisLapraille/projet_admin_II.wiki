# Installation

## Commandes docker utile :
* Créer une image : `docker build -t [image-name]`
* Créer un container : `docker run -tid -p [container-port]:[host-machine-port] --name [container-name] [image-name]`
* Créer un tag : `docker tag [image-name] AlexisLapraille/projet-admin-2:[tag-name]`

* Afficher les containers : `docker ps -a`
* Push un tag sur dockerhub : `docker push AlexisLapraille/projet-admin-2:[tag-name]`
* Executer des commande dans un container : `docker exec -it [container-name] bash`
* Chercher une image sur dockerhub : `docker pull AlexisLapraille/projet-admin-2:[tag-name]`

## Commande utilisé

pour ce qui est des commandes utilisé, vous les trouverez ici cfr [README](https://github.com/AlexisLapraille/projet_admin_II/blob/main/Louis/Web/README.md)

## site web
http://www.m1-4.ephec-ti.be./ et http://b2b.m1-4.ephec-ti.be./

# Organisation des fichiers

![](https://github.com/AlexisLapraille/projet_admin_II/blob/main/images/web_arboresence.PNG)

## Justification 
### Les fichier se retrouvent tous dans un fichier commun `web`, qui possède 2 directory : site et config et un Dockerfile (création de l'image apache).
* site possèdent 2 directory : 
1. b2b (site dynamique) avec un fichier index.php 
2. www (site statique) avec un fichier index.html
* config qui possède un file :
1. httpd.conf (le fichier de configuration apache) 

Rem : un dossier db à été creer pour contenir le dockerfile pour créer un base de donnée mysql 

# Troubleshooting

Pour accéder au log, il suffit de taper : `docker exec -it [id] bash -l` 
* systemctl status apache =  si le serveur est running
* journalctl = observer les logs
* apachectl = check les configuration d'apache

### network

![image](https://github.com/AlexisLapraille/projet_admin_II/blob/main/images/dmz.PNG)


source : https://www.digitalocean.com/community/tutorials/how-to-troubleshoot-common-apache-errors
source: https://openclassrooms.com/fr/courses/857447-apprenez-le-fonctionnement-des-reseaux-tcp-ip/857445-le-service-web