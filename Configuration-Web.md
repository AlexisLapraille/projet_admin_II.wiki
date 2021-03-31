# Installation

1. Construire l'image à l'aide d'un Dockerfile. 
`docker build -t ...`
2. Taguer l'image
`docker tag ...`
3. Push sur le Dockerhub.
`docker push ....`
4. Pull l'image sur le VPS.
`docker pull ...`
5. Lancer l'image.
`docker run -t -d -p 80:80 [id] `

* creation d'un virtualhost <br></br>


source: https://openclassrooms.com/fr/courses/857447-apprenez-le-fonctionnement-des-reseaux-tcp-ip/857445-le-service-web
# Troubleshooting

Pour accéder au log, il suffit de taper : `docker exec -it [id] bash -l` 
* systemctl status apache =  si le serveur est running
* journalctl = observer les logs
* apachectl = check les configuration d'apache


source : https://www.digitalocean.com/community/tutorials/how-to-troubleshoot-common-apache-errors